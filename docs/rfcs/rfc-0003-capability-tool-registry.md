# RFC 0003 - Capability (Tool) Registry and Invocation

| Field         | Value                                       |
|---------------|---------------------------------------------|
| Number        | 0003                                        |
| Title         | Capability (Tool) Registry and Invocation   |
| Status        | Draft                                       |
| Type          | Standards Track                             |
| Layer / Plane | L2 - Capability                             |
| Author        | Agent-OS maintainers                        |
| Created       | 2026-04-24                                  |
| Updated       | 2026-04-24                                  |
| Supersedes    | -                                           |
| Superseded-by | -                                           |
| Requires      | RFC 0000, RFC 0001                          |
| Companion     | `../ARCHITECTURE-LAYERS.md` §3 L2; RFC 0010 (events); RFC 0011 (memory); RFC 0012 (envelope); RFC 0013 (policy, informative) |

## Abstract

This RFC defines the **L2 Capability API** - a tool registry and invocation
protocol for Agent-OS. Tools are small, focused, stateless-where-possible
callable units; agents (L3) invoke them through a single contract to perform
external effects such as web retrieval, file I/O, communication, code
execution, and memory access. The RFC specifies five core operations
(`invoke`, `register`, `list_tools`, `describe`, `health`), a machine-readable
tool descriptor, a STDIO + JSON-lines wire protocol inspired by the Model
Context Protocol (MCP), an in-process fast path for trusted same-language
tools, a typed error envelope, semver versioning, and declarative resource-
budget fields whose enforcement is delegated to RFC 0013. The goal is "POSIX
for AI": tools that are individually small, collectively introspectable, and
interoperable across every agent and conductor in the system.

## Status of this memo

This is a **Standards Track** RFC in the `Draft` state. No review has yet
occurred. The interface is new to Agent-OS but consolidates prior art - MCP,
UNIX process semantics, and the shell scripts already shipping in
reference stack. It is intentionally small so existing tools become
conforming through per-tool descriptor files alone, without rewriting
handlers. It inherits the defaults assigned to L2 by RFC 0001 §8 row 0003
(STDIO + JSON lines).

## 1. Introduction

### 1.1 Motivation

A typical reference stack today ships a dozen+ tools - `iterative-search.sh`,
`kb-query.sh`, `kb-add.sh`, `tick.sh`, `chat-monitor.sh`,
`respond-to-chat.sh`, and others. Each is individually correct; the
surface collectively is **unintrospectable**. There is no machine-readable
schema for any tool's args or outputs; a planner agent cannot ask "what
does `kb-query.sh` take?" without a human reading the header comment.
Output contracts are ad-hoc - some tools print JSON, some prose, some
interleave progress on `stderr` and results on `stdout`. Failure is a
non-zero exit code and freeform text. There is no place for a policy layer
(RFC 0013) to say "agent X may call tool Y but not tool Z" because "tool"
is not a first-class named thing, and no way for the observability plane
(RFC 0010) to emit a uniform "tool invoked" event.

This RFC fixes all five in one move: **every tool becomes a declared
`ToolDescriptor` with a machine-readable schema, and every invocation flows
through one entry point that owns the envelope, the error model, the event
emission, and the policy check.**

### 1.2 Scope

This RFC specifies (1) the five L2 operations; (2) the `ToolDescriptor`
schema and required fields; (3) the default wire protocol (STDIO + JSON
lines) and the in-process fast path for same-language tools; (4) the tool
taxonomy (`retrieval`, `io`, `communication`, `code`, `memory`); (5) the
typed error envelope and its required error classes; (6) the declarative
resource-budget fields (timeout, CPU, wallclock, memory, network egress);
(7) the observability-event shape; (8) the versioning rule (semver + pin);
(9) security requirements at the tool boundary; (10) the migration path
from today's shell scripts.

### 1.3 Non-goals

- **Tool implementation language.** Handlers **MAY** be shell, Python, Go,
  or WebAssembly. The registry is polyglot by construction.
- **Policy enforcement mechanics.** This RFC defines *which* fields the
  policy engine consumes; *how* cgroups or seccomp profiles are applied is
  RFC 0013.
- **Networked multi-host registries.** Default deployment is single-host;
  a cross-host registry is a future RFC.
- **LLM-facing tool description formats** (OpenAI function-calling,
  Anthropic tool-use). Translation from `ToolDescriptor` to any such
  format is an L3 presentation concern.
- **Orchestration across tools** (pipelines, fan-out/fan-in). Those are
  L4 Conductor concerns (RFC 0005).

### 1.4 Terminology

RFC 2119 keywords (**MUST**, **SHOULD**, **MAY**, etc.) per RFC 0000 §1.3
appear in bold uppercase only when normative. Additionally:

