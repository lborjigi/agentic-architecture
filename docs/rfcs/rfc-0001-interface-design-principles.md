# RFC 0001 - Interface Design Principles

| Field         | Value                                       |
|---------------|---------------------------------------------|
| Number        | 0001                                        |
| Title         | Interface Design Principles                 |
| Status        | Draft                                       |
| Type          | Informational (guidance, not contract)      |
| Layer / Plane | All                                         |
| Author        | Agent-OS maintainers                        |
| Created       | 2026-04-24                                  |
| Updated       | 2026-04-24                                  |
| Supersedes    | -                                           |
| Superseded-by | -                                           |
| Requires      | RFC 0000                                    |
| Companion     | `../ARCHITECTURE-LAYERS.md`                 |

## Abstract

This RFC establishes the decision framework every subsequent Agent-OS
interface RFC SHOULD use to pick a transport, an encoding, and an RPC shape.
It defines five decision axes, three option matrices (transport, encoding,
RPC shape), and one summary table assigning default choices to each layer
and cross-cutting service. Individual RFCs MAY override these defaults, but
MUST justify the override in their §6 "Alternatives considered" section.

## Status of this memo

This is an **Informational** RFC. It does not define a contract; it
articulates the principles against which contracts (RFCs >= 0002) will be
judged. A change to this RFC is consequential - it should force a review of
every interface RFC that inherits its defaults.

## 1. Introduction

### 1.1 Motivation

The architecture document enumerates ten interfaces (eight layers, two
planes) plus cross-cutting services. Picking transport and encoding
independently for each one produces inconsistency: adopters face ten
different SDKs, ten different error shapes, ten different versioning
schemes. That is exactly the state of most AI agent frameworks today.

The fix is not "use the same transport everywhere" - that would be wrong.
The fix is **use the right transport for each decision axis, from a small
menu, with stated defaults**. This RFC defines the menu.

### 1.2 Scope

This RFC covers:

- The five axes that SHOULD drive every interface decision.
- The menu of **transports**, **encodings**, and **RPC shapes** Agent-OS
  endorses, with trade-offs.
- Default choices per layer / plane / cross-cutting service.
- The conditions under which an RFC MAY break a default.

### 1.3 Non-goals

- This RFC does not specify any actual interface. Each interface gets its
  own RFC.
- This RFC does not specify a language, runtime, or framework - those are
  implementation choices.
- This RFC does not specify versioning rules for the Agent-OS project as a
  whole. That belongs in RFC 0014.

### 1.4 Terminology

Uses RFC 2119 keywords per RFC 0000 §1.3. Additionally:

- **Transport** - how bytes get from caller to callee (HTTP, STDIO, a
  file, a socket).
- **Encoding** - how structured data is serialized to bytes (JSON, YAML,
  NDJSON, Protobuf).
- **RPC shape** - the conversational pattern (request/response, streaming,
  pub/sub, file-drop).
- **Interface** - a contract exposed by one layer to callers one level up.

## 2. Design principles

These seven principles are the north star. Every decision matrix in §5-§7
is derived from them.

1. **Boring before clever.** Prefer the most widely-understood option at
   parity. An operator can debug `curl`/`cat`/`tail` at 3am; they cannot
   debug a bespoke binary protocol.

2. **Debuggability is a first-class property.** If a transport cannot be
   inspected with standard UNIX tools (`less`, `jq`, `tail -f`), it MUST
   earn its seat by delivering something the boring option cannot.

3. **Human-writable where humans write; machine-optimized where machines
   dominate.** Missions, policies, and prompts are authored by humans ->
   YAML/Markdown. Event streams are written by machines at high rate ->
   NDJSON. Model inference sees gigabytes of tokens -> keep binary options
   open.

4. **Stateless across process boundaries.** Interfaces SHOULD be restartable
   mid-conversation. This rules out hidden TCP-level session state for
   anything that isn't explicitly a streaming protocol.

5. **One envelope everywhere.** Every message across every layer carries
   the same core fields (`from`, `to`, `ts`, `trace_id`, `provenance`). See
   RFC 0012. Diversity lives in the payload, not the header.

6. **Append-only where possible.** Mutation is expensive to reason about.
   Event streams, git history, filesystem drop-boxes all follow append-only
   semantics. Mutable state lives behind an append-only change log.

