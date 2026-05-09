# RFC 0004 - Agent Runtime Contract

| Field         | Value                                       |
|---------------|---------------------------------------------|
| Number        | 0004                                        |
| Title         | Agent Runtime Contract                      |
| Status        | Draft                                       |
| Type          | Standards Track                             |
| Layer / Plane | L3 (Agent)                                  |
| Author        | Agent-OS maintainers                        |
| Created       | 2026-04-24                                  |
| Updated       | 2026-04-24                                  |
| Supersedes    | -                                           |
| Superseded-by | -                                           |
| Requires      | RFC 0000, RFC 0001, RFC 0003, RFC 0010, RFC 0011, RFC 0012 |
| Companion     | `../ARCHITECTURE-LAYERS.md` §3 (L3)         |

## Abstract

This RFC specifies the **L3 Agent** interface: the contract by which the
Conductor (L4) and other callers invoke a cognitive unit - a role, a prompt,
a tool allowlist, and a memory scope. Agents are pure functions over the
Substrate (L1) and Capability (L2) layers: `(input, state) -> (output,
new state)`. They know nothing about cron, dispatch, campaigns, or
evolution. This RFC defines the on-disk agent layout, the invocation
transport (process spawn + file-drop), the six core operations
(`create`, `invoke`, `read_state`, `write_state`, `health`, `describe`),
the five canonical archetypes (Producer, Critic, Planner, Messenger,
Scheduler), the three memory tiers (hot/warm/cold), the error model, the
emitted event envelope, and the versioning and concurrency rules.

## Status of this memo

Draft. Inherits transport/encoding defaults from RFC 0001 §8 row
0004. Prerequisite for RFC 0005 (Conductor), which cannot dispatch
work without a stable L3 invocation contract.

## 1. Introduction

### 1.1 Motivation

Today a typical deployment has one partially-scaffolded agent
(`agents/researcher/tools/`) and four archetypes described in
`ARCHITECTURE-LAYERS.md` §3 - Analyst, Cortex, Herald, Orchestrator -
that exist as conceptual roles. Without a standard descriptor, entry
point, event, and memory-scope API:

- New agents copy the researcher layout by eyeball; subtle drifts
  accumulate.
- The Conductor (RFC 0005) cannot discover an agent's role, tool
  allowlist, or model class without reading a human README.
- Observability (RFC 0010) cannot attribute tokens or tool usage
  uniformly.
- Evolution (RFC 0006) cannot bump a prompt and roll back cleanly
  because there is no version identifier on what changed.

This RFC closes those gaps by specifying one on-disk layout, one
invocation transport, and one event envelope for every agent. It does
**not** specify what an individual agent *does* - that is the job of
its `prompt.md` and `descriptor.yaml`.

### 1.2 Scope

**In scope:** on-disk directory layout; invocation contract; six
operations; five archetypes; three memory tiers; error model;
versioning; concurrency; the single event per invocation.

**Out of scope:** what an agent thinks (prompt); scheduling and
routing (RFC 0005); physical memory storage (RFC 0011); tool registry
(RFC 0003); model selection (RFC 0002); prompt evolution (RFC 0006).

### 1.3 Non-goals

- Does **not** mandate a programming language. The contract is a
  directory layout and a process-spawn transport.
- Does **not** mandate in-process execution (MAY-option per §3.8).
- Does **not** specify prompt-engineering conventions.

### 1.4 Terminology

RFC 2119 keywords per RFC 0000 §1.3. Additionally:

- **Agent** - an L3 cognitive unit at `agents/<name>/`.
- **Descriptor** - the machine-readable `descriptor.yaml`.
- **Generation** - monotonic integer version; `<name>@<int>`.
- **Dropbox** - `coordination/dropbox/<agent>/`, the agent's inbound
  queue (RFC 0001 §8 row 0004).
- **Envelope** - YAML-frontmatter + Markdown message (RFC 0012).
- **Archetype** - one of Producer, Critic, Planner, Messenger,
  Scheduler (per `ARCHITECTURE-LAYERS.md` §3).
- **Scope** - `hot`, `warm`, or `cold` memory tier.

## 2. Requirements

The following are normative. Bold **UPPERCASE** keywords carry their
RFC 2119 meaning; lowercase has ordinary English meaning.

**Identity & layout.**

- **REQ-1 (MUST):** Every agent **MUST** live at `agents/<name>/`
  where `<name>` matches `^[a-z][a-z0-9-]{1,39}$`.
- **REQ-2 (MUST):** Every agent directory **MUST** contain `run.sh`,
  `prompt.md`, and `descriptor.yaml`; **SHOULD** contain `tools/`;
  **MAY** contain `memory/` with `hot.md`, `warm/`, `cold/`. Missing
  `memory/` implies the agent is stateless.