- **Tool** - named, versioned, schema-declared callable unit performing
  one external effect; stateless across invocations unless marked.
- **Handler** - the concrete executable or function backing a tool.
- **Tool descriptor** - the machine-readable record describing a tool.
- **Registry** - the component owning descriptors and dispatching
  `invoke` calls.
- **Invocation** - one `invoke(tool, args, context) -> Result` call.
- **Provenance** - origin tag of a value (`llm`, `tool`, `human`,
  `cron`); carried in every emitted event per RFC 0012.

## 2. Requirements

- **REQ-1 (MUST):** A conforming registry **MUST** expose the five
  operations in §3.4: `invoke`, `register`, `list_tools`, `describe`,
  `health`.
- **REQ-2 (MUST):** Every registered tool **MUST** have a `ToolDescriptor`
  conforming to §3.5.
- **REQ-3 (MUST):** The default wire protocol for subprocess-backed tools
  **MUST** be STDIO + JSON lines per §3.1 and §3.3.
- **REQ-4 (MUST):** A conforming handler **MUST** return one terminal
  response line with `"ok": true` carrying a `result` conforming to
  `output_schema`, OR `"ok": false` carrying an `error` conforming to
  §3.6.
- **REQ-5 (MUST):** On every completed `invoke` (success, error, timeout,
  denied), the registry **MUST** emit exactly one observability event per
  RFC 0010 with the fields in §4.1.
- **REQ-6 (MUST):** `args` **MUST** be validated against `input_schema`
  before the handler runs. Invalid args return `invalid_args` without
  executing the handler.
- **REQ-7 (SHOULD):** A descriptor's `idempotent: true` flag promises the
  conductor (RFC 0005) that identical args within a window yield the same
  result; conductors **MAY** retry transient failures on such tools.
  Non-idempotent tools **MUST NOT** be retried automatically.
- **REQ-8 (SHOULD):** Handlers **SHOULD** respect their declared
  `timeout_s`; the registry **MUST** kill handlers exceeding it plus a
  grace period (default 2 s) and return `timeout`.
- **REQ-9 (MUST):** Descriptors **MUST** declare a `version` in semantic-
  versioning form. Breaking changes to either schema **MUST** bump
  `MAJOR`.
- **REQ-10 (MAY):** The registry **MAY** host multiple versions of the
  same tool simultaneously. Agents pin via `invoke(tool="web_search@1",
  …)` (§3.7).
- **REQ-11 (SHOULD):** Every tool **SHOULD** implement a `health` probe
  (§3.4.5) the registry aggregates.
- **REQ-12 (MUST):** Input validation at the tool boundary is a
  **REQUIRED** security control (§5).
- **REQ-13 (MAY):** A tool **MAY** declare `in_process: true`; the
  registry **MAY** then load it as a same-language library rather than
  spawn a subprocess (§3.1.1).

## 3. Design

### 3.1 Transport

Default: **STDIO + JSON lines** per RFC 0001 §8 row 0003.

- The registry **MUST** spawn the handler as a subprocess.
- `stdin` receives exactly one UTF-8 JSON object per line (the request);
  handlers **MUST** accept `\n`-terminated line framing.
- `stdout` **MUST** be reserved for protocol frames.
- `stderr` is free-form and captured by the registry for log emission
  only; handlers **MAY** emit progress/debug there. The registry
  **MUST NOT** parse `stderr` as protocol.
- The exit code is informational; the authoritative success signal is the
  `"ok"` field. A non-zero exit with no response line is treated as
  `upstream_error`.

#### 3.1.1 In-process fast path

A descriptor **MAY** declare `in_process: true` with a same-language entry
point (e.g., `handler: "python:tools.web_search:run"`). The registry
**MAY** import and call it directly, bypassing subprocess spawn. Wire
semantics (request object -> response object) are identical; only the
transport is short-circuited. This exists for hot tools where spawn
cost (~10 ms on Linux) dominates the useful work. Non-trust-safe tools
(§5) **MUST NOT** declare `in_process: true`; the registry **MAY**
refuse the flag if RFC 0013 policy disallows it.

### 3.2 Encoding

- Wire format: **JSON** (RFC 8259), one object per newline-terminated line
  (JSONL / NDJSON).
- Descriptors on disk: **JSON** (machine-authored) or **YAML** (human-
  authored) - convertible into the same internal record.
- Schemas: **JSON Schema** (draft 2020-12) for `input_schema` and
  `output_schema`.

Rationale: matches RFC 0001 §6 for same-host machine traffic, matches MCP,
and is inspectable with `jq` / `cat` / a text editor - satisfying RFC 0001
principle 2 (debuggability).

### 3.3 RPC shape

#### 3.3.1 Unary request/response