7. **Local-first, network-optional.** The default deployment is a single
   machine. Anything that works over a network MUST also work with two
   processes on the same box. Ollama-over-HTTP-localhost is the template.

## 3. The five decision axes

Before picking a transport, answer these five questions.

| Axis | Options | Example |
|------|---------|---------|
| **A. Locality** | in-process / same-host / cross-host / cross-org | L1 Substrate on the same box (same-host) vs. OpenAI API (cross-org) |
| **B. Cardinality** | 1:1 request/response / 1:N streaming / N:M pub-sub | Tool invoke (1:1) vs. event bus (N:M) |
| **C. Volume** | bursty low-rate / steady high-rate / mixed | Agent dispatch (bursty) vs. telemetry events (steady high-rate) |
| **D. Author** | human-written / machine-written / both | Mission manifest (human) vs. score record (machine) |
| **E. Trust** | fully trusted / semi-trusted / untrusted | Internal tool call (trusted) vs. inbound webhook (untrusted) |

The answers to A-E drive the picks in §5-§7.

## 4. Anti-patterns we will not adopt

- **Custom binary framing.** If the right answer looks like HTTP-but-not-
  quite or TCP-with-our-own-frame, the answer is wrong. Pick HTTP, gRPC,
  or a standard line protocol.
- **XML anywhere in the system.** Does not pay for itself against JSON/YAML.
- **GraphQL for infrastructure-facing APIs.** GraphQL is great for UIs; it
  is the wrong abstraction for tool-to-tool contracts that need stable
  shapes.
- **Kafka / Kinesis / NATS for local messaging.** The filesystem is a
  perfectly adequate message bus at Agent-OS scale. We adopt these only
  when we outgrow single-box deployment.
- **SOAP. Ever.**

## 5. Transport matrix

| Transport | One-liner | Best for | Avoid when | Example |
|-----------|-----------|----------|------------|---------|
| **In-process function call** | native call | L-internal coupling | crossing a trust or language boundary | Python helper calling helper |
| **STDIO + line protocol** | `{"req":…}\n{"res":…}\n` | same-host tool/agent with one peer | you need multiplexing or cross-host | LSP, MCP, any `cmd | jq` pipeline |
| **Unix domain socket** | IPC byte stream | same-host with multiple peers, no HTTP overhead | cross-host | Docker daemon, PostgreSQL |
| **File drop (dir as mailbox)** | write to `inbox/*.md` | asynchronous hand-off, audit trail for free, survives restarts | latency-sensitive paths (<100 ms) | Example: `coordination/dropbox/*` |
| **Append-only file (NDJSON / JSONL)** | `echo "$event" >> log.ndjson` | event stream, structured log | random access | `events.jsonl`, `CHANGELOG.md` |
| **HTTP/1.1 + JSON (REST)** | request/response over HTTP | cross-host, cross-language, human-debuggable | sub-millisecond latency, binary payloads | Ollama (`POST /api/generate`), Discord REST |
| **HTTP + Server-Sent Events (SSE)** | chunked `text/event-stream` | one-way streaming (LLM token stream) | bidirectional needs | OpenAI streaming completions |
| **WebSocket** | full-duplex over HTTP | bidirectional, stateful, realtime | short-lived 1:1 calls | Discord gateway |
| **gRPC over HTTP/2** | Protobuf + generated stubs | cross-language strict schema, high-rate RPC, streaming in both directions | human debuggability is paramount; cost of new dependency | Internal microservices in polyglot orgs |
| **Git (refs + commits)** | content-addressed versioned store | immutable audit trail, rollback, signed provenance | high-frequency writes | L5 Genome branches |
| **SQLite (local file DB)** | indexed, transactional, single-writer | structured queries with joins, small-to-mid scale | distributed writes | `data/scores.db` |

### 5.1 Defaults by locality

| Locality | Default transport | Rationale |
|----------|-------------------|-----------|
| in-process | native function call | zero serialization |
| same-host, sync | STDIO + JSON lines | debuggable, no daemon |
| same-host, async | file-drop | audit trail + survives restarts |
| same-host, many-producers -> many-consumers | append-only NDJSON | one reader-friendly stream |
| cross-host, sync | HTTP/JSON REST | lingua franca |
| cross-host, streaming | SSE (one-way) or WebSocket (bidirectional) | standard |
| cross-org, sync | HTTP/JSON REST | always |
| versioned artefacts | Git | content-addressing for free |
| structured state with queries | SQLite | no service to run |