- **REQ-3 (MUST):** `descriptor.yaml` **MUST** validate against the
  JSON Schema in §3.5.2.

**Invocation & hand-off.**

- **REQ-4 (MUST):** An agent **MUST** be invokable by spawning
  `agents/<name>/run.sh` with the repository root as `cwd`.
- **REQ-5 (MUST):** The default transport **MUST** be file-drop: the
  caller writes an RFC 0012 envelope to
  `coordination/dropbox/<name>/`, then spawns `run.sh`.
- **REQ-6 (SHOULD):** `run.sh` **SHOULD** process pending envelopes
  in lexicographic filename order (= arrival order under ULIDs).
- **REQ-7 (MAY):** An agent **MAY** support an in-process mode for
  latency-critical callers (§3.8); must declare
  `invocation.mode: in_process` and expose a language entry point.
- **REQ-8 (MUST):** An agent **MUST** write its output as an RFC 0012
  envelope to the dropbox of the next agent (or to
  `coordination/channels/tasks/` for terminal results).
- **REQ-9 (MUST):** An agent **MUST NOT** delete its input envelope
  until the output is fsync'd. On failure the input **MUST** remain.

**Observability & health.**

- **REQ-10 (MUST):** Every invocation **MUST** emit exactly one event
  per RFC 0010 with the fields enumerated in §4.1.
- **REQ-11 (SHOULD):** `run.sh` **SHOULD** emit events for individual
  tool calls it makes, tagged with the enclosing `trace_id`.
- **REQ-12 (MUST):** `run.sh --health` **MUST** return the standard
  health JSON within 5 seconds and **MUST NOT** invoke any model.

**Versioning & policy.**

- **REQ-13 (MUST):** An agent **MUST** be identified by
  `<name>@<generation>`. The generation **MUST** be bumped whenever
  `prompt.md` or `descriptor.yaml` changes behaviourally.
- **REQ-14 (SHOULD):** Prior generations **SHOULD** remain
  reproducible from git; their descriptors **SHOULD NOT** be deleted.
- **REQ-15 (MUST):** An agent **MUST NOT** invoke a tool absent from
  its descriptor's `tools` allowlist (L2 enforces per RFC 0003).
- **REQ-16 (MUST):** An agent **MUST NOT** request a model outside
  its descriptor's `model_class` (L1 enforces per RFC 0002).

**Concurrency.**

- **REQ-17 (SHOULD):** Stateful agents (those writing to `warm/` or
  `cold/`) **SHOULD** be serialized per-instance (§3.8).
- **REQ-18 (MAY):** Stateless critic-style agents **MAY** be invoked
  concurrently when the descriptor declares `concurrency: parallel`.

## 3. Design

### 3.1 Transport

**Default:** process spawn + **file-drop** for input and output
envelopes (RFC 0001 §8 row 0004). Rationale per RFC 0001 §2:
debuggable with `ls`/`cat`/`tail`; survives restarts; each envelope
is a standalone audit record; no daemon or port.

Concretely:

1. The caller (typically the Conductor) **MUST** write an envelope to
   `coordination/dropbox/<agent>/<ts>-<ulid>.md` per RFC 0012.
2. The caller **MUST** then spawn `agents/<agent>/run.sh` with the
   repository root as `cwd` and `AGENT_NAME=<agent>` in the env.
3. `run.sh` **MUST** read its dropbox, process pending envelopes,
   write outputs to the downstream dropbox, and emit one RFC 0010
   event per processed input.
4. On success, `run.sh` **MUST** move the input to
   `coordination/dropbox/<agent>/.done/` (not delete) for audit. RFC
   0005 defines retention.

### 3.2 Encoding

Messages are RFC 0012 envelopes (YAML frontmatter + Markdown body) -
the §8 default for L3, preserving the human-authored nature of
prompts and intermediate content. `descriptor.yaml` is YAML
validated against a JSON Schema (§3.5.2). State reads/writes emit
JSON on stdout (machine consumers only).

### 3.3 RPC shape

**File-drop + polling** (RFC 0001 §7). One envelope in, one or more
envelopes out; no long-lived connection, no session state. The agent
runs to completion, fsyncs outputs, and exits. Exit code 0 means
"invocation finished - consult the emitted event and the output
envelope for the outcome."

### 3.4 Operations

The L3 API comprises six operations, invocable from L4 via a thin
library (shell helpers today, Python tomorrow):