```
registry -> handler (stdin):   {"id": "req-01HW…", "args": {...}, "context": {...}}
handler  -> registry (stdout): {"id": "req-01HW…", "ok": true,  "result": {...}}
                         or:  {"id": "req-01HW…", "ok": false, "error":  {...}}
handler exits.
```

- `id` **MUST** be echoed in the response.
- A conforming handler **MUST** emit exactly one terminal response line
  per request. Extra terminal lines are protocol violations; the registry
  **MUST** log and ignore them.

#### 3.3.2 Streaming response

A descriptor declaring `streaming: true` **MAY** emit zero or more
**partial** frames before one **final** frame:

```
handler -> registry: {"id":"req-01HW…","partial":{"chunk":"..."}}
handler -> registry: {"id":"req-01HW…","partial":{"chunk":"..."}}
handler -> registry: {"id":"req-01HW…","final":true,"ok":true,"result":{...}}
```

Partials carry the same `id` and free-form payload; they are **NOT**
validated against `output_schema`. Only the `final` frame's `result` is
validated. Absence of `final: true` before handler exit terminates the
stream with `upstream_error`. Non-streaming callers **MAY** coalesce
partials and receive only the final result.

### 3.4 Operations

All five are normative in semantics, not binding. Conforming
implementations in other languages **MUST** preserve behavior.

#### 3.4.1 `invoke(tool, args, context) -> Result`

- `tool` (string): name, optionally `@MAJOR` pinned (§3.7).
- `args` (object): validated against the tool's `input_schema`.
- `context` (object): carries RFC 0012 envelope fields (`trace_id`,
  `actor`, `provenance`, `ts`) plus invocation-scope data the handler
  needs (`cwd`, campaign id, agent id). Handlers **MUST** treat unknown
  context fields as informational.
- `Result` (object): `{ok: true, result: …}` or `{ok: false, error: …}`.

Registry pipeline: (1) look up descriptor; not found -> `unknown_tool`.
(2) Validate args -> `invalid_args` on failure. (3) `policy.check`
(RFC 0013) -> `unauthorized` on deny. (4) Spawn handler (or in-process
call). (5) Apply `timeout_s` and budgets. (6) Validate result against
`output_schema`. (7) Emit one event (§4.1). (8) Return `Result`.

#### 3.4.2 `register(tool_name, schema_file, handler_path) -> ToolDescriptor`

Installs a tool (or new version). Typical implementation: read the
descriptor, validate it, add it to the index. Registration **MAY** be
static (scan a directory at startup) or dynamic (runtime API); static
is default. Collisions on `(name, major_version)` **MUST** be rejected.
Returns the parsed descriptor or an error.

#### 3.4.3 `list_tools(filter?) -> [ToolDescriptor]`

Returns all registered tools, optionally filtered. Supported fields:
`category`, `provenance`, and `agent_allowlist` (returns only tools this
agent is authorized to invoke, computed against RFC 0013). The filter is
intentionally small; complex queries belong to a dashboard projection.

#### 3.4.4 `describe(tool_name) -> ToolSchema`

Returns the descriptor (or its public subset: `name`, `version`,
`description`, `input_schema`, `output_schema`, `categories`,
`idempotent`, `streaming`, `timeout_s`). This is what a planner agent
uses to decide *whether and how* to invoke.

#### 3.4.5 `health(tool_name) -> HealthStatus`

Returns the layered shape from `ARCHITECTURE-LAYERS.md` §3a.2:
`{status: "ready" | "degraded" | "failing" | "paused", message, checks: [{name, ok, detail}, …], last_ok, last_fail}`. Implementations **MAY**
delegate to the handler via a reserved `{"health": true}` request;
handlers that support this **MUST** return the same shape. Handlers
without explicit health probes default to `ready` based on
file-existence-and-executable-bit checks.

### 3.5 Data model

#### 3.5.1 `ToolDescriptor`

One descriptor file per tool, named `<tool_name>.tool.json` (or `.yaml`),
located next to the handler or in a central `tools/` directory:

```json
{
  "name": "web_search", "version": "1.0.0",
  "description": "DuckDuckGo HTML search; returns ranked results.",
  "input_schema":  { /* JSON Schema 2020-12 */ },
  "output_schema": { /* JSON Schema 2020-12 */ },
  "handler": "agents/researcher/tools/search.sh",
  "in_process": false, "streaming": false,
  "timeout_s": 30, "idempotent": true,
  "categories": ["retrieval"], "provenance": "tool",
  "resources": {"cpu_seconds": 10, "memory_mb": 256,
                "network_egress": ["duckduckgo.com", "*.duckduckgo.com"]}
}
```