## 6. Encoding matrix

| Encoding | When | When not | Example |
|----------|------|----------|---------|
| **JSON** | default for any machine-readable payload; APIs; telemetry | when humans will hand-edit a lot | Ollama request body |
| **NDJSON / JSONL** | append-only event streams, batch pipelines | random access, structured queries | `events.jsonl` |
| **YAML** | human-authored declarative configs; preserves comments + ordering | machine-only paths; signed artefacts (ambiguity risk) | `campaign.yaml`, `config/layers/*.yaml` |
| **Markdown (+ YAML frontmatter)** | human-authored content with structured metadata; prompts; RFCs | purely machine-to-machine exchange | RFC itself, `coordination/dropbox/*.md` |
| **Protobuf** | strict contracts, cross-language, high-volume or latency-critical | no gRPC client on the other side; human-debug is needed | reserved for RFC 0002 (Substrate) if local inference outgrows HTTP/JSON |
| **Plain text / log format** | unstructured human logs | anything machines must reliably parse | `/tmp/*.log` legacy only |
| **SQL schema** | relational state with queries | small single-use state (prefer JSON file) | `data/scores.db` tables |
| **Rego / OPA** | complex policy with set-membership logic | simple allowlists (prefer YAML) | potential L5 policy expressions |
| **JSON Schema** | every machine-consumed config MUST have one | - | `config/schemas/*.schema.json` |

### 6.1 One canonical message envelope

Regardless of encoding, every cross-layer message carries the envelope
defined in RFC 0012 (identity & provenance). JSON and YAML renderings of
that envelope are equivalent; conversion is straight.

## 7. RPC-shape matrix

| RPC shape | Pattern | Best for | Agent-OS home |
|-----------|---------|----------|---------------|
| **Request/response** | client sends, server returns once | tool invoke; config read; inference (non-streaming) | L2 capability; L9 control read |
| **Streaming response (SSE)** | one request, many chunks | LLM token stream | L1 substrate |
| **Pub/sub on append-only log** | producer appends, consumer tails | telemetry; audit trail | L10 observability, L5 CHANGELOG |
| **File-drop + polling** | producer writes to `inbox/`; consumer scans | agent hand-off; deferred work | L4 conductor (common default in file-drop stacks) |
| **Declarative apply / reconcile** | client posts desired state; controller converges | control plane; missions | L9 control; L6 missions |
| **CLI invocation** | operator runs a command; it returns | human-in-the-loop ops | `agentctl` front-end over L9 |
| **Git branch/merge** | propose on a branch, verify, commit or revert | self-evolution | L5 genome |
| **GraphQL / SQL query** | client specifies required fields | dashboards reading aggregated state | L7 interface (read-only) |

### 7.1 One shape per interface

An interface **SHOULD** expose exactly one primary RPC shape. An interface
that tries to be REST-and-pub/sub-and-file-drop ends up with three half-
implementations.  Interfaces MAY expose a secondary read-only projection
(e.g., a dashboard query view over an event log) - that projection is
treated as a separate interface for schema-and-version purposes.

## 8. Default assignments - the master table

The following table sets the **default** transport / encoding / shape for
every Agent-OS interface. The individual interface RFCs (0002-0012) MAY
override, but MUST justify in their §6 "Alternatives considered".

