# RFC 0007 - Mission Manifest Schema

| Field         | Value                                                        |
|---------------|--------------------------------------------------------------|
| Number        | 0007                                                         |
| Title         | Mission Manifest Schema                                      |
| Status        | Draft                                                        |
| Type          | Standards Track                                              |
| Layer / Plane | L6                                                           |
| Author        | Agent-OS maintainers                                         |
| Created       | 2026-04-24                                                   |
| Updated       | 2026-04-24                                                   |
| Supersedes    | -                                                            |
| Superseded-by | -                                                            |
| Requires      | RFC 0000, RFC 0001, RFC 0005, RFC 0009, RFC 0010, RFC 0012   |
| Companion     | `../ARCHITECTURE-LAYERS.md` §3 "L6 - Mission (Applications)" |

## Abstract

This RFC specifies **L6 - Mission**, the declarative *application* layer
of Agent-OS. A mission (historically "campaign") bundles a topic, a
schedule, a prompt, a scoring rubric, input inboxes, and output paths
into one YAML manifest tracked by git. Mission authors describe *what
they want*; the L4 Conductor (RFC 0005) reconciles. This document fixes
the manifest schema (`apiVersion: agent-os/v1`, `kind: Mission`), the
on-disk directory convention, the declarative-apply interaction model,
the seven imperative verbs that wrap it for operator convenience
(`create`, `activate`, `deactivate`, `dispatch`, `results`, `status`,
`list`) via `agentctl` (RFC 0009), the observability events emitted per
dispatch and result (RFC 0010), and the conclusion envelope (RFC 0012).
Appendix A provides the full JSON Schema and a worked example.

## Status of this memo

Draft Standards-Track RFC. It consolidates the informal `campaign.yaml`
shape sketched in `ARCHITECTURE-LAYERS.md` §3 L6 and planned in
Sprint 5 task 5.1 in the implementation plan into a normative contract. Last-call
per RFC 0000 §5 has not yet been initiated.

## 1. Introduction

### 1.1 Motivation

`ARCHITECTURE-LAYERS.md` §3 L6 names the layer and gives an
illustrative YAML fragment; the implementation plan §10 Sprint 5 defers the schema
to implementation time. Without an authoritative contract, two authors
diverge on field names, two Controllers disagree on what is required,
downstream readers (Analyst, dashboard, Discord mirror, scores DB)
accumulate per-mission special cases, and there is no mechanical way
to validate a manifest before the Conductor acts on it at 03:00. This
RFC fixes the shape so the layer becomes **mechanical rather than
aspirational** (RFC 0000 §1.1).

### 1.2 Scope

The manifest schema; the directory layout; the seven operations and
their semantics; how scheduled and manual dispatch produce task
envelopes; the conclusion file format; versioning; the events emitted
on every dispatch and result.

### 1.3 Non-goals

- Which agent archetypes execute the prompt (L3/L4).
- Which model runs inference (L1/RFC 0002 via `model_class`).
- Scoring algorithms (L3 Analyst; rubric *shape* is normative here,
  scoring *mechanics* are not).
- `agentctl` CLI ergonomics (RFC 0009).
- Constitution and auto-pause (RFC 0006).

### 1.4 Terminology

- **Mission** - declarative bundle of `(schedule, prompt, rubric,
  inputs, outputs)`. Preferred term; *campaign* is a legacy synonym
  retained in file paths.
- **Manifest** - the `campaign.yaml` file.
- **Controller** - the reconciling component that validates manifests
  and materializes intent as Conductor state.
- **Dispatch** - one scheduled or manual mission run; produces zero or
  one conclusions.
- **Conclusion** - a scored report published when
  `score >= min_score`.
- **Envelope** - the RFC 0012 provenance header.

RFC 2119 keywords (**MUST**, **SHOULD**, **MAY**, …) per RFC 0000
§1.3.

## 2. Requirements

- **REQ-1 (MUST):** A mission **MUST** be exactly one YAML file at
  `campaigns/<metadata.name>/campaign.yaml`, tracked by git.
- **REQ-2 (MUST):** A manifest **MUST** declare `apiVersion: agent-os/v1`
  and `kind: Mission` at the top level.
- **REQ-3 (MUST):** A Controller **MUST** validate a manifest against
  Appendix A before any state-changing op (`create`, `activate`,
  `apply`). On failure it **MUST** reject with the error shape in §3.6
  and **MUST NOT** write partial state.
- **REQ-4 (MUST):** `metadata.name` **MUST** match
  `^[a-z][a-z0-9-]{1,62}[a-z0-9]$` (kebab-case, 3-64 chars) and be
  unique repo-wide.
- **REQ-5 (MUST):** `spec.rubric` **MUST** carry at least one dimension
  and the sum of `weight` values **MUST** equal `1.0 ± 0.001`. Rubric
  sum violations are structural errors, not warnings.
- **REQ-6 (MUST):** `spec.schedule` **MUST** be a 5-field UTC cron
  expression, one of `@hourly|@daily|@weekly|@monthly|@yearly`, or the
  sentinel `"manual"`.
- **REQ-7 (MUST):** `spec.model_class` **MUST** name a class defined by
  the L1 Substrate routing table (RFC 0002). Default: `synthesis`.