Required: `name`, `version`, `description`, `input_schema`,
`output_schema`, `handler`, `categories`, `provenance`. Optional (with
defaults): `in_process` (false), `streaming` (false), `timeout_s` (30),
`idempotent` (false), `resources` (unlimited except as policy imposes).

#### 3.5.2 Tool taxonomy

Every descriptor **MUST** declare at least one category from the closed
set, mirroring `ARCHITECTURE-LAYERS.md` §3 L2:

| Category        | Examples                                         |
|-----------------|--------------------------------------------------|
| `retrieval`     | web search, KB query, vector search, HTTP fetch  |
| `io`            | file read/write, http_get, http_post             |
| `communication` | Discord post, email, webhook fire                |
| `code`          | shell exec, git ops, sandbox run, patch apply    |
| `memory`        | kv_read, kv_write, vector_upsert (via RFC 0011)  |

Multi-category tools **MAY** declare multiple categories. The taxonomy
is closed today to keep policy allowlists finite; new categories require
an RFC amendment.

#### 3.5.3 Request / response frames

Request (one JSON object per line): `{"id":"…","args":{/*-> input_schema*/},"context":{"trace_id":"…","actor":"…","provenance":"llm","ts":"…","cwd":"…"}}`.
Success: `{"id":"…","ok":true,"result":{/*-> output_schema*/}}`.
Failure: `{"id":"…","ok":false,"error":{"type":"upstream_error","message":"…","retryable":true,"detail":{…}}}`.
Streaming partial/final: §3.3.2. Full end-to-end example in Appendix A.

### 3.6 Error model

Errors are **typed**. `error.type` **MUST** come from the closed set
below; extensions require an RFC amendment.

| `type`                 | Meaning                                                | Retryable?          |
|------------------------|--------------------------------------------------------|---------------------|
| `invalid_args`         | Request failed input-schema validation.                | No                  |
| `unknown_tool`         | No descriptor for `(name[, version])` exists.          | No                  |
| `unauthorized`         | Caller denied by policy (RFC 0013).                    | No                  |
| `timeout`              | Handler exceeded `timeout_s` + grace.                  | Yes (if idempotent) |
| `resource_exhausted`   | Handler killed for cpu/memory/egress breach.           | Conditional         |
| `upstream_error`       | External dependency failed (HTTP 5xx, DNS, etc.).      | Usually             |
| `invalid_output`       | Handler's result failed `output_schema` validation.    | No                  |
| `idempotency_violation`| Same `id` replayed with differing args in window.      | No                  |
| `internal_error`       | Bug in handler or registry; last resort.               | No                  |

Every error **MUST** carry `message` (one line, human-readable) and
**MAY** carry `detail` (object). `retryable` is advisory; the conductor
(RFC 0005) makes the actual retry decision.

### 3.7 Versioning

Tools use **Semantic Versioning 2.0.0**. **MAJOR** bumps on any breaking
schema change or semantic change that could alter a caller's
correctness; **MINOR** adds optional input fields, adds output fields,
or relaxes constraints; **PATCH** is behavior-equivalent (bug fix,
performance).

The registry **MAY** host multiple majors concurrently. Agents pin with
`invoke(tool="web_search@1", …)`; the `@N` suffix resolves to the
highest `N.M.K` available. `invoke(tool="web_search")` without a pin
resolves to the highest registered major - convenient for development;
production agents **SHOULD** pin. `list_tools()` returns one entry per
`(name, major)` pair (highest minor/patch within each major).

Deprecation: a descriptor **MAY** include `"deprecated": true` and a
`"deprecation_notice"`. `list_tools()` **MUST** still return deprecated
tools (planners need to see them); `invoke()` **SHOULD** log a warning
event.

### 3.8 Concurrency, idempotency, retries

Invocations are independent by default; the registry **MAY** run them
in parallel subject to RFC 0013 limits. **Idempotency window:** a tool
with `idempotent: true` promises that calls with the same canonicalized
`args` within an implementation-defined window (default 60 s) produce
the same result; the registry **MAY** dedupe by `args_hash`. **Retries:**
only the conductor (RFC 0005) may retry, and **MAY** do so only on
`retryable: true` errors for `idempotent: true` tools, within its budget;
handlers **MUST NOT** retry internally past `timeout_s`. **Ordering:**
no cross-invocation ordering guarantees; sequencing is the caller's
responsibility, typically through an L4 pipe.

### 3.9 Authentication & authorization

At L2, identity is carried by the `context` envelope (RFC 0012). The
registry does not authenticate; it **trusts** the `actor` field. Trust
is established one layer down (process boundary: who spawned the
registry) or by the control plane that configured the allowlist.

Tool allowlists (RFC 0013) are consulted as:

```
policy.check(op="invoke", actor=context.actor, target=descriptor.name)
  -> {allow: bool, reason: str}
```