| # | Operation | Inputs | Output | Errors |
|---|-----------|--------|--------|--------|
| 1 | `create`       | `role, prompt_file, tools, memory_scope, model_class` | `AgentId` = `<name>@<gen>` | `EINVAL`, `EEXIST`, `EACCES` |
| 2 | `invoke`       | `agent_id, input_msg`       | `{outcome, output_msg?, event}` | see §3.6 |
| 3 | `read_state`   | `agent_id, scope`           | `{scope, entries, cursor}` JSON  | `ENOENT` |
| 4 | `write_state`  | `agent_id, scope, delta`    | `None`                           | `ENOENT`, `EACCES`, `EINVAL` |
| 5 | `health`       | `agent_id`                  | `HealthStatus` (below)           | none |
| 6 | `describe`     | `agent_id`                  | `AgentDescriptor`                | `ENOENT` |

- **`create`** registers an agent or bumps its descriptor.
  Idempotent. `role` is one of the five archetypes (§3.10); `tools`
  must exist in the L2 registry (RFC 0003); `memory_scope ⊆ {hot,
  warm, cold}`; `model_class` is a class from the L1 router (e.g.
  `synthesis`, `scoring`, `code_gen`).
- **`invoke`** runs the agent against exactly one input envelope.
  Caller writes the envelope to the dropbox, spawns `run.sh`, waits
  for exit, reads the emitted event. Serialized per instance by
  default (§3.8). Outcomes per §3.6.
- **`read_state`** delegates to RFC 0011; **MUST NOT** mutate or wake
  the LLM.
- **`write_state`** takes a JSON delta with `op ∈ {append, upsert,
  delete}` per RFC 0011. Atomic per-delta; serializes with the same
  lock as `invoke`.
- **`health`** (per RFC 0000 §3a.2) **MUST** always return a status,
  even when the agent is broken. Schema:

```json
{
  "status":  "ready" | "degraded" | "failing" | "paused",
  "message": "<one line>",
  "checks": [
    {"name": "descriptor_valid", "ok": true,  "detail": "..."},
    {"name": "dropbox_writable", "ok": true,  "detail": "..."},
    {"name": "tools_available",  "ok": true,  "detail": "5/5"},
    {"name": "model_reachable",  "ok": false, "detail": "..."}
  ],
  "last_ok": "2026-04-24T19:50:00Z", "last_fail": null
}
```

- **`describe`** returns the descriptor plus derived fields
  `prompt_sha256`, `generation`, `last_modified`, `archetype`.
  Read-only, cheap.

### 3.5 Data model

#### 3.5.1 On-disk layout

Every agent directory MUST conform to this layout:

```
agents/<name>/
+-- run.sh                    # entry point (REQ-2)
+-- prompt.md                 # system prompt, human-authored
+-- descriptor.yaml           # machine-readable declaration
+-- tools/                    # agent-specific L2 tool scripts
|   +-- *.sh | *.py
+-- memory/                   # OPTIONAL (omit for stateless agents)
    +-- hot.md                # latest context, ephemeral
    +-- warm/                 # working files, days-long
    |   +-- *.md
    +-- cold/                 # long-term; MAY delegate to RFC 0011
        +-- *.md | .kb-ref
```

#### 3.5.2 `descriptor.yaml` schema

```yaml
apiVersion: agent-os/v1
kind: Agent
metadata:
  name: researcher
  generation: 7
  archetype: producer        # producer|critic|planner|messenger|scheduler
spec:
  role: "Generate research reports on a topic"
  prompt: ./prompt.md
  model_class: synthesis     # resolved by L1 router (RFC 0002)
  tools: [search, kb-query, kb-add, iterative-search]   # L2 registry
  memory_scopes: [hot, warm]                            # ⊆ {hot,warm,cold}
  invocation: { mode: spawn, timeout_s: 600 }           # spawn|in_process
  concurrency: serial                                   # serial|parallel
  outputs: { next_agent: analyst }
```

The canonical JSON Schema is `config/schemas/agent.schema.json` (RFC
0009), referenced via a `# yaml-language-server: $schema=...` line.

#### 3.5.3 Memory scopes

The three tiers, as seen through the L3 API:

| Scope  | Latency | Durability | Backing (RFC 0011) | Typical use |
|--------|---------|------------|--------------------|-----|
| `hot`  | µs      | ephemeral  | prompt context window | current turn's facts |
| `warm` | ms      | days       | `memory/warm/*.md` + KV | working drafts |
| `cold` | s       | permanent  | OpenKB + vector index  | retrieved knowledge |

The agent API exposes all three uniformly via
`read_state(scope=...)` and `write_state(scope, delta)`. The agent
does **not** know or care which physical store backs a scope; that is a
Memory Service concern. An agent whose descriptor omits a scope MUST
receive `ENOENT` when it tries to read or write that scope.