| # | Interface | Locality | Transport | Encoding | RPC shape | Why |
|---|-----------|----------|-----------|----------|-----------|-----|
| 0002 | **L1 Substrate** (inference) | same-host (+ cross-org adapters) | HTTP/1.1 + SSE (for streaming) | JSON | Request/response, streaming response | OpenAI-compatible is already a de-facto standard; Ollama implements it; every cloud model does too |
| 0003 | **L2 Capability** (tool registry + invoke) | same-host | STDIO + JSON lines (MCP-style) OR in-process where language matches | JSON | Request/response | Boring, debuggable, composable with shell pipelines; schema discoverable |
| 0004 | **L3 Agent** (cognitive unit) | same-host | Process spawn + stdin/stdout + file-drop for results | Markdown+YAML frontmatter for messages; JSON for state | File-drop + polling | Audit trail is free; survives restarts; matches common file-drop coordination models |
| 0005 | **L4 Conductor** (orchestration primitives) | same-host | Filesystem (directories-as-queues, files-as-messages, `flock` for locks) | Markdown+YAML frontmatter | File-drop + polling + declarative schedule | Filesystem is a perfectly adequate bus at one-box scale; inspectable with `ls`/`cat` |
| 0006 | **L5 Genome** (self-evolution) | same-host | Git branches + commits + SQLite for metrics | JSON for structured state; Markdown for narrative | Branch/verify/merge | Content-addressing for free; rollback is `git revert`; audit is `git log` |
| 0007 | **L6 Mission** (applications) | same-host | YAML files on disk + directory layout | YAML (manifest); Markdown (prompts, conclusions) | Declarative apply | Missions are authored by humans; git tracks them |
| 0008 | **L7 Interface** (human <-> system) | cross-org (chat) + same-host (CLI/dashboard) | Discord REST + Gateway WebSocket; HTTP/JSON for dashboard; STDIO for CLI | JSON (API); Markdown (chat content) | Request/response + pub/sub + CLI | Meets humans where they are; one surface per audience |
| 0009 | **Control Plane** (`agentctl` + config) | same-host (default); may expose over HTTP later | CLI over filesystem + optional HTTP/JSON | YAML (source of truth); JSON (on-the-wire when exposed) | Declarative apply / reconcile + CLI verbs (`get`/`set`/`diff`/`apply`) | Kubernetes-style declarative config is proven at exactly this complexity |
| 0010 | **Observability Plane** (event envelope) | same-host | Append-only NDJSON + SQLite view | NDJSON (source) + SQL (queried projection) | Pub/sub on append-only log | One canonical log; every dashboard/alert is a derived view |
| 0011 | **Memory Service** | in-process / same-host | library call + SQLite + vector DB + OpenKB | JSON API, opaque storage | Request/response (`read`/`write`/`search`) | Caller doesn't know or care about the backend tier |
| 0012 | **Message Envelope & Provenance** | every layer | YAML frontmatter (for file-based messages) OR JSON header (for HTTP messages) | - | - (it is a schema, not an RPC) | One envelope, two renderings; lossless conversion |

### 8.1 Reading the table

- **Locality** determines transport before anything else does. If it's in
  the same process, you don't need HTTP. If it's cross-org, you don't get
  to skip HTTP.
- **Author** (machine vs. human) determines encoding before anything else
  does. Humans write YAML+Markdown; machines write JSON/NDJSON.
- **Cardinality + volume** determine RPC shape. 1:1 low-rate -> request/
  response. 1:N high-rate -> pub/sub on append-only log.

## 9. When to break these defaults

An individual RFC **MAY** override a default, but MUST:

1. State the override clearly in its header.
2. Cite which default it is breaking (e.g., "L2 default is STDIO; this RFC
   uses HTTP because…").
3. Demonstrate one of the following justifications:

   a. **Cross-org call.** Cloud LLM, Discord, Slack - HTTP is mandatory
      whether you like it or not.

   b. **Order-of-magnitude performance.** Measured, not projected. "We
      profiled this at 10k/sec and JSON over HTTP cost 40 ms per call.
      Protobuf over gRPC drops it to 3 ms."

   c. **Strict cross-language schema.** Two+ languages in the hot path,
      and typos in field names are causing production bugs -> gRPC earns
      its keep.

   d. **User-declared constraint.** The operator explicitly
      asks for it (e.g., "the dashboard must expose Prometheus").

4. Describe the migration path back to the default if the justification
   weakens (e.g., "drop gRPC when the polyglot requirement goes away").

Overrides without a §6 justification are grounds for rejecting the RFC at
last-call.

## 10. Worked examples of the framework

### 10.1 Tool invoke (L2 Capability)

| Axis | Answer |
|------|--------|
| Locality | same-host |
| Cardinality | 1:1 |
| Volume | bursty, low-rate |
| Author | machine writes the call; tool code is human-authored |
| Trust | fully trusted (internal) |

-> STDIO + JSON lines. Request is one JSON object on stdin, response is one
JSON object on stdout. No daemon, no port. Typical reference-stack tools are
shell scripts doing exactly this; adding a schema declaration file per
tool makes it conformant.

### 10.2 LLM inference (L1 Substrate)

| Axis | Answer |
|------|--------|
| Locality | same-host (Ollama) **or** cross-org (OpenAI/Anthropic) |
| Cardinality | 1:1 for synchronous, 1:N for token stream |
| Volume | bursty, small number of concurrent calls (GPU is the bottleneck) |
| Author | machine |
| Trust | fully trusted locally; semi-trusted cross-org |

-> HTTP/1.1 + JSON for request/response; SSE for streaming. This is the
OpenAI-compatible shape every major provider now exposes; Ollama also
exposes it. Choosing anything else buys incompatibility for no gain.

### 10.3 Event emission (Observability Plane)

| Axis | Answer |
|------|--------|
| Locality | same-host |
| Cardinality | N:M (every layer writes; many handlers read) |
| Volume | steady, moderate-to-high |
| Author | machine |
| Trust | fully trusted |

-> Append-only NDJSON. Producers `echo` a JSON line to a well-known path.
Consumers tail it. A SQLite view is populated for query convenience. No
broker to run; zero operational surface.

### 10.4 Mission manifest (L6 Mission)

| Axis | Answer |
|------|--------|
| Locality | same-host |
| Cardinality | 1:1 (one manifest, one controller) |
| Volume | very low (authored rarely) |
| Author | human |
| Trust | trusted, signed-by-commit |

-> YAML on disk, validated against a JSON Schema, tracked in git. No RPC
shape at all - this is a declarative artefact the conductor reconciles
against. `agentctl apply -f campaign.yaml`.

### 10.5 Operator command (Control Plane)

| Axis | Answer |
|------|--------|
| Locality | same-host now; same-cluster eventually |
| Cardinality | 1:1 |
| Volume | very low |
| Author | human |
| Trust | fully trusted (authenticated operator) |

-> `agentctl <verb>` CLI acting on YAML files in `config/` today. Optional
HTTP/JSON façade later when multi-user or remote operation is needed -
same verbs, same YAML shapes, just wrapped in a server.

## 11. Operational considerations

### 11.1 Observability

This RFC emits no events. Its decisions, however, constrain every RFC
that does: all telemetry MUST be encoded per RFC 0010 on top of the
envelope from RFC 0012. That is how "uniform monitoring" actually happens.

### 11.2 Configuration

No runtime configuration - this RFC is a decision record, not a runtime
component.

### 11.3 Failure modes

Not applicable (this RFC does not run). The failure mode being averted is
**drift**: interfaces that start consistent and slowly diverge into a bag
of one-off choices. The review process in RFC 0000 §5 and the mandatory
"Alternatives considered" in every RFC are the countermeasures.

## 12. Security considerations

Interface choices have security consequences:

- **HTTP on localhost** is not a trust boundary by default. Local code can
  reach it. That is usually what Agent-OS wants; when it is not, an RFC
  MUST add authentication (bearer token minimum).
- **File-drop** inherits filesystem permissions. Directories used as
  mailboxes MUST be owned by the producer-consumer pair only.
- **Append-only event streams** MUST be line-atomic to prevent torn writes
  (a single `echo "$json"` to a O_APPEND descriptor is atomic up to
  PIPE_BUF bytes; see `pipe(7)`).
- **YAML** has known attacks via unsafe type tags (`!!python/object`). All
  YAML consumers MUST use safe-load.
- **JSON Schema** validation is REQUIRED for every machine-consumed
  declarative file.

## 13. Alternatives considered

### 13.1 "Just use gRPC everywhere"

Rejected. Buys strict contracts and performance at the cost of
debuggability and a universal new-contributor tax (`.proto` files,
codegen, language-specific stubs). Agent-OS is dominated by scripted
components and human-authored configs; gRPC is the wrong default. Reserved
as an override option where the four justifications in §9 apply.

### 13.2 "Just use HTTP everywhere"

Rejected. Forces a daemon into every same-process hop (L2 tool call, L3
agent invoke). Loses the free audit trail file-drop provides. Loses the
trivial inspectability STDIO+JSON-lines provides.

### 13.3 "Just use the filesystem everywhere"

Rejected. Cannot reach cross-org endpoints. Cannot stream token-level
output (we'd need a tail on a partial file; possible but pathological). No
generic fit for inference-provider APIs.

### 13.4 "Let each RFC pick freely"

Rejected. Produces the current state (ten one-offs) exactly. The whole
point of this RFC is to shrink the decision surface.

### 13.5 "Formalize with OpenAPI/AsyncAPI"

Partly accepted. Individual HTTP-based RFCs MAY embed OpenAPI fragments
in their Appendix A. But OpenAPI does not describe the majority of
Agent-OS interfaces (STDIO, file-drop, git), so it cannot be the top-level
formalism.

## 14. Mapping to reference implementations

| Component today | RFC default | Already compliant? |
|-----------------|-------------|--------------------|
| Ollama `POST /api/generate` | HTTP/JSON | yes |
| `agents/*/tools/*.sh` | STDIO+JSON | partial - tools take/emit text, not strict JSON |
| `coordination/dropbox/*.md` | file-drop + YAML frontmatter + Markdown | yes |
| `coordination/channels/evolution/CHANGELOG.md` | append-only | yes |
| `campaigns/*/campaign.yaml` | YAML + JSON Schema | partial - no schema file yet |
| `genome/generation.json` | JSON (machine) | yes |
| `data/scores.db` | SQLite | yes |
| Discord REST+Gateway | HTTP+WebSocket | yes |
| `/tmp/*.log` plain text | append-only NDJSON | no - legacy |
| `config/external/skill-host/settings.json` | YAML under `config/` | no - scattered config |

Gaps here are the items RFCs 0002-0012 will close.

## 15. Reference implementation

None. This is an Informational RFC. Reference implementations live in each
Standards-Track RFC from 0002 onward.

## 16. Open questions

1. **Protobuf fallback for L1:** at what throughput does HTTP/JSON actually
   hurt? TBD when profiling data exists. Until then: HTTP/JSON.
2. **Control-plane over HTTP:** should RFC 0009 mandate a local HTTP
   listener from day one or only when multi-user needs arise? Lean toward
   CLI-only v1, HTTP-later v2.
3. **GraphQL for dashboard read-views:** worth a dedicated RFC
   (informational) if we find ourselves writing many ad-hoc projection
   endpoints.

## 17. References

- [RFC 2119 / 8174] requirement language (via RFC 0000).
- [JSON RFC 8259](https://www.rfc-editor.org/rfc/rfc8259).
- [NDJSON](https://github.com/ndjson/ndjson-spec) - line-delimited JSON.
- [Server-Sent Events - W3C](https://html.spec.whatwg.org/multipage/server-sent-events.html).
- [gRPC](https://grpc.io) and [Protobuf](https://protobuf.dev).
- [JSON Schema](https://json-schema.org).
- [Kubernetes API conventions](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md) - prior art for declarative apply and versioning.
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io) - prior
  art for STDIO+JSON tool protocol.
- [OpenAI-compatible API](https://platform.openai.com/docs/api-reference) -
  the de-facto inference interface.

## Appendix A - Decision flowchart

```
                    +-------------------------+
                    |   Start new interface   |
                    +-----------+-------------+
                                |
                                v
                 +------------------------------+
                 | What is the locality?        |
                 +---+-------------------+------+
                     |                   |
            same-host|                   |cross-host / cross-org
                     v                   v
         +------------------+   +--------------------------+
         | Async or sync?   |   |   HTTP/JSON (REST).      |
         +-+--------------+-+   |   SSE if streaming.      |
           |              |     |   gRPC only if §9 holds. |
        sync            async   +--------------------------+
           |              |
           v              v
   +-------------+ +--------------------------+
   | STDIO + JSON| | File-drop                |
   | lines.      | | + YAML-frontmatter/MD    |
   | One shot.   | | (auditable by default).  |
   +-------------+ +--------------------------+
```

## Appendix B - Glossary

See RFC 0000 Appendix B. Additionally:

- **De-facto standard** - a spec adopted by enough implementers that
  diverging from it costs you interoperability. OpenAI-compatible is the
  de-facto standard for LLM inference.
- **Lingua franca** - the format you pick when you have nothing better to
  go on. HTTP/JSON. Plain UTF-8 text. YAML with comments.

## Appendix C - Changelog

| Date       | Change                                     |
|------------|--------------------------------------------|
| 2026-04-24 | Initial draft                              |