A `deny` **MUST** yield `unauthorized` and emit an event with `outcome:
denied`. The check **MUST** run *before* args validation and handler
spawn, so a denied tool leaks nothing about its schema or behavior. The
exact policy language (YAML allowlists, Rego, …) is RFC 0013's concern;
from L2's perspective `policy.check` is an opaque boolean.

## 4. Operational considerations

### 4.1 Observability

Every invocation emits exactly one event to the Observability Plane per
RFC 0010, using the canonical envelope (`ts`, `trace_id`, `parent_trace`,
`layer`, `op`, `actor`, `level`, `outcome`, `duration_ms`, `provenance`,
`inputs`, `outputs`, `tags`). L2-specific fields:

| Field               | Location  | Example                                |
|---------------------|-----------|----------------------------------------|
| `tool`              | `tags`    | `"web_search"`                         |
| `tool_version`      | `tags`    | `"1.0.0"`                              |
| `categories`        | `tags`    | `["retrieval"]`                        |
| `args_hash`         | `inputs`  | `"sha256:4e4f…"` (content-addressed)   |
| `args_size_bytes`   | `inputs`  | `412`                                  |
| `result_size_bytes` | `outputs` | `8192`                                 |
| `error_type`        | `outputs` | `"upstream_error"` (when not success)  |
| `duration_ms`       | top-level | `740`                                  |
| `outcome`           | top-level | `"success" \| "error" \| "timeout" \| "denied"` |

Raw `args` / `result` are **NOT** emitted by default; they **MAY** be
emitted at `level: debug` when an operator opts in through the control
plane (`agentctl tap --tool=web_search`), respecting RFC 0012
provenance/redaction rules. This is deliberate: events are high-volume,
and storing full payloads makes the bus a data lake and leaks PII.

Streaming invocations emit **one** terminal event; partials are
observability-silent to avoid cardinality amplification.

### 4.2 Configuration

Tool configuration lives in `config/layers/L2-capability.yaml`
(`ARCHITECTURE-LAYERS.md` §3a.1):

```yaml
apiVersion: agent-os/v1
kind: Capability
metadata: {layer: L2}
spec:
  descriptor_dirs: [agents/researcher/tools/, infrastructure/scripts/, tools/]
  defaults: {timeout_s: 30, grace_s: 2, in_process: false}
  limits:   {max_concurrent_invocations: 16, max_result_size_bytes: 4194304}
  allowlists:                      # consumed by RFC 0013 policy layer
    researcher: [web_search@1, kb_query@1, kb_add@1, iterative_search@1]
    herald:     [discord_post@1, webhook_fire@1]
```

Descriptors are schemas-on-disk; they are hot-reloadable by the
control-plane watcher. A hot reload **MUST NOT** interrupt in-flight
invocations; changes take effect for the next invocation.

### 4.3 Failure modes

| Failure                                    | Observable outcome                              |
|--------------------------------------------|-------------------------------------------------|
| Handler binary missing / non-executable    | `health: failing`; `invoke` -> `internal_error`  |
| Handler exits 0 with no response line      | `upstream_error`; `stderr` captured in event    |
| Handler writes to `stdout` but not JSON    | `invalid_output`; the bad line is logged        |
| Handler exceeds `timeout_s`                | SIGTERM -> SIGKILL after grace; `timeout`        |
| Handler exceeds memory/cpu budget          | `resource_exhausted` (enforced by RFC 0013)     |
| Handler attempts egress off-allowlist      | `resource_exhausted` with `detail.reason="egress"` |
| Control plane removes descriptor           | New invocations -> `unknown_tool`; in-flight continue |
| Two handlers register same `name@MAJOR`    | Second `register` errors                        |

The registry is state-light and restartable. After a crash, new
invocations resume as soon as descriptors reload; in-flight handler
processes are orphaned (the OS reaps them); callers see `timeout` or
`upstream_error`.

## 5. Security considerations

Tools are the primary abuse surface of any agentic system - exactly
where an LLM's output becomes real-world effect. This RFC mandates the
following and delegates most enforcement to RFC 0013:

1. **Input validation at the boundary.** `args` **MUST** be validated
   against `input_schema` before the handler runs. `pattern` / `format`
   constraints on path-like arguments are the first line of defense
   against path traversal.
2. **Path containment for file-category tools.** Any tool in `io` or
   `code` taking a path **MUST** either (a) resolve the path and reject
   anything outside a declared root, or (b) delegate resolution to a
   sandbox (RFC 0013). Handlers **MUST NOT** trust pre-sanitization.
3. **Network egress allowlisting.** Descriptors **MUST** declare
   `resources.network_egress` (hostname globs) for any tool making
   outbound connections. Empty list = "no egress"; absence = "unspecified"
   and the policy layer **SHOULD** treat absence as deny-all.