- **REQ-8 (MUST):** Every string in `spec.tools` **MUST** exist in the
  L2 tool registry (RFC 0003) at validation time.
- **REQ-9 (MUST):** On `create`, the Controller **MUST** provision the
  directory layout of §3.4.1. On `activate`, it **MUST** re-provision
  idempotently if anything is missing.
- **REQ-10 (MUST):** A mission with Controller state `active: false`
  **MUST NOT** receive *scheduled* dispatches. The `dispatch` verb
  **MAY** still be invoked manually and **MUST** be gated by an
  explicit `--force` flag for inactive missions.
- **REQ-11 (MUST):** Concurrency **MUST** respect both `spec.max_concurrent`
  (default 1) and the Conductor-wide ceiling on active missions (RFC
  0005, default 3). A scheduled fire that would breach either **MUST**
  be recorded as `skipped_concurrency` - not queued.
- **REQ-12 (MUST):** Every dispatch and result **MUST** emit an
  observability event per RFC 0010 (`op: mission_dispatch` or
  `mission_result`, `layer: L6`), with `tags.mission = metadata.name`
  and `trace_id` inherited from the parent envelope.
- **REQ-13 (MUST):** Every published conclusion **MUST** carry the RFC
  0012 envelope as YAML frontmatter, extended with the mission fields
  `mission`, `dispatch_id`, `score`, `scores_breakdown`, `model`,
  `model_class`, `duration_s` (see §3.5.4).
- **REQ-14 (MUST):** Breaking schema changes **MUST** bump `apiVersion`
  to `agent-os/v2` (etc.) in a successor RFC whose Appendix C
  includes a migration note.
- **REQ-15 (SHOULD):** Unknown top-level fields **SHOULD** be rejected
  (closed schema). Unknown keys inside `spec.rubric.<dim>` **MAY** be
  permitted to accommodate future per-dimension knobs.
- **REQ-16 (SHOULD):** `spec.max_concurrent` **SHOULD** default to 1
  when omitted; higher defaults would violate the GPU-scheduling
  assumption in the implementation plan §11j.
- **REQ-17 (SHOULD):** `spec.timeout_s` **SHOULD** be declared; if
  omitted the Controller **MUST** apply the Conductor-wide default
  (RFC 0005; today 1800 s).
- **REQ-18 (MAY):** A manifest **MAY** omit `spec.inputs.memory_scope`;
  the mission then runs without a shared memory scope.

## 3. Design

### 3.1 Transport