### 3.6 Error model

An invocation returns exactly one of the following outcomes, encoded in
the emitted event's `outcome` field (§4.1) and mirrored by the process
exit code:

| Outcome         | Exit | Meaning |
|-----------------|------|---------|
| `ok`            | 0    | envelope processed, output written, event emitted |
| `no_input`      | 0    | dropbox was empty; this is not an error |
| `tool_failure`  | 10   | a called tool (L2) returned non-zero or timed out |
| `llm_failure`   | 11   | the Substrate (L1) returned an error or malformed output |
| `timeout`       | 12   | wall-clock exceeded `invocation.timeout_s` |
| `policy_denied` | 13   | tool or model outside allowlist (L2/L1 policy) |
| `internal`      | 1    | bug in `run.sh`; event MUST include stack/log pointer |

Errors flow back to the caller via the RFC 0012 envelope: `run.sh`
writes an envelope whose `status: error` and `error.code` matches the
outcome above. Retry policy is the Conductor's decision (RFC 0005),
not the agent's.

### 3.7 Versioning

An agent is identified by `<name>@<generation>`, where `generation`
is a monotonic integer in `descriptor.yaml`. It **MUST** be bumped
whenever `prompt.md` or `descriptor.yaml` changes in a way that
affects behaviour (tools added/removed, model class swapped, handler
output changed). It **MUST NOT** be bumped for purely cosmetic edits.
A generation bump **MUST** coincide with a commit.

Old generations stay runnable: checking out the commit tagged with a
prior generation and running `run.sh` **MUST** reproduce prior
behaviour modulo Substrate non-determinism. L5 Genome (RFC 0006)
relies on this for `revert`. The default selector `<name>` (no `@`)
means "the latest generation committed on the current branch."

### 3.8 Concurrency and ordering

**Per-instance serialization.** By default at most one invocation of
a given agent runs at a time. `run.sh` **MUST** acquire an advisory
lock on `/tmp/agent-os-agent-<name>.lock` before processing its
dropbox. This prevents interleaved writes to `memory/warm/` and
`hot.md`.

**In-process mode (MAY).** An agent **MAY** declare
`invocation.mode: in_process` when latency matters (e.g., a critic
scoring a stream at a few Hz). The agent **MUST** also expose a
language-specific entry point; the caller imports and calls directly.
The advisory lock still applies. The file-drop pathway **MUST** remain
functional so audit semantics don't degrade.

**Stateless parallel (MAY).** Agents with `memory_scopes: []` and
`concurrency: parallel` **MAY** be invoked concurrently. They **MUST
NOT** touch shared state and **MUST** emit separate events per call.

**Ordering.** Within one agent's dropbox, envelopes are processed in
lexicographic filename order, which matches arrival order when
filenames are ULID-prefixed per RFC 0012. Cross-agent ordering is the
Conductor's responsibility, not the agent's.

### 3.9 Authentication and authorization

Trust model (elaborated in §5):

- **Prompt trusted via git.** `prompt.md` enters the repo through a
  human-authored commit; an agent cannot self-modify its prompt.
- **Tool allowlist enforced at L2** (RFC 0003) - the registry rejects
  calls from an agent whose descriptor does not list the tool.
- **Model class enforced at L1** (RFC 0002) - the router rejects
  requests for classes outside the agent's declared `model_class`.
- **Envelope provenance.** Every outbound message carries `from:
  <name>@<generation>` per RFC 0012.

### 3.10 Archetypes

The five canonical agent archetypes from `ARCHITECTURE-LAYERS.md` §3
are formalized here. Every agent MUST declare its archetype in
`descriptor.metadata.archetype`. The archetype constrains what inputs
the agent expects, what outputs it produces, and what event payload
fields are meaningful.

| # | Archetype | Signature | Typical tools | Typical scope | Reference agent |
|---|-----------|-----------|---------------|---------------|-----------------|
| 1 | Producer | `input -> content` | search, kb-query, iterative-search, synthesize | hot + warm | `agents/researcher/` |
| 2 | Critic / Judge | `content -> score_record` | kb-query (for rubric retrieval) | hot only (stateless) | `agents/analyst/` |
| 3 | Planner / Architect | `state -> proposal` | evaluate, hypothesize, implement, verify | hot + warm + cold | `agents/cortex/` |
| 4 | Messenger / Bridge | `message -> delivery` | post, mirror, webhook | hot only | `agents/herald/` |
| 5 | Scheduler / Dispatcher | `state -> dispatches` | dispatch, lock, list | hot + warm | `agents/orchestrator/` |