4. **Output size caps.** `result_size_bytes` is clamped by
   `spec.limits.max_result_size_bytes` (§4.2); oversized results become
   `resource_exhausted`.
5. **Secrets.** Handlers **MUST NOT** read credentials from `args` or
   `context`; credentials come from the handler's own environment
   (`infrastructure/config.env` today, a secrets backend later). This
   keeps the event bus credential-free.
6. **In-process trust.** `in_process: true` bypasses process isolation
   and **MUST** only be enabled for audited, same-repository code.
   LLM-generated handlers **MUST NOT** be marked in-process until a
   review process signs them off.
7. **Provenance propagation.** `context.provenance` **MUST** pass into
   the emitted event unchanged, so downstream consumers can audit
   "what did the model make happen?"
8. **YAML safe-load.** Any handler parsing YAML input **MUST** use
   safe-load (RFC 0001 §12).

## 6. Alternatives considered

### 6.1 HTTP/JSON REST per tool

**Rejected** as default. Every tool would become a service with a port,
a server loop, and a daemon lifecycle - enormous overhead for tools that
today are 40-line shell scripts. Also loses the free audit trail of
"one process, one request, one response, exits." An individual tool
**MAY** still be an HTTP service internally (e.g., wrapping a search
daemon), but the L2 contract it presents is STDIO+JSON.

### 6.2 GraphQL

**Rejected.** GraphQL is a read-abstraction for interfaces with many
optional fields consumed by humans choosing what they want. Tool
surfaces are small, write-heavy, machine-consumed. Selection sets would
be dead weight, and resolvers would fight JSON Schema for "what does
this tool accept?" authority. RFC 0001 §4 lists GraphQL as an anti-
pattern for infrastructure-facing APIs.

### 6.3 Single shared Python library

**Rejected.** The fastest possible option - the registry is a dict of
callables - but rules out the majority of what exists today: shell
scripts wrapping `curl` / `jq` / `git`, Go binaries, and the polyglot
long tail. Forcing everything into Python would cost more than any
in-process optimization saves. The **in-process fast path** (§3.1.1)
preserves the performance lever for Python-to-Python calls without
imposing it as the baseline.

### 6.4 Model Context Protocol (MCP) - adopt-as-is or subset?

**Accepted as prior art; partially adopted.** MCP is a STDIO+JSON
protocol for tool/agent integration; its request/response shape is
functionally equivalent to what this RFC specifies. Decision:
**MCP-compatible at the request/response level, not MCP-compliant in
full**. Shape (`id`, args/params, `result`, error envelope) is aligned
- a thin shim can translate. But MCP's session lifecycle, capability-
negotiation handshake, and `notifications/*` channel are out of scope;
they are features of a stateful server, while Agent-OS tools are
stateless by default. MCP's `resources` / `prompts` primitives are
L3/L6 concerns (memory service, mission manifests), not L2.

An MCP server **MAY** be wrapped as a single L2 tool whose handler
speaks MCP; an L2 tool **MAY** be exposed as an MCP endpoint by a small
shim. This avoids coupling L2's evolution to MCP's cadence while
capturing interop at low cost.

### 6.5 gRPC

**Rejected** as L2 default. Would satisfy strict-schema goals at codegen
+ dependency cost that dwarfs Agent-OS's scale and at the cost of
shell-scripted handlers (the majority). Reserved as an override per
RFC 0001 §9 if a profile-proven hot tool justifies it.

## 7. Mapping to reference implementations

### 7.1 Current state

| Artifact                                                   | Role              | Gap vs. this RFC                         |
|------------------------------------------------------------|-------------------|------------------------------------------|
| `agents/researcher/tools/iterative-search.sh`, `iterative-search-v2.sh` | retrieval | no descriptors; `v2` lives as a `.sh` alongside `v1` instead of `@2` in a registry |
| `agents/researcher/tools/kb-query.sh`                      | retrieval         | no descriptor; prose stdout              |
| `agents/researcher/tools/kb-add.sh`                        | memory            | no descriptor; error = exit code + stderr prose |
| `agents/researcher/tools/search.sh`, `synthesize.sh` (referenced in arch) | retrieval / composite | cited in `ARCHITECTURE-LAYERS.md` §3 L2 |
| `infrastructure/scripts/tick.sh`                           | **L4** dispatch   | cleanup: inline tool invocations become `invoke(…)` |
| `infrastructure/scripts/chat-monitor.sh`, `respond-to-chat.sh` | communication | no descriptors                           |
| `infrastructure/scripts/post.sh`, `mirror.sh`, `bookmark-intake.sh`, `bookmark-route.sh` (referenced) | communication / io | cited as outbound Discord + bookmark paths |
| OpenKB at `llm-kb/` (referenced)                           | backing store     | fronted by the `kb-*` shell scripts      |