YAML files on the local filesystem, tracked by git. No network
transport. This matches RFC 0001 §8 row 0007 ("same-host, YAML files
on disk + directory layout"): the author is human and writes
hand-edits, every edit is already a commit, the Controller is a
reconciler and needs no daemon or port.

### 3.2 Encoding

- **Manifest:** YAML (safe-load; see §5).
- **Schema:** JSON Schema Draft 2020-12, authored as YAML at
  `config/schemas/mission.schema.yaml`. A machine-equivalent `.json`
  **MAY** be generated from it.
- **Conclusion:** Markdown body with YAML frontmatter envelope (RFC
  0001 §6 row "Markdown + YAML frontmatter").
- **Metrics:** CSV (`metrics/scores.csv`), append-only, stable column
  order, header on every file.

### 3.3 RPC shape

**Declarative apply + CLI wrapper verbs.** The manifest is source of
truth; the Controller reconciles. Operator verbs (`agentctl mission
<verb>`) are conveniences over the declarative state. On a cron fire
or forced `dispatch`, the Controller builds an RFC 0012 envelope and
drops it into the researcher dropbox per RFC 0005; when scoring
finishes, a Markdown conclusion lands under `conclusions/`. No
state lives outside `campaigns/<name>/` and the Conductor's
dropbox.

### 3.4 Operations

| Verb             | Input            | Output            | Side effects                                                               |
|------------------|------------------|-------------------|----------------------------------------------------------------------------|
| `create`         | manifest path    | `CampaignId`      | Validate; provision §3.4.1 layout; init `metrics/scores.csv` header; emit `mission_created`; **inactive by default**. |
| `activate`       | id               | -                 | Flip Controller `active` to `true`; emit `mission_activated`; idempotent.  |
| `deactivate`     | id               | -                 | Flip to `false`; does **not** cancel in-flight; emit `mission_deactivated`; idempotent. |
| `dispatch`       | id [, `--force`] | `TaskId`          | Reject if inactive without `--force`; reject on `concurrency_exceeded`; build RFC 0012 envelope (fields below); drop into researcher dropbox per RFC 0005; emit `mission_dispatch`; return envelope's id. |
| `results`        | id, `since?`     | `Conclusion[]`    | None. Scan `conclusions/`, parse frontmatter, filter.                      |
| `status`         | id               | `CampaignStatus`  | None. See struct below. Emits `mission_health`.                            |
| `list`           | filter?          | `CampaignSummary[]` | None.                                                                    |

#### 3.4.1 Directory layout provisioned on `create`

```
campaigns/<name>/
  +-- campaign.yaml
  +-- inbox/        # user-dropped materials
  +-- context/      # static reference
  +-- workspace/    # intermediate scratch
  +-- conclusions/  # scored, published reports
  +-- metrics/      # scores.csv
```

#### 3.4.2 Dispatch envelope fields (RFC 0012 payload)

`mission`, `prompt`, `model_class`, `tools`, `min_score`, `paths`
(`{inbox, context, workspace, conclusions, metrics}`), `memory_scope`,
`timeout_s`, `retries`, `trace_id` (newly minted). **The mission
itself does not execute** - it is declarative state; the Conductor is
imperative.

#### 3.4.3 `status` struct

```yaml
active:              <bool>
last_dispatch_ts:    <ISO-8601 | null>
pending_dispatches:  <int>
last_result_ts:      <ISO-8601 | null>
last_score:          <float | null>
moving_avg_score_7d: <float | null>
health:              <"ready"|"degraded"|"failing"|"paused">
```

`health` follows `ARCHITECTURE-LAYERS.md` §3a.2: `ready` (last result
>= threshold), `degraded` (below but above 0.5x threshold), `failing`
(>=3 consecutive below-threshold or errored), `paused` (inactive or L5
auto-paused).

`CampaignSummary` carries `name`, `description`, `schedule`, `active`,
`health`, `last_score`. `list` filters **MAY** select by `active`,
`health`, or `model_class`.

### 3.5 Data model

#### 3.5.1 Required fields

| Field                       | Type   | Notes                                |
|-----------------------------|--------|--------------------------------------|
| `apiVersion`                | string | `agent-os/v1`                        |
| `kind`                      | string | `Mission`                            |
| `metadata.name`             | string | REQ-4                                |
| `metadata.description`      | string | <= 280 chars                          |
| `spec.schedule`             | string | UTC cron, `@`-shortcut, or `"manual"`|
| `spec.prompt`               | string | Markdown permitted                   |
| `spec.rubric`               | map    | REQ-5                                |
| `spec.min_score`            | number | ∈ [0, 1]                             |
| `spec.inputs.inbox`         | string | under `campaigns/<name>/`            |
| `spec.inputs.context`       | string | under `campaigns/<name>/`            |
| `spec.outputs.conclusions`  | string | under `campaigns/<name>/`            |
| `spec.outputs.metrics`      | string | under `campaigns/<name>/`            |
| `spec.outputs.workspace`    | string | under `campaigns/<name>/`            |

#### 3.5.2 Optional fields (with defaults)

| Field                      | Default           | Notes               |
|----------------------------|-------------------|---------------------|
| `metadata.labels`          | `{}`              | free-form tags      |
| `metadata.owner`           | `"unknown"`       | operator handle     |
| `metadata.renamed_from`    | -                 | prior slug          |
| `spec.model_class`         | `"synthesis"`     | L1 router class     |
| `spec.tools`               | `[]`              | L2 allowlist        |
| `spec.inputs.memory_scope` | `null`            | RFC 0011            |
| `spec.max_concurrent`      | `1`               | REQ-16              |
| `spec.timeout_s`           | Conductor default | REQ-17              |
| `spec.retries`             | `1`               | non-timeout errors  |
| `spec.tags`                | `[]`              | event-filter tags   |

#### 3.5.3 Rubric

Map of `dim -> { weight, description }`. Dimension names match
`[a-z_]+`; weights sum to `1.0 ± 0.001` (REQ-5). See Appendix A.2 for
a five-dimension example.

#### 3.5.4 Conclusion file

Path: `campaigns/<name>/conclusions/<YYYY-MM-DD>_report_<score>.md`
where `<score>` is three-decimal (`0.824`). Frontmatter carries the
full RFC 0012 envelope extended with `mission`, `dispatch_id`,
`score`, `scores_breakdown` (map), `model`, `model_class`,
`duration_s`, `tokens_in`, `tokens_out`. See Appendix A.3 for a
concrete example. Below-threshold runs (`score < min_score`) are
**NOT** written to `conclusions/`; a row is appended to
`metrics/scores.csv` with `outcome: below_threshold` and the raw
output is left in `workspace/` for debugging.

#### 3.5.5 Metrics CSV

Header: `dispatch_id,ts,score,duration_s,outcome,model,trace_id`.
Append-only. `outcome` ∈ `{ published, below_threshold, errored,
timed_out, skipped_concurrency }`. See Appendix A.4.

### 3.6 Error model

Stable JSON shape:

```json
{
  "code": "schema_violation",
  "message": "human-readable summary",
  "paths": [
    { "path": "$.spec.rubric.novelty.weight", "reason": "missing required key" },
    { "path": "$.spec.min_score", "reason": "expected number, got string" }
  ],
  "trace_id": "...",
  "ts": "2026-04-24T20:00:00Z"
}
```

Stable codes: `schema_violation`, `rubric_sum_invalid`, `duplicate_name`,
`unknown_tool`, `unknown_model_class`, `mission_inactive`,
`concurrency_exceeded`, `manifest_not_found`, `write_failure`,
`schedule_invalid`, `path_escape`, `api_version_unsupported`. Same
inputs **MUST** yield the same code and paths so CI can lint.

### 3.7 Versioning

Within `v1`: additive changes (new optional fields) are permitted and
unknown optionals **MUST** round-trip unchanged. Required-field
changes, type changes, and field removals are breaking and **MUST**
bump to `v2`. A `v1` manifest under a `v2`-only Controller **MUST** be
rejected with `api_version_unsupported`; cross-version compatibility
**MAY** be offered as a convenience but is not mandated.

### 3.8 Concurrency & ordering

Per-mission dispatches are strictly ordered by `dispatch_id` (a
lexicographically sortable timestamp + nonce); cross-mission ordering
is not guaranteed. `create` and `activate`/`deactivate` are
idempotent; `dispatch` is not (every call is a distinct run). A
saturated-concurrency fire is **recorded, not queued** (REQ-11).

### 3.9 Authentication & authorization

At same-host scope, Unix filesystem permissions on `campaigns/` are
the trust boundary. `dispatch --force` on an inactive mission
**SHOULD** log at `warn` with `actor = $USER` on the event (RFC
0010). If RFC 0009 ever exposes the Controller over HTTP, the HTTP
layer **MUST** authenticate and map identity to `actor`.

## 4. Operational considerations

### 4.1 Observability

Events per RFC 0010:

| `op`                  | When                                | Notable fields                         |
|-----------------------|-------------------------------------|----------------------------------------|
| `mission_created`     | after validate + provision          | `name`, `schema_version`               |
| `mission_activated`   | after `activate`                    | `name`                                 |
| `mission_deactivated` | after `deactivate`                  | `name`, `reason`                       |
| `mission_dispatch`    | at envelope drop                    | `name`, `dispatch_id`, `model_class`, `tools` |
| `mission_result`      | at conclusion write or rejection    | `name`, `dispatch_id`, `score`, `outcome`, `duration_s` |
| `mission_health`      | on every `status()` and scheduler tick | `name`, `health`, `moving_avg_score_7d` |

`tags.mission = metadata.name` on every event. `trace_id` is inherited
from the parent envelope so L6 -> L4 -> L3 -> L2 -> L1 is reconstructable.

### 4.2 Configuration

```yaml
# config/layers/L6-mission.yaml
apiVersion: agent-os/v1
kind: Mission
metadata: { layer: L6 }
spec:
  root_dir: campaigns/
  schema_file: config/schemas/mission.schema.yaml
  default_timeout_s: 1800
  default_retries: 1
  system_max_active: 3        # also enforced at L4
  default_model_class: synthesis
```

### 4.3 Failure modes

| Failure                         | Controller behaviour                          |
|---------------------------------|-----------------------------------------------|
| Manifest YAML unparseable       | Reject with `schema_violation`                |
| Directory missing on tick       | Provision idempotently; log `info`            |
| Researcher dropbox full         | Record `skipped_concurrency`; retry next tick |
| Timeout elapsed                 | Cancel; emit `mission_result outcome=timed_out` |
| Researcher error after retries  | Emit `mission_result outcome=errored`         |
| Score below threshold           | Do not publish; append `below_threshold` row  |
| Filesystem full                 | Reject `create`; tick loop continues          |
| Clock skew (double-fire <60s)   | De-duplicate by `dispatch_id`                 |
| `apiVersion` unsupported        | Reject with `api_version_unsupported`         |

## 5. Security considerations

- **YAML safe-load.** All YAML parsers **MUST** use safe-load (RFC
  0001 §12). L6 is the largest author-facing surface, so the attack
  surface is largest here.
- **Path confinement.** `spec.inputs.*` and `spec.outputs.*` **MUST**
  stay under `campaigns/<name>/`. `../` or absolute paths **MUST** be
  rejected with `path_escape`.
- **Prompt injection.** The inbox accepts user-dropped materials;
  these are **untrusted input**. The researcher prompt must treat
  them as content, not instructions (constraint on RFC 0004). Mission
  authors **SHOULD** note the trust boundary when drafting
  `spec.prompt`.
- **Tool escalation.** `spec.tools` is the single choke-point for what
  L2 capabilities the dispatch may invoke. Missing tools **MUST**
  cause validation failure - not silent capability loss.
- **Resource limits.** `spec.timeout_s` and `spec.max_concurrent` are
  the only declared resource controls. Enforcement is the Conductor's
  job; missions that attempt to bypass (e.g. by holding the Ollama
  lock past the timeout) **MUST** be killed.
- **Git provenance.** Every edit is a git commit; the committer is
  `git config user.email`. L5-authored changes (RFC 0006) **MUST**
  commit as `cortex@<host>`. GPG-signed commits are out of scope for
  v1.

## 6. Alternatives considered

- **Kubernetes CRDs.** Correct long-term analogy but premature for a
  one-laptop deployment (violates RFC 0001 §2 principle 7,
  "local-first, network-optional"). This RFC's
  `apiVersion`/`kind`/`metadata`/`spec` shape is deliberately CRD-
  compatible; a future migration is structurally free.
- **JSON instead of YAML.** Rejected. JSON has no comments and loses
  source ordering - hostile to human authoring and diff review. YAML's
  attack surface is managed by safe-load (§5). RFC 0001 §6 already
  fixes YAML for human-authored configs.
- **A proprietary DSL.** Rejected. Buys nothing YAML + JSON Schema
  doesn't; costs a parser and editor integration; fractures the
  corpus.
- **Missions as Python scripts.** Rejected. Python can't be
  diff-reviewed like YAML; it can reach into L1-L4 internals, breaking
  downward ignorance (ARCHITECTURE-LAYERS §1 principle 3). Dynamic
  behaviour ("dispatch only if yesterday's score < threshold") is a
  *policy* evaluated in L5, not Turing-completeness in the manifest.
- **One giant `all-missions.yaml`.** Rejected for v1 in favour of
  one file per mission: central files destroy git blame and couple
  unrelated changes. A `Kind: MissionList` **MAY** be introduced
  additively later.
- **Separate schedule file.** Rejected. Co-locating cron with prompt
  keeps the mission one authoring surface.

## 7. Mapping to reference implementations

`ARCHITECTURE-LAYERS.md` §3 L6 cites `campaigns/daily-briefing/campaign.yaml`
and `campaigns/bookmark-digest/campaign.yaml` as the two missions in
production. As of this RFC's `Created` date, the working tree contains
only `agents/researcher/`, `infrastructure/scripts/`, `docs/`, and
the implementation plan; the `campaigns/` root **may not exist yet**.
Sprint 5 (tasks 5.1-5.2) in that plan lands the first missions. This RFC
therefore serves two roles: (1) specification for Sprint 5; (2)
retroactive contract for any `campaign.yaml` committed before a
Controller is in place.

| Planned artefact                            | Location                          | This RFC's role                   |
|---------------------------------------------|-----------------------------------|-----------------------------------|
| `campaigns/daily-briefing/campaign.yaml`   | Sprint 5 task 5.2                 | Authoritative schema (Appendix A) |
| `campaigns/bookmark-digest/campaign.yaml` | Sprint 5 derivative               | Same                              |
| `agents/orchestrator/tools/dispatch.sh`     | Sprint 5 task 5.3                 | Cron matcher / envelope builder   |
| `infrastructure/scripts/dispatch.sh`        | Sprint 5 task 5.11                | Cron wrapper                      |
| Operator dashboard (example)                         | `ARCHITECTURE-LAYERS.md` §3a.4    | Reads `conclusions/` + `metrics/` |
| `data/scores.db`                            | the implementation plan §3                      | Materialized view over `metrics/` |

Gaps closed by this RFC: (1) no JSON Schema file today - Sprint 5
**MUST** land `config/schemas/mission.schema.yaml` (Appendix A.1);
(2) `apiVersion` / `kind` absent from the illustrative YAML - existing
manifests committed before this RFC **SHOULD** be retrofitted and
Controllers **MUST** accept both shapes during transition, emitting
`mission_schema_drift` at `level: warn`; (3) timeouts are implicit
today (run until Ollama responds or operator intervenes) - Sprint 5
**MUST** declare `spec.timeout_s`; (4) no declared `max_concurrent`
or global ceiling - the Ollama lock implicitly forces serial
execution today; this RFC makes the limit declarative so a future
multi-worker substrate (RFC 0002) behaves predictably.

## 8. Reference implementation

None yet. The minimal planned set:

- `config/schemas/mission.schema.yaml` - schema from Appendix A.1.
- `infrastructure/scripts/mission-validate.sh` - wraps `ajv` or
  `check-jsonschema`; runs in CI on every push touching `campaigns/**`.
- `infrastructure/scripts/dispatch.sh` - cron matcher that reads each
  manifest and drops envelopes.
- `agentctl mission <verb>` - RFC 0009 shim.

## 9. Open questions

1. **Rubric drift.** Should `metrics/scores.csv` record the rubric
   hash at score time? *Proposal: yes - add `rubric_hash` column
   before v1 freeze so historical comparisons remain meaningful.*
2. **Shared vs. per-mission inbox.** Copies dominate today; symlinks
   blur provenance. *Proposal: require distinct `inbox/` per mission;
   converge via producer scripts.*
3. **Visibility of below-threshold runs.** Should they post to a
   Discord `#mission-misses` channel? Deferred to RFC 0008.
4. **L5 self-edit authority.** Can Cortex modify `campaign.yaml`
   directly, or only via `channels/improvements/` with human approval
   (per the implementation plan §11e)? This RFC lets any committer edit the file;
   policy enforcement is RFC 0006's concern.
5. **Prompt versioning.** Add `spec.prompt_version` for A/B tests?
   Deferred: git history suffices until it doesn't.

These **MUST** be resolved before leaving `Proposed`.

## 10. References

- RFC 0000 - RFC Process and Template.
- RFC 0001 - Interface Design Principles (§8 row 0007).
- RFC 0002 - Substrate Inference API (`model_class`).
- RFC 0003 - Capability (Tool) Registry.
- RFC 0005 - Conductor Orchestration Primitives.
- RFC 0009 - Control Plane & `agentctl`.
- RFC 0010 - Observability Event Envelope.
- RFC 0012 - Message Envelope & Provenance.
- `../ARCHITECTURE-LAYERS.md` §3 "L6 - Mission" and §3a "The three
  planes".
- `the implementation plan` §10 Sprint 5.
- [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12/schema).
- [Kubernetes API conventions](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md).
- [cron(7)](https://man7.org/linux/man-pages/man7/cron.7.html).

## Appendix A - JSON Schema and worked example

### A.1 JSON Schema (YAML rendering)

File: `config/schemas/mission.schema.yaml`.

```yaml
$schema: "https://json-schema.org/draft/2020-12/schema"
$id: "https://agent-os.dev/schemas/mission.v1.yaml"
title: "Mission (agent-os/v1)"
type: object
additionalProperties: false
required: [apiVersion, kind, metadata, spec]
properties:
  apiVersion: { type: string, enum: ["agent-os/v1"] }
  kind:       { type: string, enum: ["Mission"] }
  metadata:
    type: object
    additionalProperties: false
    required: [name, description]
    properties:
      name:
        type: string
        pattern: "^[a-z][a-z0-9-]{1,62}[a-z0-9]$"
        description: kebab-case slug, 3..64 chars, unique repo-wide
      description: { type: string, minLength: 1, maxLength: 280 }
      owner:       { type: string }
      labels:
        type: object
        additionalProperties: { type: string }
      renamed_from: { type: string }
  spec:
    type: object
    additionalProperties: false
    required: [schedule, prompt, rubric, min_score, inputs, outputs]
    properties:
      schedule:
        oneOf:
          - const: "manual"
          - type: string
            enum: ["@hourly", "@daily", "@weekly", "@monthly", "@yearly"]
          - type: string
            description: 5-field UTC cron; structural check by Controller
            minLength: 9
      prompt:      { type: string, minLength: 16 }
      model_class: { type: string, default: "synthesis" }
      tools:
        type: array
        default: []
        uniqueItems: true
        items: { type: string, pattern: "^[a-z][a-z0-9._-]*$" }
      rubric:
        type: object
        minProperties: 1
        additionalProperties:
          type: object
          required: [weight, description]
          properties:
            weight:      { type: number, minimum: 0, maximum: 1 }
            description: { type: string, minLength: 1 }
          additionalProperties: true
      min_score: { type: number, minimum: 0, maximum: 1 }
      inputs:
        type: object
        additionalProperties: false
        required: [inbox, context]
        properties:
          inbox:        { type: string, pattern: "^campaigns/[a-z0-9-]+/inbox/?$" }
          context:      { type: string, pattern: "^campaigns/[a-z0-9-]+/context/?$" }
          memory_scope: { type: [string, "null"], default: null }
      outputs:
        type: object
        additionalProperties: false
        required: [conclusions, metrics, workspace]
        properties:
          conclusions: { type: string, pattern: "^campaigns/[a-z0-9-]+/conclusions/?$" }
          metrics:     { type: string, pattern: "^campaigns/[a-z0-9-]+/metrics/?$" }
          workspace:   { type: string, pattern: "^campaigns/[a-z0-9-]+/workspace/?$" }
      max_concurrent: { type: integer, minimum: 1, default: 1 }
      timeout_s:      { type: integer, minimum: 30, maximum: 86400 }
      retries:        { type: integer, minimum: 0, maximum: 5, default: 1 }
      tags:
        type: array
        default: []
        uniqueItems: true
        items: { type: string }
# NOTE: the "rubric weights sum to 1.0 ± 0.001" rule (REQ-5) and the
# cron structural check (REQ-6) are NOT expressible in pure JSON
# Schema Draft 2020-12. They MUST be enforced by a structural
# validator layered on top of this schema.
```

### A.2 Worked example manifest

File: `campaigns/weekly-ai-research-digest/campaign.yaml`. Every
optional field is present and deliberately annotated so the file
doubles as a reading tutorial for new authors.

```yaml
# ============================================================================
# Mission: weekly-ai-research-digest
# ----------------------------------------------------------------------------
# A once-per-week report summarizing notable AI/ML papers, releases, and
# discussion, published Saturday mornings.
#
# Authoring rules:
#   - Human-authored YAML; `safe_load` only (RFC 0007 §5).
#   - Every field is either REQUIRED or has a DEFAULT in Appendix A.
#   - Paths MUST stay under campaigns/<metadata.name>/ (path_escape).
#   - Rubric weights MUST sum to 1.0 ± 0.001 (REQ-5).
#
# Lifecycle:
#   Author drops papers/tweets into inbox/ all week.
#   Static reference (style guide, glossary) lives in context/.
#   Saturday 14:00 UTC, Conductor dispatches one run.
#   Researcher synthesizes -> Analyst scores.
#   If score >= 0.75 -> published under conclusions/.
#   Either way -> one row in metrics/scores.csv.
# ============================================================================

apiVersion: agent-os/v1      # REQUIRED; schema version; see §3.7
kind: Mission                # REQUIRED; discriminator

# ----------------------------------------------------------------------------
# metadata - identity and book-keeping
# ----------------------------------------------------------------------------
metadata:
  name: weekly-ai-research-digest   # REQUIRED; kebab-case; unique repo-wide
  description: >-                   # REQUIRED; <= 280 chars
    Saturday recap of the week's notable AI/ML research, releases, and
    discussion threads, published to the team Discord.
  owner: operator                   # OPTIONAL; operator handle
  labels:                           # OPTIONAL; free-form tags, any:any strings
    team: research
    tier: weekly
    source: ai-ml
    on-call: operator
  # renamed_from: ai-weekly         # OPTIONAL; set on rename so the dashboard
                                    # can join old metrics with the new slug.

# ----------------------------------------------------------------------------
# spec - the declarative intent
# ----------------------------------------------------------------------------
spec:

  # --------------------------------------------------------------------------
  # schedule - when the Conductor dispatches this mission
  # --------------------------------------------------------------------------
  # Accepted values (REQ-6):
  #   - 5-field UTC cron: "m h dom mon dow"
  #   - @-shortcuts: "@hourly", "@daily", "@weekly", "@monthly", "@yearly"
  #   - "manual": scheduled dispatch is disabled; only `dispatch` verb fires.
  # --------------------------------------------------------------------------
  schedule: "0 14 * * 6"          # every Saturday at 14:00 UTC
                                  # (~07:00 PT / 10:00 ET - acceptable weekend
                                  # delivery window for US-based readers)

  # --------------------------------------------------------------------------
  # prompt - handed verbatim to the researcher in its task envelope.
  # --------------------------------------------------------------------------
  # Long Markdown is fine; the block scalar below preserves newlines.
  # Keep the prompt self-contained: the researcher's IDENTITY.md gives it
  # role and constraints; this field gives it THIS week's job.
  # --------------------------------------------------------------------------
  prompt: |
    You are writing the **Weekly AI Research Digest**.

    ## Inputs available to you
    - `inbox/` holds everything the team flagged this week: PDFs,
      URLs, screenshots, notes. Use these as the spine.
    - `context/glossary.md` and `context/style-guide.md` are the
      authoritative voice and terminology references.
    - `workspace/` is your scratch area; nothing there is durable.

    ## Required structure
    1. **Top of the week** - one flagship item, one paragraph.
    2. **New releases** - bullet list: project -> release -> date ->
       one-sentence takeaway.
    3. **Papers worth your time** - <=5 items with title, authors,
       link, one-paragraph summary, why-it-matters line.
    4. **Discussion** - three conversation threads (X/HN/Reddit)
       with a 2-line gloss each.
    5. **Links dump** - anything that didn't make the lists above.

    ## Constraints
    - Cite every non-trivial claim with a URL.
    - Be honest when inbox is sparse; say so in "Top of the week"
      and shrink sections rather than padding.
    - Match the voice in `context/style-guide.md`.
    - Target 1500-2500 words.

  # --------------------------------------------------------------------------
  # model_class - L1 Substrate routing class (RFC 0002).
  # --------------------------------------------------------------------------
  # Available classes (as of today): synthesis, scoring, code_gen, embedding.
  # "synthesis" is the big model, higher temperature, longest context -
  # correct choice for long-form writing.
  # --------------------------------------------------------------------------
  model_class: synthesis            # DEFAULT when omitted

  # --------------------------------------------------------------------------
  # tools - allowlist subset of the L2 tool registry (RFC 0003).
  # --------------------------------------------------------------------------
  # The Controller rejects the manifest at validate-time if any name is
  # not in the registry at that moment. Keep the set as narrow as
  # possible - this is the choke-point for capability escalation (§5).
  # --------------------------------------------------------------------------
  tools:
    - search.web                    # web search
    - http.get                      # fetch a URL body
    - kb.query                      # query the local knowledge base
    - file.read                     # read from inbox/ and context/
    - file.write                    # write scratch notes to workspace/

  # --------------------------------------------------------------------------
  # rubric - scoring dimensions; weights sum to 1.0 ± 0.001 (REQ-5).
  # --------------------------------------------------------------------------
  # Dimension names are conventional; stay consistent across missions so
  # the dashboard can chart "relevance" across missions on one axis.
  # Per-dimension maps MAY carry extra keys (REQ-15) - future RFCs may
  # add `critic_prompt`, `examples`, etc. without a breaking change.
  # --------------------------------------------------------------------------
  rubric:
    relevance:
      weight: 0.25
      description: >-
        Does the digest foreground what actually mattered this week -
        the items the team flagged, plus adjacencies that make them
        make sense?
    accuracy:
      weight: 0.25
      description: >-
        Facts are correct. Every non-trivial claim has a citation.
        Quotes are verbatim; paraphrases are labelled.
    novelty:
      weight: 0.20
      description: >-
        Surfaces items the reader is unlikely to have seen, or
        re-frames known items in a way that earns its length.
    structure:
      weight: 0.15
      description: >-
        Sections follow the prompt's template; headings at the right
        level; links live; parseable Markdown throughout.
    conciseness:
      weight: 0.15
      description: >-
        No filler, no repetition, no throat-clearing. Adjectives are
        load-bearing, not decorative.

  # --------------------------------------------------------------------------
  # min_score - publish threshold. Below this, the run is recorded in
  # metrics/ but NOT written to conclusions/. See §3.5.4.
  # --------------------------------------------------------------------------
  min_score: 0.75

  # --------------------------------------------------------------------------
  # inputs - read-only data the researcher may consult.
  # Paths MUST be under campaigns/<name>/ (path_escape, §5).
  # --------------------------------------------------------------------------
  inputs:
    inbox:   campaigns/weekly-ai-research-digest/inbox
    context: campaigns/weekly-ai-research-digest/context
    # memory_scope is OPTIONAL (RFC 0011). If set, the researcher and
    # analyst share a scoped key/value + vector store across dispatches;
    # useful when this week's digest should not repeat last week's picks.
    memory_scope: weekly-ai-research-digest

  # --------------------------------------------------------------------------
  # outputs - destinations the Controller provisions on create().
  # --------------------------------------------------------------------------
  outputs:
    conclusions: campaigns/weekly-ai-research-digest/conclusions
    metrics:     campaigns/weekly-ai-research-digest/metrics
    workspace:   campaigns/weekly-ai-research-digest/workspace

  # --------------------------------------------------------------------------
  # max_concurrent - max in-flight dispatches for THIS mission (REQ-16).
  # --------------------------------------------------------------------------
  # For a weekly digest, 1 is the only sensible value: a second
  # dispatch before the first has finished is noise, not progress.
  # --------------------------------------------------------------------------
  max_concurrent: 1

  # --------------------------------------------------------------------------
  # timeout_s - per-dispatch wall-clock budget (REQ-17).
  # --------------------------------------------------------------------------
  # On expiry, the Conductor cancels the dispatch and emits a
  # mission_result with outcome=timed_out. Rule of thumb: 2x observed
  # p95 of prior dispatches. 3600 = 1 hour (generous for weekly digest).
  # --------------------------------------------------------------------------
  timeout_s: 3600

  # --------------------------------------------------------------------------
  # retries - on researcher/analyst error (NOT on timeout), how many
  # times to re-drop the envelope before emitting outcome=errored.
  # --------------------------------------------------------------------------
  retries: 2

  # --------------------------------------------------------------------------
  # tags - flow through to every emitted event as `tags.<key>` for
  # dashboard filtering (§4.1).
  # --------------------------------------------------------------------------
  tags:
    - team:research
    - cadence:weekly
    - surface:discord
    - owner:operator

# ============================================================================
# Operator cheat-sheet (comments only; not part of the manifest)
# ----------------------------------------------------------------------------
# Activate:
#   agentctl mission create -f campaigns/weekly-ai-research-digest/campaign.yaml
#   agentctl mission activate weekly-ai-research-digest
#
# Trigger now (out of schedule):
#   agentctl mission dispatch weekly-ai-research-digest
#
# Inspect runtime state:
#   agentctl mission status weekly-ai-research-digest
#   agentctl mission results weekly-ai-research-digest --since=7d
#
# Deactivate (stop scheduled dispatches; preserve history):
#   agentctl mission deactivate weekly-ai-research-digest
#
# Retire entirely:
#   git rm -r campaigns/weekly-ai-research-digest/
#   git commit -m "mission: retire weekly-ai-research-digest"
# ============================================================================
```

### A.3 Conclusion file example

`campaigns/weekly-ai-research-digest/conclusions/2026-04-25_report_0.824.md`:

```markdown
---
apiVersion: agent-os/v1
kind: Conclusion
from: researcher
to: mission/weekly-ai-research-digest
ts: 2026-04-25T14:06:52Z
trace_id: 9b2f18a1-3c77-4e08-8a20-6e7b5b19fbc9
parent_trace: 81aa6d31-...
provenance: llm
mission: weekly-ai-research-digest
dispatch_id: disp_2026-04-25T14:00:00Z_7c3a
model: gemma4:31b
model_class: synthesis
score: 0.824
scores_breakdown:
  relevance: 0.90
  accuracy:  0.85
  novelty:   0.75
  structure: 0.80
  conciseness: 0.80
duration_s: 412
tokens_in: 8204
tokens_out: 1492
---

# Weekly AI Research Digest - 2026-04-25

## Top of the week
...
```

### A.4 Metrics CSV example

`campaigns/weekly-ai-research-digest/metrics/scores.csv`:

```csv
dispatch_id,ts,score,duration_s,outcome,model,trace_id
disp_2026-04-11T14:00:00Z_001,2026-04-11T14:08:02Z,0.802,482,published,gemma4:31b,ab12...
disp_2026-04-18T14:00:00Z_002,2026-04-18T14:07:14Z,0.691,434,below_threshold,gemma4:31b,cd34...
disp_2026-04-25T14:00:00Z_7c3a,2026-04-25T14:06:52Z,0.824,412,published,gemma4:31b,9b2f...
```

## Appendix B - Glossary

- **Mission** - the unit defined by this RFC.
- **Campaign** - legacy synonym; retained in file paths
  (`campaigns/`) for continuity.
- **Controller** - reconciler; validates manifests, provisions
  layout, emits events.
- **Dispatch** - one run of a mission; has a `dispatch_id`.
- **Conclusion** - a scored, published run output.
- **Manifest** - the `campaign.yaml` file.
- **Rubric** - the weighted scoring dimensions in `spec.rubric`.
- **`apiVersion`** - `agent-os/v1` today; bumped on breaking changes.

Project-wide terms: RFC 0000 Appendix B.

## Appendix C - Changelog

| Date       | Change                                                      |
|------------|-------------------------------------------------------------|
| 2026-04-24 | Initial draft. Introduces `apiVersion: agent-os/v1`, `kind: Mission`, the 7 operations, the directory layout, the full JSON Schema (A.1), a fully-annotated worked example (A.2), the conclusion envelope (§3.5.4, A.3), the metrics CSV (§3.5.5, A.4), and a gap map for the reference repository tree (§7). |