Notes on each archetype:

- **Producer** (`input -> content`). Non-deterministic (LLM); evolution
  gates behaviour via Analyst scores rather than bit-matches.
  Event `tags` extensions: `output_tokens`, `retrieved_sources_count`.
- **Critic / Judge** (`content -> score_record`). **SHOULD** be
  stateless (`memory_scopes: []`); enables `concurrency: parallel`
  and simplifies reproducibility. Event extensions: `score`,
  `rubric_version`.
- **Planner / Architect** (`state -> proposal`). Widest tool allowlist
  and memory scope: reasons over the whole system. Output is **never**
  directly executed - it is handed to L5 Genome for apply/verify/
  commit-or-revert. Event extensions: `proposal_kind`, `target_files`,
  `expected_effect`.
- **Messenger / Bridge** (`message -> delivery`). Crosses trust
  boundaries (Discord, Slack, webhooks). **MUST** sanitize outbound
  content and **MUST NOT** rewrite semantics - translates encodings
  and calls out. Preserves the RFC 0012 `provenance` field across the
  boundary. Event extensions: `destination`, `delivery_status`.
- **Scheduler / Dispatcher** (`state -> dispatches`). The only
  archetype that routinely fans out. A scheduler agent *decides*
  dispatches under mission-specific policy; the Conductor (L4, RFC
  0005) *executes* them. Most deployments won't need one. Event
  extensions: `dispatches_count`, `targets`.

## 4. Operational considerations

### 4.1 Observability

Every invocation **MUST** emit exactly one event per RFC 0010:

```json
{
  "ts": "2026-04-24T20:00:00Z", "trace_id": "01HV7...ULID",
  "parent_trace": "01HV7...parent", "layer": "L3", "op": "invoke",
  "actor": "researcher@7", "level": "info", "outcome": "ok",
  "duration_ms": 12400, "provenance": "llm",
  "inputs":  { "input_id":  "01HV7...input" },
  "outputs": { "output_id": "01HV7...output",
               "output_msg_path": "coordination/dropbox/analyst/..." },
  "tags": {
    "agent": "researcher", "generation": 7, "archetype": "producer",
    "tools_used": ["search", "kb-query", "iterative-search"],
    "tokens_in": 2410, "tokens_out": 6180,
    "model": "gemma4:31b", "model_class": "synthesis"
  }
}
```

Required fields: `agent`, `input_id`, `duration_ms`, `tools_used`,
`tokens_in`, `tokens_out`, `outcome`. Archetype-specific fields
extend `tags` per §3.10.

### 4.2 Configuration

Per-agent descriptors live in `agents/<name>/descriptor.yaml` and are
the source of truth for per-agent config. System-wide agent settings
(global timeout default, dropbox root, lock path) live in
`config/layers/L3-agents/defaults.yaml` and are loaded by RFC 0009
(Control Plane). `agentctl` supports `get/set/diff/apply` over these
paths.

### 4.3 Failure modes

| Failure | Detection | Response |
|---------|-----------|----------|
| Substrate down | `llm_failure` outcome | event emitted; input retained in dropbox; Conductor retries per policy |
| Tool missing / unregistered | `policy_denied` at L2 | event; no retry; operator intervention |
| Prompt malformed YAML frontmatter | `internal` on input read | event; input moved to `.quarantine/` |
| Wall-clock exceeded | `timeout` | SIGTERM, then SIGKILL after 5s grace; event; input retained |
| Disk full on output write | `internal` | event; input retained; agent refuses further invocations until resolved |
| Lock held by stale PID | advisory lock check with PID liveness | orphan lock cleared; event logged at `warn` |

### 4.4 Health

`run.sh --health` **MUST** return within 5 seconds and **MUST NOT**
call the LLM. Recommended checks (extensible per archetype):
`descriptor_valid`, `prompt_present`, `dropbox_writable`,
`tools_available`, `model_reachable`. Schema per §3.4 `health`.

## 5. Security considerations

§3.9 lists the trust model; this section tightens the attack surface.

- **Prompt integrity.** `prompt.md` is trusted because it ships via
  git; an agent cannot rewrite its own prompt at runtime. RFC 0006
  (Genome) is the only pathway, and it runs through Verify before
  committing.
- **Tool allowlist enforced at L2.** Declaring a tool in a descriptor
  is necessary but not sufficient; RFC 0003's invoke surface checks
  caller identity on every call.
- **Model class enforced at L1.** Agents cannot reach around L2 to
  ask L1 for a class outside their declaration.
- **Dropbox permissions.** Each dropbox directory **MUST** be writable
  only by the local user and the Conductor. Cross-host file-drop is
  out of scope (see §6.3).