Honest summary: each tool is individually correct but **collectively
unintrospectable**. There is no single place where a planner, a
dashboard, or an allowlist policy can ask "what tools exist? what do
they take? what do they return?"

### 7.2 Migration path

Three steps, **zero handler rewrites** in step 1:

1. **Write a `.tool.json` descriptor next to each handler.** Handler
   unchanged. Descriptor declares argv-style args and expected stdout
   shape via JSON Schema and points `handler` at the `.sh` path. For
   prose-stdout tools, initial `output_schema` is `{"type": "string"}`;
   tighten over time.
2. **Introduce a thin registry dispatcher** that reads descriptors,
   exposes the five operations, and shells out. Callers flip from
   `bash agents/researcher/tools/kb-query.sh "$q"` to
   `invoke("kb_query", {"question": q})`.
3. **Retrofit handlers to emit JSON-lines on `stdout`** (one line per
   request, success/failure envelope). The only step touching handler
   code.

Step 1 delivers ~70% of the value (introspectability, allowlisting,
type-checked args). Step 2 delivers uniform observability. Step 3
delivers streaming and strict output validation.

## 8. Reference implementation

None yet. A reference implementation under `infrastructure/capability/`
is planned: `registry.py` (reads descriptors, exposes the five
operations as a library and `agentctl tool …` CLI),
`schemas/tool.schema.json` (the descriptor meta-schema), and `tests/`
(conformance suite per the future RFC 0015).

## 9. Open questions

1. **Cross-host registries.** Same-host today; a future split turns the
   registry into a network service. Tentatively: new RFC.
2. **Cost / budget reporting.** Should each response include an `effort`
   field (time, money, upstream tokens) for cost-aware scheduling?
   Leaning yes, as a MINOR extension once observability has token
   accounting.
3. **Built-in tools vs. descriptor-declared.** Should trivial built-ins
   (`noop`, `echo`, `sleep`) skip descriptors? Preferred: no -
   uniformity beats code-size savings.
4. **Multi-version allowlist semantics.** If policy allowlists
   `web_search@1`, does a new `web_search@2` inherit the permission?
   Leaning: denied by default.
5. **MCP compliance mode.** Ship a shim so existing MCP servers plug
   in unmodified? Probably a follow-up RFC.
6. **Streaming over in-process.** Easy for unary; streaming needs a
   per-language generator/callback convention. Defer to the reference
   implementation; likely Python-only in v1.

## 10. References

