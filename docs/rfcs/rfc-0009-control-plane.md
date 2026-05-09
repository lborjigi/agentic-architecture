# RFC 0009 - Control Plane & `agentctl`

| Field         | Value                                                      |
|---------------|------------------------------------------------------------|
| Number        | 0009                                                       |
| Title         | Control Plane & `agentctl`                                 |
| Status        | Draft                                                      |
| Type          | Standards Track                                            |
| Layer / Plane | Control                                                    |
| Author        | Agent-OS maintainers                                       |
| Created       | 2026-04-24                                                 |
| Updated       | 2026-04-24                                                 |
| Supersedes    | -                                                          |
| Superseded-by | -                                                          |
| Requires      | RFC 0000, RFC 0001                                         |
| Companion     | `../ARCHITECTURE-LAYERS.md` §3a.1, §3a.3                   |

## Abstract

This RFC specifies the Agent-OS **Control Plane** - the single source
of truth for *what the system should be doing* - and **`agentctl`**,
the operator CLI that wraps it. The Control Plane is a hierarchical,
git-tracked tree of YAML documents under `config/`, each validated by
a JSON Schema. Every write goes through a two-phase
validate-then-apply cycle; every commit is auditable; every layer's
runtime parameters are reload-safe or restart-required by explicit
schema annotation. Defines the configuration hierarchy, merge order,
operator verb catalogue, exit codes, reload-vs-restart semantics,
secret handling, and migration from today's scattered files. A later
revision **MAY** expose the same verbs over HTTP/JSON; v1 is
local-only.

## Status of this memo

**Standards Track**, **Draft**. Not yet announced for wide review and not
in last-call. First
interface-contract RFC in the Control Plane family. Open questions in
§9.

## 1. Introduction

### 1.1 Motivation

Today, configuration in a typical deployment is spread across at least six
formats and locations: `infrastructure/config.env` (flat KV,
shell-sourced), `infrastructure/hardware-profile.yaml`,
`campaigns/*/campaign.yaml`, `genome/generation.json`,
`genome/CONSTITUTION.md`, `config/external/skill-host/settings.json`, and the ad-hoc
`agents/cortex/memory/warm/improvement-levers.md`. Each has a
different format, implicit schema, and story for "how do I change
this without breaking something?" There is no single verb to preview
blast radius, no mechanical validation before effect, no audit log of
who changed what when.

RFC 0001 §8 row 0009 reserves this interface for a unified Control
Plane: YAML on disk, git-tracked, with CLI verbs acting on that tree,
optional HTTP/JSON façade later. This RFC makes that row concrete.

### 1.2 Scope

In scope: the `config/` layout; merge order; API surface (`config.*`,
`layer.*`, `policy.*`); `agentctl` verbs, argument grammar, exit
codes; validation; reload-vs-restart; secret handling; the audit
trail (every `apply` -> git commit); migration from today's files.

### 1.3 Non-goals

- **Any individual layer's schema content.** Shape of
  `L1-substrate.yaml` is RFC 0002's; this RFC only specifies that one
  exists and how it is loaded.
- **The observability event stream.** Event envelopes are RFC 0010's;
  this RFC cites them and enumerates Control-Plane-emitted events.
- **Policy decision algebra.** RFC 0013 specifies how `policy.check`
  resolves allow/deny; here we define only the call signature and
  where policy files live.
- **Distribution / clustering.** v1 is single-box.
- **Daemon implementation.** This RFC specifies the contract; cron,
  `inotify`, or systemd timers all satisfy it.

### 1.4 Terminology

RFC 2119 keywords per RFC 0000 §1.3. Additional terms:

- **Control Plane** - `config/`, its schemas, the CLI verbs, and the
  controller daemon that reconciles state.
- **Source file** - a YAML document under `config/`. Unit of audit.
- **Effective configuration** - the merged result after `system.yaml`,
  layer files, env vars, and CLI overrides are combined.