- **Mandatory provenance.** Outbound envelopes **MUST** carry `from:
  <agent>@<generation>` and `trace_id` per RFC 0012; downstream
  consumers **MUST** reject envelopes missing these fields.
- **Input validation.** YAML frontmatter **MUST** be parsed with
  safe-load. Markdown body is passed to the LLM as text - no code
  execution, no template expansion, no file inclusion.
- **Memory isolation.** Agents **MUST NOT** read another agent's
  `memory/warm/` or `memory/cold/` directly; cross-agent memory access
  goes through RFC 0011's service, which enforces scoping.

## 6. Alternatives considered

### 6.1 Single long-running Python process per agent

**Rejected.** An always-on daemon per agent saves ~200 ms of spawn
cost but sacrifices the restart-safety file-drop gives us for free:
on reboot, pending work is still in the dropbox and the agent picks
up where it left off. A daemon would need its own crash-recovery
protocol (restart, rehydrate in-flight work, resume), reinventing
what the filesystem already provides. The spawn cost is amortised
across 10-30 seconds of LLM time. The mode remains available as a
MAY per §3.8 for agents that genuinely need it.

### 6.2 HTTP / REST endpoint per agent

**Rejected.** Overkill for one box: requires a process manager, port
assignment, port-based health probes, TLS for any cross-host variant,
and a discovery mechanism - all in exchange for a conversational
model the filesystem already provides with zero daemons. RFC 0001
§2 ("Local-first, network-optional") and §8 (file-drop is the L3
default) apply directly. Cross-org hops (RFC 0008) already use HTTP;
we don't need it for intra-box hops.

### 6.3 Agents as classes in one monolithic Python process

**Rejected.** Binds every agent to Python. Today Cortex is bash;
tomorrow a Producer might be Rust, a Messenger Go. The L3 contract
**must** be language-neutral; "spawn a process + read a file" is the
lingua franca. A monolithic host also defeats per-agent lock
semantics - memory isolation becomes a Python convention rather than
a filesystem property. §3.8's in-process MAY-option gives the
speed *for same-language callers* without forcing it on the corpus.

### 6.4 gRPC with Protobuf-defined agent interface

**Rejected** per RFC 0001 §13.1. Strict contracts and codegen repay
their cost on multi-language hot paths under load; L3 invocations
are low-rate and LLM-bound. Reserved as an override if a future
high-frequency planner-critic loop shows a real throughput problem.

### 6.5 Message broker (NATS / Redis streams) instead of file-drop

**Rejected** per RFC 0001 §4 anti-patterns. Brokers add a daemon and
a failure domain. The filesystem gives us append-only semantics,
atomic rename, `ls` introspection, and restart-survival for free.
Brokers become relevant only past single-box deployment - that is a
future RFC 0005 concern, not L3's.

## 7. Mapping to reference implementations

`ARCHITECTURE-LAYERS.md` §3 describes five agents -
`agents/{researcher, analyst, cortex, herald, orchestrator}/`, each
with `run.sh`, `prompt.md`, `tools/`, `memory/`. That is the *target*
this RFC formalizes. Today's repo is closer to:

| Agent | On disk today | Archetype | Gap |
|-------|---------------|-----------|-----|
| researcher   | `agents/researcher/tools/{search,kb-query,kb-add,iterative-search,iterative-search-v2}.sh` | Producer  | no `run.sh`, `prompt.md`, `descriptor.yaml`, `memory/` |
| analyst      | not scaffolded                       | Critic    | full directory + descriptor needed |
| cortex       | not scaffolded (tools in `ARCHITECTURE-LAYERS.md` §5) | Planner   | full directory + descriptor needed |
| herald       | not scaffolded                       | Messenger | full directory + descriptor needed |
| orchestrator | not scaffolded                       | Scheduler | full directory + descriptor needed |

**Consistent today:** the `agents/<name>/` layout expectation is
documented in `ARCHITECTURE-LAYERS.md`; the `coordination/dropbox/
<agent>/` file-drop pattern is referenced throughout; tool scripts
already emit structured output (JSON from `iterative-search.sh`,
Markdown from `iterative-search-v2.sh`).

**Missing relative to this RFC:** no `descriptor.yaml` (no
machine-readable role/tools/model declaration); no standardized
`run.sh` entry point; no uniform event emission per invocation
(telemetry scattered across `/tmp/*.log` and `data/scores.db`); no
`<name>@<gen>` identifier for reproducible audit.