- [RFC 2119 / 8174] - requirement language (via RFC 0000 §1.3).
- [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) - JSON.
- [JSON Schema 2020-12](https://json-schema.org/specification-links.html#2020-12).
- [Semantic Versioning 2.0.0](https://semver.org).
- [Model Context Protocol](https://modelcontextprotocol.io) - STDIO+JSON
  tool protocol; wire shape this RFC partially adopts.
- [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) - prior art for STDIO+JSON RPC at scale.
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling) - an L3 presentation, not a wire contract.
- Agent-OS RFCs 0000 (process), 0001 (interface principles; L2 defaults §8 row 0003), 0010 (observability), 0011 (memory), 0012 (envelope), 0013 (policy, informative).
- `docs/ARCHITECTURE-LAYERS.md` §3 L2 - the layer this RFC specifies.

## Appendix A - Worked example

A full `web_search` invocation, end to end, through STDIO + JSON lines.

### A.1 Descriptor on disk

`agents/researcher/tools/web_search.tool.json`:

```json
{
  "name":        "web_search",
  "version":     "1.0.0",
  "description": "DuckDuckGo HTML search; returns up to N ranked results.",
  "handler":     "agents/researcher/tools/search.sh",
  "timeout_s":   30,
  "idempotent":  true,
  "categories":  ["retrieval"],
  "provenance":  "tool",
  "input_schema": {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "required": ["query"],
    "properties": {
      "query":       {"type": "string", "minLength": 1, "maxLength": 256},
      "max_results": {"type": "integer", "minimum": 1, "maximum": 50, "default": 10}
    },
    "additionalProperties": false
  },
  "output_schema": {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object", "required": ["results"],
    "properties": {
      "results": {
        "type": "array",
        "items": {
          "type": "object", "required": ["title", "url"],
          "properties": {
            "title":   {"type": "string"},
            "url":     {"type": "string", "format": "uri"},
            "snippet": {"type": "string"}
          }
        }
      }
    }
  },
  "resources": {
    "cpu_seconds": 10, "memory_mb": 128,
    "network_egress": ["duckduckgo.com", "*.duckduckgo.com"]
  }
}
```

### A.2 Agent call

```
invoke(
  tool    = "web_search@1",
  args    = {"query": "small language models for edge inference", "max_results": 5},
  context = {"trace_id":"abc123", "actor":"researcher@daily-briefing",
             "provenance":"llm", "ts":"2026-04-24T20:00:00Z",
             "cwd":"/var/lib/agent-os/campaigns/daily-briefing/workspace"}
)
```

### A.3 Registry pre-flight

Resolve `web_search@1` -> descriptor; validate `args` vs. `input_schema`
-> pass; `policy.check` -> `{allow: true}`; spawn
`bash agents/researcher/tools/search.sh` with stdin/stdout pipes,
`cwd=context.cwd`, `timeout_s=30`.

### A.4 Wire traffic

Registry -> handler `stdin`, one line:

```json
{"id":"req-01HW9K5F","args":{"query":"small language models for edge inference","max_results":5},"context":{"trace_id":"abc123","actor":"researcher@daily-briefing","provenance":"llm","ts":"2026-04-24T20:00:00Z","cwd":"/var/lib/agent-os/campaigns/daily-briefing/workspace"}}
```

Handler -> `stdout`, one line after ~740 ms:

```json
{"id":"req-01HW9K5F","ok":true,"result":{"results":[{"title":"Phi-3 Mini: 3.8B Model for Edge","url":"https://…","snippet":"…"},{"title":"Gemma 2B Technical Report","url":"https://…","snippet":"…"},{"title":"TinyLlama 1.1B LM","url":"https://…","snippet":"…"}]}}
```

Handler exits 0.

### A.5 Registry post-flight

Parse; `ok: true`; validate `result` vs. `output_schema` -> pass; emit
one observability event:

```json
{
  "ts":"2026-04-24T20:00:00.740Z", "trace_id":"abc123", "layer":"L2",
  "op":"invoke", "actor":"researcher@daily-briefing", "level":"info",
  "outcome":"success", "duration_ms":740, "provenance":"llm",
  "inputs":  {"args_hash":"sha256:4e4f…", "args_size_bytes":178},
  "outputs": {"result_size_bytes":1984},
  "tags":    {"tool":"web_search", "tool_version":"1.0.0",
              "categories":["retrieval"], "campaign":"daily-briefing"}
}
```

Return `{ok: true, result: {results: […]}}` to the caller.

### A.6 Failure variant

Same request, DuckDuckGo returns HTTP 503. Handler stdout:

```json
{"id":"req-01HW9K5F","ok":false,"error":{"type":"upstream_error","message":"DuckDuckGo returned HTTP 503","retryable":true,"detail":{"http_status":503}}}
```

The registry emits an event with `outcome: "error"`, `level: "warn"`,
`outputs.error_type: "upstream_error"`, and returns the error to the
caller. The conductor (RFC 0005) sees `retryable: true` on an
`idempotent: true` tool and **MAY** reissue after a backoff.

## Appendix B - Glossary

See RFC 0000 Appendix B, RFC 0001 Appendix B, and §1.4 above.
Additional terms: **Descriptor** (machine-readable `*.tool.json` /
`.yaml` record), **Handler** (executable or in-process entry point it
points to), **In-process** (library call, not subprocess spawn;
§3.1.1), **Idempotent tool** (same canonicalized args within window ->
same result), **Pinning** (the `@MAJOR` suffix fixing the major version
the caller intends; §3.7).

## Appendix C - Changelog

| Date       | Change                                     |
|------------|--------------------------------------------|
| 2026-04-24 | Initial draft                              |

---

*Answers to RFC 0000 §6 required questions (all answered):*

1. **Transport?** STDIO (subprocess stdin/stdout) by default; in-process
   library call as an opt-in fast path. §3.1.
2. **Encoding?** UTF-8 JSON, one object per line (JSONL); descriptors
   **MAY** also be YAML. §3.2.
3. **RPC shape?** Request/response (unary); optional streaming partials
   terminated by a final frame. §3.3.
4. **Operations?** `invoke`, `register`, `list_tools`, `describe`,
   `health`. §3.4.
5. **Schema?** `ToolDescriptor` in §3.5.1; frames in §3.5.3; JSON Schema
   2020-12 for `input_schema` / `output_schema`.
6. **Versioning?** SemVer; agents pin with `@MAJOR`; the registry **MAY**
   host multiple majors. §3.7.
7. **Failed call?** Typed error envelope with a closed set of `type`
   values, `message`, optional `detail`, advisory `retryable`. §3.6.
8. **Events?** One event per invocation - `tool`, `tool_version`,
   `args_hash`, `duration_ms`, `outcome`, `result_size_bytes` plus the
   standard envelope. §4.1.
9. **Health?** `health(tool_name)` returns
   `{status, checks, last_ok, last_fail}`; `agentctl status` aggregates.
   §3.4.5.