- **JSON-Pointer path** - [RFC 6901](https://www.rfc-editor.org/rfc/rfc6901),
  e.g., `/spec/router/synthesis/model`. Dotted short form
  (`spec.router.synthesis.model`) accepted at the CLI boundary.
- **Reload** - in-process refresh; no restart, no dropped work.
- **Restart** - cold restart of a layer's runtime; in-flight work is
  drained or terminated.
- **Staging** - writes applied to source files but not yet committed
  or reloaded (between `config.set` and `apply`).
- **Apply** - full two-phase operation: validate + diff, then commit
  + reload.
- **Revision** - a git commit in the repo containing `config/`.

## 2. Requirements

- **REQ-1 (MUST):** All configuration **MUST** be stored as YAML
  files under a `config/` directory at the repository root.
- **REQ-2 (MUST):** Every machine-consumed YAML file under `config/`
  **MUST** have a corresponding JSON Schema under `config/schemas/`.
- **REQ-3 (MUST):** Every write (`config.set`, `config.apply`)
  **MUST** validate against the relevant schema *before* staging and
  **MUST** reject on violation.
- **REQ-4 (MUST):** Every successful `apply` **MUST** produce exactly
  one git commit in the repo containing `config/`, with author,
  timestamp, and diff.
- **REQ-5 (MUST):** Effective configuration **MUST** be the merge of
  (in order) `system.yaml`, `layers/**/*.yaml`, `AGENT_OS_`-prefixed
  env vars, and CLI `--set path=value` overrides. Later sources
  **MUST** win.
- **REQ-6 (MUST):** Every layer descriptor **MUST** declare per-field
  reload-safety via `x-reload-safe: true|false`. Default for
  un-annotated fields **MUST** be `false`.
- **REQ-7 (MUST):** Secrets **MUST NOT** be committed to git. The
  Control Plane **MUST** read secrets only from env vars or files
  under `config/secrets/`, which **MUST** contain a `.gitignore`
  excluding its own contents.
- **REQ-8 (MUST):** Events emitted by the Control Plane **MUST**
  conform to RFC 0010's envelope and **MUST** redact secret values to
  the literal `<redacted>`.
- **REQ-9 (MUST):** `agentctl` **MUST** exit `0` on success and a
  non-zero code per §3.4.4.1; the exit code **MUST** be deterministic
  for a given outcome.
- **REQ-10 (SHOULD):** The controller daemon **SHOULD** reload
  affected layers within 60 s of a successful `apply`. **MAY** be
  cron-driven in v1.
- **REQ-11 (SHOULD):** `config.validate` **SHOULD** produce a
  structured error list (path, rule, message) for both human display
  and machine parsing.
- **REQ-12 (MAY):** The Control Plane **MAY** expose the same verbs
  over HTTP/JSON later; a future revision **MUST NOT** rename verbs
  or change argument shapes.
- **REQ-13 (MUST):** Every conformant `agentctl` build **MUST**
  implement `agentctl version` returning at minimum the protocol
  version and schema-registry version.

## 3. Design

### 3.1 Transport

Per RFC 0001 §8 row 0009, the default transport is **the filesystem**:
YAML files under `config/` are the source of truth; `agentctl`
performs ordinary file I/O; the controller daemon watches (or polls)
the filesystem. Inspectable with `ls`, `cat`, and `git log`.

An **OPTIONAL** HTTP/JSON façade **MAY** be added later. When added it
**MUST** expose the same verbs with the same semantics, translate
losslessly between YAML (on-disk) and JSON (on-the-wire), and **MUST
NOT** weaken the filesystem contract - operators **MUST** always be
able to edit YAML directly and run `agentctl apply`.

### 3.2 Encoding

- **Source files:** YAML 1.2, UTF-8, LF line endings. Safe-loaded only.
- **Schema files:** JSON Schema draft 2020-12.
- **CLI output:** human-readable by default; `--output=json` **SHOULD**
  be supported and **MUST** produce valid JSON when present.
- **Events:** JSON / NDJSON per RFC 0010.

### 3.3 RPC shape / interaction model

The Control Plane is **declarative apply / reconcile** (RFC 0001 §7):
an operator describes the desired state as YAML; the plane validates,
commits, and signals the runtime to converge. No imperative mutation
protocol. The secondary shape is **CLI invocation** (`agentctl
<verb>`, synchronous, exit-coded); a tertiary read-only shape is
**pub/sub** via `config.watch` (v1 **MAY** implement via polling; v2
**SHOULD** use `inotify`/`FSEvents`).

### 3.4 Operations

#### 3.4.1 `config.*` - configuration access

| Operation | Input | Output | Errors |
|-----------|-------|--------|--------|
| `config.get(path)` | JSON-Pointer | effective value, or `null` | `E_NOT_FOUND`, `E_IO` |
| `config.set(path, value)` | path + value | updated source file, revision pre-commit | `E_SCHEMA`, `E_READONLY`, `E_IO` |
| `config.diff(target)` | file or dir | structured diff: files changed, schema checks, affected layers, reload-vs-restart matrix | `E_SCHEMA`, `E_IO` |
| `config.apply(target)` | file or dir | commit SHA, layers reloaded, layers restarted | `E_SCHEMA`, `E_IO`, `E_CONFLICT` |
| `config.validate(target)` | file or dir | list of `{path, rule, message}`; empty on success | - (violations are the payload) |
| `config.watch(path, handler)` | path + callback | subscription handle | `E_NOT_FOUND` |
| `config.rollback(revision)` | git SHA or tag | new revert commit SHA, layers reloaded | `E_NOT_FOUND`, `E_CONFLICT` |

`config.apply` is two-phase: **(1) Validate + Diff** - read, merge,
validate, diff; any failure aborts with `E_SCHEMA`, no state mutated.
**(2) Commit + Reload** - copy files into `config/`, `git add` +
`git commit`, signal the controller to converge, return after the
reload probe confirms success or `--reload-timeout` (default 60 s).

#### 3.4.2 `layer.*` - per-layer lifecycle

| Operation | Input | Output | Errors |
|-----------|-------|--------|--------|
| `layer.status(L)` | layer id (`L0`…`L7`, `control`, `observability`) | `{state, message, checks[]}` per RFC 0010 | `E_NOT_FOUND` |
| `layer.reload(L)` | layer id | `{ok, duration_ms, reloaded_paths[]}` | `E_RELOAD`, `E_TIMEOUT` |
| `layer.restart(L)` | layer id | `{ok, duration_ms, pid}` | `E_RESTART`, `E_TIMEOUT` |
| `layer.scale(L, n)` | layer id + integer | `{ok, previous_n, current_n}` | `E_UNSUPPORTED`, `E_BOUNDS` |

`status` consolidates the per-layer `health()` contract from RFC 0010.

#### 3.4.3 `policy.*` - policy enforcement

| Operation | Input | Output | Errors |
|-----------|-------|--------|--------|
| `policy.check(op, actor, target)` | op name, actor id, target ref | `{allow: bool, reason: string}` | `E_POLICY_INTERNAL` |
| `policy.reload()` | - | `{ok, rules_loaded}` | `E_SCHEMA` |

Policy rule *semantics* are RFC 0013's. `policy.check` **MUST** return
a decision without raising for well-formed inputs - a deny is a normal
return value, not an error.

#### 3.4.4 `agentctl` verb catalogue

Every verb **MUST** be implemented. `<required>` and `[optional]`.

| Verb | Argument grammar | Semantics |
|------|------------------|-----------|
| `agentctl config get <path>` | JSON-Pointer or dotted path | print effective value; `--output=json\|yaml\|raw` |
| `agentctl config set <path> <value>` | path + literal value | write to source, validate, **stage only** - does not commit or reload |
| `agentctl apply -f <file_or_dir>` | YAML file or dir | full two-phase apply; `--reload-timeout=<s>`, `--dry-run` (= `diff`) |
| `agentctl diff -f <file_or_dir>` | YAML file or dir | preview: schema checks + affected layers + reload/restart matrix; never mutates |
| `agentctl validate -f <file_or_dir>` | YAML file or dir | schema dry-run; exit 2 on violation |
| `agentctl status [-l <layer>]` | optional layer filter | one-screen health summary; `--output=json` available |
| `agentctl tail [-l <layer>] [--follow]` | optional layer filter | stream events from the observability plane (proxy to `event.query`) |
| `agentctl trace <trace_id>` | trace id | end-to-end causal chain; groups events by `trace_id` |
| `agentctl scale <layer> --workers=<n>` | layer id + `--workers=N` | `config.set` + `apply` on the layer's worker-count path |
| `agentctl pause <layer> [--reason "..."]` | layer id | set `paused: true` and apply; reason written to commit message |
| `agentctl resume <layer>` | layer id | set `paused: false` and apply |
| `agentctl rollback <revision>` | git SHA or tag | `git revert` in `config/` + reload |
| `agentctl version` | - | print `{plane: "control", protocol: "v1", schemas: "...", build: "..."}` |

##### 3.4.4.1 Exit codes

| Code | Category | Meaning |
|------|----------|---------|
| 0 | success | command completed, no errors |
| 1 | general | unclassified failure (I/O, unexpected state) |
| 2 | schema violation | input did not validate against its schema |
| 3 | not found | path, file, layer, or revision does not exist |
| 4 | permission | operator lacks the right, or target is policy-frozen |
| 5 | timeout | reload/restart/remote probe did not return in time |
| 6 | conflict | tree is dirty, concurrent apply, or unmergeable revert |
| 7 | unsupported | operation not applicable (e.g., scale on non-scalable layer) |

Exit codes in the BSD `sysexits(3)` range 64-78 are **RESERVED** and
**MUST NOT** be reused.

### 3.5 Data model

Canonical tree (paths relative to repository root):

```
config/
+-- system.yaml                       # global defaults
+-- layers/
|   +-- L1-substrate.yaml             # router, workers, GPU lock
|   +-- L2-capability.yaml            # tool allowlist, timeouts, retries
|   +-- L3-agents/{researcher,analyst,cortex,herald,orchestrator}.yaml
|   +-- L4-conductor.yaml             # cron table, locks, channels
|   +-- L5-genome.yaml                # rubric, rate limits, pauses
|   +-- L6-missions/*.yaml            # one per mission
|   +-- L7-interface.yaml             # Discord channels, dashboard
+-- policy/
|   +-- constitution.md               # SHA-pinned immutable rules
|   +-- tool-allowlist.yaml           # agent -> allowed tools
|   +-- rate-limits.yaml              # per-operation caps
|   +-- target-allowlist.yaml         # cortex improvement levers
+-- external/skill-host/settings.json   # vendored third-party config
+-- secrets/                          # OUT OF GIT (.gitignore + *.env)
+-- schemas/*.schema.json             # one per kind
```

#### 3.5.1 Common YAML envelope

Every source file under `config/layers/` **MUST** conform to a
Kubernetes-style outer shape:

```yaml
apiVersion: agent-os/v1
kind: <Substrate | Capability | Agent | Conductor | Genome | Mission | Interface>
metadata:
  layer: <L0..L7>
  name: <string>                 # required for L3-agents, L6-missions
  labels: {}
  annotations: {}
spec:
  # layer-specific; validated by that kind's schema
  ...
```

`apiVersion` and `kind` together select the schema. `kind` is not the
same as `layer`: `L3-agents/` contains multiple `kind: Agent` documents.

#### 3.5.2 Merge order

Merge in order: (1) `config/system.yaml`, (2)
`config/layers/**/*.yaml` in lexicographic path order, (3)
`AGENT_OS_`-prefixed env vars (uppercase + underscores map to path
separators; values parse as YAML - e.g.,
`AGENT_OS_LAYERS_L1_SPEC_ROUTER_SYNTHESIS_MODEL=gpt-5`), (4) CLI
`--set <path>=<value>`. Later sources win. Merge is **deep** on maps
and **replace** on lists - callers needing list composition **MUST**
model it as keyed maps.

**Worked example.** `system.yaml: {synthesis: {model: gemma4:31b,
temperature: 0.7}}`; `L1-substrate.yaml` overrides `{synthesis:
{temperature: 0.8}}`; operator runs with
`AGENT_OS_SPEC_ROUTER_SYNTHESIS_MODEL=gpt-5 --set
spec.router.synthesis.temperature=0.3`. Effective: `{synthesis:
{model: gpt-5, temperature: 0.3}}`.

#### 3.5.3 Reload-safe vs restart-required

Every schema field **MUST** carry:

- **`x-reload-safe: true`** - running process absorbs in-place (e.g.,
  L1 router entries, L5 rubric weights, policy rate limits).
- **`x-reload-safe: false`** - structural; runtime **MUST** be cold-
  restarted (e.g., adding a new L3 agent, changing inference backend
  URL, renaming a mission).

Absent annotation -> `false`. `agentctl diff` surfaces both lists so
the operator sees *before* apply whether the change is a gentle
reload or a cold restart.

#### 3.5.4 Where runtime state lives

Configuration is *desired* state. **Runtime state** (generation
counter, consecutive-failure count, last-apply time) lives in a
sibling `state/` tree - not `config/` - so counters never leak into
the config surface or the merge pipeline.

### 3.6 Error model

All errors share this shape (rendered as a stderr line by default; as
a JSON object with `--output=json`):

```json
{"error":"E_SCHEMA","message":"weight must be in [0, 1]",
 "path":"/spec/rubric/relevance/weight",
 "file":"config/layers/L5-genome.yaml",
 "actor":"operator","ts":"2026-04-24T19:30:00Z"}
```

Error codes map to exit codes per §3.4.4.1. Internal codes coerced to
a category before exit: `E_IO`, `E_READONLY` (-> 4), `E_RELOAD`,
`E_RESTART`, `E_POLICY_INTERNAL` (-> 1). Every operator-facing error
**MUST** end with a one-line remediation hint when the cause is a
common mistake.

### 3.7 Versioning

Two dimensions: **protocol version** (the verbs, argument grammar,
exit codes in §3.4; currently `v1`; incompatible changes **MUST**
produce `v2`, prior major **SHOULD** coexist one release cycle) and
**schema version** (each document carries `apiVersion: agent-os/v<N>`;
within a major version fields **MUST ONLY** be added; breaking changes
**MUST** bump `v<N+1>` and the controller **MUST** accept both for a
deprecation window). `agentctl version` prints both; an HTTP façade
**MUST** negotiate both in its handshake.

### 3.8 Concurrency & ordering

**Single-writer:** only one `apply` **MAY** be in flight; enforced
with `flock(2)` on `config/.apply.lock`; concurrent `apply` returns
`E_CONFLICT`. **Read consistency:** `config.get` reads from an
in-memory snapshot replaced atomically on reload; readers never see
half-merged state. **Apply atomicity:** atomic at git-commit
granularity. If Phase 2 fails after commit, the commit **MUST NOT**
be auto-unwound - the operator runs `agentctl rollback <sha>` (§6).
**Event ordering:** events emit strictly after the mutation is
visible; no event for a rolled-back mutation. **Idempotency:**
`apply` of an already-applied file is a no-op and **MUST** exit 0
without a commit; `diff` returns empty.

### 3.9 Authentication & authorization

v1 is single-operator, single-box. The Control Plane inherits the
filesystem trust boundary: whoever can write to `config/` is
authorized (same trust model as cron, systemd, docker). Provenance
per RFC 0012: every event carries `actor` (OS user) and `provenance:
human | cron | llm | tool`. An HTTP façade **MUST** add a
bearer-token authenticator without weakening filesystem trust.

Policy-frozen paths (declared in `config/policy/`) **MUST** reject
writes with `E_READONLY` even when the operator has filesystem
permission. The Constitution's SHA is checked on every load; a
mismatch **MUST** refuse start and emit one critical-level event.

## 4. Operational considerations

### 4.1 Observability

Every Control Plane operation emits exactly one event per RFC 0010.

| `op` | When | Outcome |
|------|------|---------|
| `config.apply` | end of phase 2 | success / failure |
| `config.rollback` | after revert commit | success / failure |
| `config.validate` | on CLI `validate` | success / violations |
| `layer.reload` / `layer.restart` / `layer.scale` | end of op | success / failure |
| `layer.pause` / `layer.resume` | after commit | success |
| `policy.check.deny` | when a check returns `allow: false` | deny |

Control-plane events use `layer: "control"`. `inputs` carries touched
file paths and changed JSON-Pointer paths; `outputs` carries commit
SHA and reloaded layers. Secrets are **NEVER** included; values at
paths typed `secret` emit `<redacted>`. `agentctl tail` is a thin
proxy to `event.query(layer=…)`.

### 4.2 Configuration

The Control Plane configures itself via `config/system.yaml` under a
`control:` block containing `reload_timeout_s` (default 60),
`audit_trail.{commit_prefix, sign_commits}`, `daemon.{mode:
cron|inotify, interval_s}`, and `secrets.providers` (ordered list of
`env` and/or `file: <path>`). All fields are `x-reload-safe: true`
except `daemon.mode`, which requires a controller restart.

### 4.3 Failure modes

| Condition | Symptom | Handling |
|-----------|---------|----------|
| Schema file missing | `E_NOT_FOUND` for that kind | fix the schema path |
| YAML parse error | `E_SCHEMA` with line number | edit, re-validate |
| Git repo dirty | `E_CONFLICT` | commit or stash pending work |
| Reload fails | `E_RELOAD`; commit is made | `agentctl rollback <SHA>` |
| Secret missing | `config.get` returns `null` | populate `config/secrets/` or env |
| Constitution SHA mismatch | daemon refuses to start; one critical event | amendment per RFC 0013 |
| Disk full | `E_IO`; no commit | free space, retry |
| Two `apply`s race | second returns `E_CONFLICT` | retry; lock ensures at-most-one |

No partial application is permitted: every failure leaves the system
either fully applied or fully un-applied.

## 5. Security considerations

**Input validation.** Every YAML file is safe-loaded and
schema-checked. Unknown top-level fields **MUST** fail validation;
unknown fields inside `metadata.annotations` are permitted (free-form
by design).

**Resource limits.** Schemas bound every numeric field with
`minimum`/`maximum`. Worker counts, timeouts, and rates are bounded
to prevent accidental DoS.

**Trust boundaries.** v1 trusts the local filesystem. When HTTP is
added, it **MUST** introduce a bearer-token authenticator and **MUST**
bind to `127.0.0.1` by default.

**Provenance.** Every commit in `config/` has an author; every event
has `actor` and `provenance`. Together they trace "who changed the
rubric weights?" to one person and one timestamp.

**Secrets.** `config/secrets/` is excluded from git. The Control Plane
**MUST** refuse to load secret values from any other path in
`config/`. Secrets **MUST NEVER** appear in emitted events or CLI
output; redaction is applied at the source.

**Constitution integrity.** The Constitution is SHA-pinned via
front-matter in `config/policy/constitution.md`. On every boot and
reload the pinned SHA is verified; a mismatch blocks startup.
Amendments per RFC 0013.

**YAML attacks.** Safe-loader only. Tags `!!python/object`, `!!binary`,
`!!exec` **MUST** be rejected.

**Git attacks.** `agentctl rollback` **MUST** refuse to replay a
commit whose author string does not match the configured actor unless
`--allow-foreign-author` is supplied.

## 6. Alternatives considered

- **HashiCorp Consul / etcd.** Rejected for v1: Agent-OS is single-box
  with <100 keys and one writer; a consensus cluster's operational
  surface dwarfs the complexity it would solve. An etcd-backed adapter
  **MAY** replace the filesystem store later without changing the verb
  catalogue.
- **Kubernetes ConfigMaps.** Rejected as implementation; accepted as
  *conceptual model*. Vocabulary (`apiVersion`, `kind`, `metadata`,
  `spec`, declarative apply, reconcile) transfers cleanly; deploying
  Kubernetes to manage five agents on one box is absurd. Borrow the
  ideas, drop the runtime.
- **Environment variables everywhere.** Rejected. `config.env` proves
  the pattern doesn't scale past a dozen keys: hierarchy flattens into
  underscore names, schema is implicit, no diff. Env vars remain a
  valid *override* source (§3.5.2) but are not the system of record.
- **SQLite table for config.** Rejected. SQLite is excellent for data
  (`scores.db`); configuration wants PR review. A SQLite blob is
  opaque to `git diff` / `git blame`. YAML in git preserves the
  review-by-diff property this RFC depends on.
- **Auto-revert on reload failure.** Rejected for v1. Composition
  defeats it: two layers may reload partially, leaving mixed state an
  auto-revert cannot clean up without racing in-flight work. v1:
  commit, operator observes, `rollback` is a deliberate second step.
- **Custom DSL for policy (Rego/OPA).** Rejected for v1. Policy is
  dominated by static allowlists and rate limits that YAML models
  cleanly. RFC 0013 **MAY** introduce Rego later; the `policy.check`
  signature is engine-agnostic.

## 7. Mapping to reference implementations

| Today | Future under `config/` | Migration |
|-------|------------------------|-----------|
| `infrastructure/config.env` | `config/system.yaml` (non-secret) + `config/secrets/config.env` (tokens) | split by sensitivity; shim sources `secrets/config.env` until consumers migrate |
| `infrastructure/hardware-profile.yaml` | `config/system.yaml:spec.hardware` | move content into `spec.hardware`; symlink old path until consumers update |
| `campaigns/<name>/campaign.yaml` | `config/layers/L6-missions/<name>.yaml` | move file, add envelope and schema; keep `inbox/`, `conclusions/` under `campaigns/` |
| `genome/generation.json` | `state/generation.json` (**NOT** `config/`) | runtime state; not Control Plane |
| `genome/CONSTITUTION.md` | `config/policy/constitution.md` | verbatim move; add SHA pinning in front-matter |
| `agents/cortex/memory/warm/improvement-levers.md` | `config/policy/target-allowlist.yaml` + Markdown sidecar | extract allowlist to YAML; keep prose next to it |
| vendor IDE / skill-host settings (path varies) | `config/external/skill-host/settings.json` | consolidate under `external/` to mark as vendored third-party config |
| scattered `/tmp/*.log` | Observability (RFC 0010) | excluded from this migration |

**Strategy: start with symlinks.** `ln -s
../../infrastructure/config.env config/secrets/config.env` lets
`agentctl` read from the new tree while old paths stay authoritative;
flip the arrow per file as each consumer learns the new path.

**Green-field note.** Some repositories may not yet contain every legacy
path listed above. This RFC treats the target `config/` tree as
normative; migration applies as those files appear in a deployment.

## 8. Reference implementation

None yet. A reference `agentctl` written as a thin Python/Click layer
over PyYAML + `jsonschema` + `GitPython` is projected for a follow-up
change. Until then, every verb in §3.4.4 is manually executable with
`git`, `yq`, and `python3 -m jsonschema` - the spec is deliberately
low-tech enough to debug with standard tools.

## 9. Open questions

All **MUST** be resolved before leaving **Proposed**.

1. **HTTP façade timing.** Recommendation: defer to v2 unless a
   concrete multi-user requirement emerges.
2. **Controller daemon vs cron.** Recommendation: cron in v1;
   `inotify` only when polling cost becomes measurable.
3. **List-merge semantics.** §3.5.2 specifies list-replace; tool
   allowlists want append. Recommendation: keyed maps, not an
   `x-merge: append` special case.
4. **Secret provider plugins.** `env` + file enough, or Vault /
   Doppler / 1Password? Recommendation: env + file in v1; add an
   interface only when a real integration demands it.
5. **Dry-run side effects.** Recommendation: keep `diff` and
   `apply --dry-run` distinct - `diff` is structured, `apply
   --dry-run` is verbose and operator-facing.
6. **Partial reload success.** Recommendation: leave committed; emit
   one event per layer; operator reads `status` and decides.
7. **Policy-freeze granularity.** Recommendation: file-level only in
   v1; path-level deferred to RFC 0013.
8. **Schema evolution rules.** Recommendation: additive-only +
   `x-deprecated: true` is enough for the foreseeable future.
9. **`config.set` atomicity.** Recommendation: `set` stages only;
   `apply` makes the single commit. Matches REQ-4.

## 10. References

**Agent-OS internal:**
[RFC 0000](./rfc-0000-process.md) (process);
[RFC 0001](./rfc-0001-interface-design-principles.md) §8 row 0009
(interface design);
RFC 0002-0008 (TBD) schemas for `L1-substrate.yaml`,
`L2-capability.yaml`, `L3-agents/*.yaml`, `L4-conductor.yaml`,
`L5-genome.yaml`, `L6-missions/*.yaml`, `L7-interface.yaml`;
RFC 0010 (TBD) observability event envelope (§4.1);
RFC 0012 (TBD) message envelope & provenance (§3.9);
RFC 0013 (Reserved) policy & sandbox enforcement (§3.4.3);
[`../ARCHITECTURE-LAYERS.md`](../ARCHITECTURE-LAYERS.md) §3a.1,
§3a.3.

**External:**
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) /
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) (requirement
keywords);
[RFC 6901](https://www.rfc-editor.org/rfc/rfc6901) (JSON Pointer);
[JSON Schema draft 2020-12](https://json-schema.org/draft/2020-12/);
[YAML 1.2](https://yaml.org/spec/1.2.2/);
[Kubernetes API conventions](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md);
[BSD `sysexits(3)`](https://man.openbsd.org/sysexits.3).

## Appendix A - Worked example: adjusting the L5 rubric

An operator wants to raise `accuracy` weight from 0.25 to 0.30 and
drop `conciseness` weight from 0.15 to 0.10 in the L5 rubric.

### A.1 Starting state

```yaml
# config/layers/L5-genome.yaml (before)
apiVersion: agent-os/v1
kind: Genome
metadata: { layer: L5 }
spec:
  rubric:
    relevance:   { weight: 0.25 }
    accuracy:    { weight: 0.25 }
    structure:   { weight: 0.20 }
    conciseness: { weight: 0.15 }
    novelty:     { weight: 0.15 }
  rate_limits:
    generations_per_day: 6
    pause_after_consecutive_failures: 3
  veto_window_s: 3600
```

The operator edits `accuracy` to `0.30` and `conciseness` to `0.10`.

### A.2 Preview, then apply

```console
$ agentctl diff -f config/layers/L5-genome.yaml
--- effective (HEAD)
+++ pending (config/layers/L5-genome.yaml)
/spec/rubric/accuracy/weight:    0.25 -> 0.30
/spec/rubric/conciseness/weight: 0.15 -> 0.10
Schema check: OK (weights sum to 1.00; all in [0, 1])
Affected layer: L5. Reload strategy: reload (both paths x-reload-safe: true).
No restart. No secrets touched.

$ agentctl apply -f config/layers/L5-genome.yaml
Validating... OK
Committing... [config ab4d1e2] config: raise accuracy, drop conciseness
Reloading L5... OK (47 ms)
Apply succeeded. Commit: ab4d1e2
```

Exit `0`. The commit records author, timestamp, paths changed,
`Applied-by: agentctl v1`, and `Reloaded: L5`.

### A.3 Events emitted

Two NDJSON lines on the observability bus per RFC 0010, sharing
`trace_id` so `agentctl trace apply-2026-04-24-1930-ab4d1e2` returns
the chain:

```json
{"ts":"2026-04-24T19:30:00Z","trace_id":"apply-2026-04-24-1930-ab4d1e2",
 "layer":"control","op":"config.apply","actor":"operator","provenance":"human",
 "level":"info","outcome":"success","duration_ms":47,
 "inputs":{"file":"config/layers/L5-genome.yaml",
           "paths":["/spec/rubric/accuracy/weight","/spec/rubric/conciseness/weight"]},
 "outputs":{"commit":"ab4d1e2","reloaded":["L5"],"restarted":[]},
 "tags":{"kind":"Genome"}}
{"ts":"2026-04-24T19:30:00Z","trace_id":"apply-2026-04-24-1930-ab4d1e2",
 "layer":"L5","op":"layer.reload","actor":"control","provenance":"cron",
 "level":"info","outcome":"success","duration_ms":47,
 "inputs":{"reason":"config.apply","commit":"ab4d1e2"},
 "outputs":{"reloaded_paths":["/spec/rubric"]}}
```

### A.4 Variations

- **Restart-required.** Adding a new L3 agent touches `metadata.name`
  (`x-reload-safe: false`); `diff` reports `restart`; `apply` drains
  L3 before restarting. Commit structure identical.
- **Schema violation.** `weight: 1.3` -> `validate` returns `E_SCHEMA`
  with line number and hint (`rubric weights must be in [0, 1]`);
  exit 2; nothing committed.
- **Rollback.** `agentctl rollback ab4d1e2` produces revert commit
  `7c8f901` and reloads L5 again. History preserved.

## Appendix B - Skeleton JSON Schemas

The three schemas below are **skeletons** - they enumerate fields,
types, and constraints; the layer-specific RFCs will fill enum lists
and examples.

### B.1 `system.schema.json` (12 fields)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://agent-os.local/schemas/system.schema.json",
  "title": "Agent-OS System Defaults",
  "type": "object", "additionalProperties": false,
  "required": ["apiVersion", "kind", "spec"],
  "properties": {
    "apiVersion": {"const": "agent-os/v1"},
    "kind": {"const": "System"},
    "metadata": {"type": "object"},
    "spec": {
      "type": "object", "additionalProperties": false,
      "properties": {
        "model_class_map": {
          "description": "Task class (scoring/synthesis/code_gen/embedding) -> model defaults.",
          "type": "object", "x-reload-safe": true,
          "additionalProperties": {
            "type": "object", "required": ["model"],
            "properties": {
              "model":       {"type": "string", "minLength": 1},
              "temperature": {"type": "number", "minimum": 0, "maximum": 2},
              "top_p":       {"type": "number", "minimum": 0, "maximum": 1},
              "max_tokens":  {"type": "integer", "minimum": 1, "maximum": 131072}
            }
          }
        },
        "timeouts_s": {
          "type": "object", "x-reload-safe": true,
          "properties": {
            "inference": {"type": "integer", "minimum": 1, "maximum": 3600, "default": 600},
            "tool":      {"type": "integer", "minimum": 1, "maximum": 600,  "default": 60},
            "apply":     {"type": "integer", "minimum": 1, "maximum": 300,  "default": 60}
          }
        },
        "feature_flags": {"type": "object", "x-reload-safe": true,
                          "additionalProperties": {"type": "boolean"}},
        "hardware": {
          "type": "object", "x-reload-safe": false,
          "properties": {
            "gpu": {"type": "object"}, "cpu": {"type": "object"},
            "ram": {"type": "object"}, "storage": {"type": "object"}
          }
        },
        "control": {
          "type": "object",
          "properties": {
            "reload_timeout_s": {"type": "integer", "minimum": 1, "maximum": 600,
                                 "default": 60, "x-reload-safe": true},
            "daemon_mode":      {"type": "string", "enum": ["cron","inotify"],
                                 "default": "cron", "x-reload-safe": false},
            "audit_trail": {
              "type": "object",
              "properties": {
                "commit_prefix": {"type": "string", "default": "config: "},
                "sign_commits":  {"type": "boolean", "default": false}
              }
            }
          }
        }
      }
    }
  }
}
```

### B.2 `L1-substrate.schema.json` (11 fields)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://agent-os.local/schemas/L1-substrate.schema.json",
  "title": "L1 Substrate Configuration",
  "type": "object", "additionalProperties": false,
  "required": ["apiVersion", "kind", "metadata", "spec"],
  "properties": {
    "apiVersion": {"const": "agent-os/v1"},
    "kind": {"const": "Substrate"},
    "metadata": {
      "type": "object", "required": ["layer"],
      "properties": {"layer": {"const": "L1"}, "name": {"type": "string"}}
    },
    "spec": {
      "type": "object", "additionalProperties": false,
      "properties": {
        "provider": {"type": "string", "x-reload-safe": false,
                     "enum": ["ollama","vllm","llama.cpp","openai","anthropic","bedrock"]},
        "endpoint": {"type": "string", "format": "uri", "x-reload-safe": false},
        "router": {
          "description": "Task-class -> model routing table.",
          "type": "object", "x-reload-safe": true,
          "additionalProperties": {
            "type": "object", "required": ["model"],
            "properties": {
              "model":       {"type": "string", "minLength": 1},
              "temperature": {"type": "number", "minimum": 0, "maximum": 2},
              "top_p":       {"type": "number", "minimum": 0, "maximum": 1},
              "max_tokens":  {"type": "integer", "minimum": 1, "maximum": 131072},
              "num_gpu":     {"type": "integer", "minimum": 0, "maximum": 200}
            }
          }
        },
        "workers": {
          "type": "object", "required": ["count"],
          "properties": {
            "count":     {"type": "integer", "minimum": 1, "maximum": 64,   "x-reload-safe": false},
            "timeout_s": {"type": "integer", "minimum": 1, "maximum": 3600, "default": 600,
                          "x-reload-safe": true},
            "max_queue": {"type": "integer", "minimum": 1, "maximum": 1024, "default": 32,
                          "x-reload-safe": true}
          }
        },
        "lock": {
          "type": "object",
          "properties": {
            "path": {"type": "string", "pattern": "^/", "x-reload-safe": false},
            "type": {"type": "string", "enum": ["exclusive","shared"],
                     "default": "exclusive", "x-reload-safe": false}
          }
        },
        "retries": {
          "type": "object", "x-reload-safe": true,
          "properties": {
            "max_attempts": {"type": "integer", "minimum": 1, "maximum": 10,    "default": 3},
            "backoff_ms":   {"type": "integer", "minimum": 0, "maximum": 60000, "default": 500}
          }
        },
        "paused": {"type": "boolean", "default": false, "x-reload-safe": true}
      }
    }
  }
}
```

### B.3 `L6-mission.schema.json` (11 fields)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://agent-os.local/schemas/L6-mission.schema.json",
  "title": "L6 Mission Manifest",
  "type": "object", "additionalProperties": false,
  "required": ["apiVersion", "kind", "metadata", "spec"],
  "properties": {
    "apiVersion": {"const": "agent-os/v1"},
    "kind": {"const": "Mission"},
    "metadata": {
      "type": "object", "required": ["layer","name"],
      "properties": {
        "layer":       {"const": "L6"},
        "name":        {"type": "string", "pattern": "^[a-z][a-z0-9-]{1,39}$"},
        "description": {"type": "string", "maxLength": 200},
        "labels":      {"type": "object", "additionalProperties": {"type": "string"}}
      }
    },
    "spec": {
      "type": "object", "additionalProperties": false,
      "properties": {
        "schedule":    {"type": "string", "x-reload-safe": false,
                        "pattern": "^([0-9*,/-]+\\s+){4}[0-9*,/-]+$"},
        "prompt":      {"type": "string", "pattern": "\\.md$", "x-reload-safe": true},
        "model_class": {"type": "string", "x-reload-safe": true, "default": "synthesis",
                        "enum": ["scoring","synthesis","code_gen","embedding"]},
        "rubric": {
          "description": "Per-dimension weights; must sum to 1.0.",
          "type": "object", "x-reload-safe": true,
          "additionalProperties": {
            "type": "object", "required": ["weight"],
            "properties": {
              "weight": {"type": "number", "minimum": 0, "maximum": 1},
              "note":   {"type": "string"}
            }
          }
        },
        "min_score": {"type": "number", "minimum": 0, "maximum": 1, "default": 0.7,
                      "x-reload-safe": true},
        "inputs": {
          "type": "object", "x-reload-safe": false,
          "properties": {
            "inbox":   {"type": "string", "pattern": "^[^/].*"},
            "context": {"type": "string", "pattern": "^[^/].*"}
          }
        },
        "outputs": {
          "type": "object", "required": ["conclusions"], "x-reload-safe": false,
          "properties": {
            "conclusions": {"type": "string", "pattern": "^[^/].*"},
            "metrics":     {"type": "string", "pattern": "^[^/].*"}
          }
        },
        "paused":        {"type": "boolean", "default": false, "x-reload-safe": true},
        "veto_window_s": {"type": "integer", "minimum": 0, "maximum": 86400, "default": 0,
                          "x-reload-safe": true,
                          "description": "If > 0, delay publishing this many seconds for human veto."}
      }
    }
  }
}
```

## Appendix C - Answers to RFC 0000 §6 nine questions

| # | Question | Answer |
|---|----------|--------|
| 1 | Transport? | Filesystem (YAML under `config/`); optional HTTP façade in v2. §3.1, RFC 0001 §5. |
| 2 | Encoding? | YAML 1.2 on disk; JSON on the wire when HTTP is added. §3.2, RFC 0001 §6. |
| 3 | RPC shape? | Declarative apply / reconcile, with CLI verbs as the primary operator surface. §3.3, RFC 0001 §7. |
| 4 | Exact operations? | `config.*`, `layer.*`, `policy.*` per §3.4; verb catalogue §3.4.4. |
| 5 | Schema? | JSON Schema draft 2020-12, one per kind. Skeletons in Appendix B. §3.5. |
| 6 | Versioning? | `apiVersion: agent-os/vN` on every document; protocol version from `agentctl version`. §3.7. |
| 7 | Failed call shape? | Structured error with `error`, `message`, `path`, `file`, `actor`, `ts`; deterministic exit code. §3.6, §3.4.4.1. |
| 8 | Events emitted? | One event per `op` from §4.1, conforming to RFC 0010's envelope. |
| 9 | Health observation? | `agentctl status` aggregates per-layer `health()` from RFC 0010; plane itself exposes `health()` at `layer=control`. §3.4.2, §4.1. |

## Appendix D - Changelog

| Date       | Change                                                    |
|------------|-----------------------------------------------------------|
| 2026-04-24 | Initial draft.                                            |