**Migration path** (normative timing is RFC 0005's business):

1. Author `descriptor.yaml` for researcher; validate against the
   schema (RFC 0009).
2. Add `run.sh` that reads the dropbox, dispatches to the existing
   tool scripts, emits the RFC 0010 event.
3. Scaffold analyst and cortex next - they unblock L5 Genome.
4. Herald third - unblocks L7 Discord mirroring (RFC 0008).
5. Orchestrator last - only needed when missions require ordering
   beyond `cron + fan-out`.

## 8. Reference implementation

None yet. Appendix A sketches an illustrative `run.sh` for the
Researcher. The first conforming implementation should live at
`agents/researcher/run.sh` + `descriptor.yaml` with the schema at
`config/schemas/agent.schema.json`. When both exist and emit RFC
0010 events, this RFC's status may move Draft -> Implemented.

## 9. Open questions

1. **Routing declaration.** Should `outputs.next_agent` live in the
   descriptor (static graph) or in the Conductor (dynamic table)?
   This RFC puts it in the descriptor; RFC 0005 may override.
2. **Per-scope write caps.** Should descriptors declare a byte/day
   ceiling on `warm/` and `cold/`? Lean toward RFC 0011 (memory).
3. **Generation rollback granularity.** Can an agent be pinned to an
   older generation per campaign, or only repo-wide? Interacts with
   RFC 0006 and RFC 0007.
4. **Prompt hash in events.** Should `prompt_sha256` be a required
   event field rather than an optional `tag`? Cheap, high audit
   value - may become required.
5. **In-process language matrix.** Which languages get an in-process
   wrapper? Python is obvious; shell is already in-process. Rust/Go
   TBD on demand.
6. **Dropbox retention.** How long do `.done/` envelopes linger
   before GC? Belongs in RFC 0005 but affects audit assumptions here.
7. **Cross-agent memory views.** Should RFC 0011 expose read-only
   views of another agent's `warm/` to a Planner? Direct filesystem
   access is forbidden; an API route would need policy review.

## 10. References

- RFC 0000 - RFC Process and Template.
- RFC 0001 - Interface Design Principles (§2, §8 row 0004).
- RFC 0002 - Substrate Inference API (model-class enforcement).
- RFC 0003 - Capability Registry & Invoke (tool allowlist).
- RFC 0005 - Conductor Orchestration Primitives.
- RFC 0006 - Genome Self-Evolution Protocol (generation, revert).
- RFC 0010 - Observability Event Envelope.
- RFC 0011 - Memory Service API (backs the three scopes).
- RFC 0012 - Message Envelope & Provenance.
- `docs/ARCHITECTURE-LAYERS.md` §3 (L3), §4.3 (Memory).
- [ULID](https://github.com/ulid/spec) - sortable timestamped IDs.

## Appendix A - Worked example: Researcher invocation end-to-end

This appendix walks through a single Researcher invocation, from the
Conductor dropping an envelope into the dropbox to an event appearing
in `events.jsonl`. It exercises every operation in §3.4.

### A.1 Preconditions

- `agents/researcher/descriptor.yaml` (see §A.2) is committed at
  generation 7.
- `agents/researcher/prompt.md` has sha256
  `b91c…f20` (truncated).
- `coordination/dropbox/researcher/` exists and is empty.
- Substrate (L1, Ollama) is up with `gemma4:31b` loaded.

### A.2 Descriptor

```yaml
# agents/researcher/descriptor.yaml
apiVersion: agent-os/v1
kind: Agent
metadata:
  name: researcher
  generation: 7
  archetype: producer
spec:
  role: "Generate research reports on a topic using web search and KB"
  prompt: ./prompt.md
  model_class: synthesis
  tools:
    - search
    - kb-query
    - kb-add
    - iterative-search
  memory_scopes:
    - hot
    - warm
  invocation:
    mode: spawn
    timeout_s: 900
  concurrency: serial
  outputs:
    next_agent: analyst
```

### A.3 Input envelope (dropped by Conductor)

File: `coordination/dropbox/researcher/01HV7PN8X2-task-daily-briefing.md`

```markdown
---
apiVersion: agent-os/v1
kind: AgentMessage
envelope:
  id:        01HV7PN8X2ZQF5C3R5J4WE9BKA
  from:      orchestrator@3
  to:        researcher@7
  ts:        2026-04-24T19:59:00Z
  trace_id:  01HV7PN8X2ZQF5C3R5J4WE9BKA
  provenance: cron
  reply_to:  coordination/dropbox/analyst/
spec:
  campaign: daily-briefing
  input_kind: research_task
  payload:
    topic: "Recent advances in mixture-of-experts inference efficiency"
    depth: 2
    inbox_refs: []
---

# Task

Produce a ~800-word research note on the topic above. Cite primary
sources. Prefer arXiv and official blog posts. Save durable findings
to the KB via `kb-add`.
```

### A.4 `run.sh` execution (illustrative skeleton)

```bash
#!/usr/bin/env bash
# agents/researcher/run.sh
set -euo pipefail
AGENT_NAME="researcher"; AGENT_GEN=7
ROOT="$(git rev-parse --show-toplevel)"
DROPBOX="$ROOT/coordination/dropbox/$AGENT_NAME"
LOCK="/tmp/agent-os-agent-$AGENT_NAME.lock"

[[ "${1:-}" == "--health" ]] && exec "$ROOT/infrastructure/agent-health.sh" "$AGENT_NAME"

mkdir -p "$DROPBOX/.done"
exec 9>"$LOCK"; flock -n 9 || { echo locked; exit 0; }

shopt -s nullglob
for env in "$DROPBOX"/*.md; do
    start_ns=$(date +%s%N)
    trace_id=$(awk '/trace_id:/{print $2; exit}' "$env")
    # parse frontmatter -> $topic, call tools, synthesize with L1:
    bash "$ROOT/agents/researcher/tools/iterative-search.sh" "$topic" 2
    bash "$ROOT/agents/researcher/tools/kb-query.sh" "$topic"
    # write atomically to downstream dropbox:
    out="$ROOT/coordination/dropbox/analyst/$(ulid)-from-researcher.md"
    write_output_envelope > "$out.tmp" && mv "$out.tmp" "$out"
    # emit RFC 0010 event (fields per §4.1):
    dur_ms=$(( ($(date +%s%N) - start_ns) / 1000000 ))
    "$ROOT/infrastructure/event-emit.sh" --layer L3 --op invoke \
        --actor "$AGENT_NAME@$AGENT_GEN" --trace "$trace_id" \
        --outcome ok --duration-ms "$dur_ms" \
        --tag archetype=producer \
        --tag tools_used="search,kb-query,iterative-search" \
        --tag tokens_in=2410 --tag tokens_out=6180
    mv "$env" "$DROPBOX/.done/"
done
```

### A.5 Output envelope (dropped into analyst's dropbox)

File: `coordination/dropbox/analyst/01HV7PN9M1-from-researcher.md`

```markdown
---
apiVersion: agent-os/v1
kind: AgentMessage
envelope:
  id: 01HV7PN9M1TQF5C3R5J4WE9BKA
  from: researcher@7
  to: analyst@4
  ts: 2026-04-24T20:00:12Z
  trace_id: 01HV7PN8X2ZQF5C3R5J4WE9BKA
  parent: 01HV7PN8X2ZQF5C3R5J4WE9BKA
  provenance: llm
spec:
  campaign: daily-briefing
  input_kind: research_report
  payload:
    topic: "Recent advances in mixture-of-experts inference efficiency"
    sources: [{ title: "...", url: "..." }, ...]
    tokens_out: 6180
    model: gemma4:31b
    prompt_sha256: b91c…f20
---

# Recent advances in mixture-of-experts inference efficiency

…800-word research note with citations…
```

### A.6 Emitted event (appended to `events.jsonl`)

```json
{"ts":"2026-04-24T20:00:12Z","trace_id":"01HV7PN8X2ZQF5C3R5J4WE9BKA","parent_trace":null,"layer":"L3","op":"invoke","actor":"researcher@7","level":"info","outcome":"ok","duration_ms":72018,"provenance":"llm","inputs":{"input_id":"01HV7PN8X2-task-daily-briefing"},"outputs":{"output_id":"01HV7PN9M1-from-researcher","output_msg_path":"coordination/dropbox/analyst/01HV7PN9M1-from-researcher.md"},"tags":{"agent":"researcher","generation":7,"archetype":"producer","tools_used":["search","kb-query","iterative-search"],"tokens_in":2410,"tokens_out":6180,"model":"gemma4:31b","model_class":"synthesis","prompt_sha256":"b91c...f20"}}
```

### A.7 Post-conditions

- Input envelope moved to `.../.done/01HV7PN8X2-task-daily-briefing.md`.
- Output envelope visible in analyst's dropbox.
- Event visible in `events.jsonl` with the causal `trace_id`.
- `health()` still returns `ready`.
- `describe(researcher)` returns the descriptor from §A.2 with
  derived fields `prompt_sha256` and `last_modified` populated.

## Appendix B - Glossary

See §1.4 of this RFC, plus RFC 0000 Appendix B and RFC 0001 Appendix B.

## Appendix C - Changelog

| Date       | Change                                                 |
|------------|--------------------------------------------------------|
| 2026-04-24 | Initial draft. §3.10 formalizes the five archetypes.   |
