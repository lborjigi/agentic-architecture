# RFC 0010 - Observability Event Envelope

| Field         | Value                                       |
|---------------|---------------------------------------------|
| Number        | 0010                                        |
| Title         | Observability Event Envelope                |
| Status        | Draft                                       |
| Type          | Standards Track                             |
| Layer / Plane | Observability                               |
| Author        | Agent-OS maintainers                        |
| Created       | 2026-04-24                                  |
| Updated       | 2026-04-24                                  |
| Supersedes    | -                                           |
| Superseded-by | -                                           |
| Requires      | RFC 0000, RFC 0001, RFC 0012                |
| Companion     | `../ARCHITECTURE-LAYERS.md` §3a.2           |

## Abstract

This RFC specifies the **Observability Plane** of Agent-OS: a
single append-only NDJSON event stream to which every layer
(L0-L7), every control-plane component, and the observability
plane itself emit structured events. Logs, metrics, traces, and
health probes are all views derived from this one stream - there
is no second source of truth. The heart of the RFC is the
canonical **event envelope**, an 18-field JSON document whose
`trace_id` binds events across layers into one causal chain. The
RFC also defines the emission API (`event.emit`), query APIs
(`event.query`, `event.tail`), per-component `health()` contract,
pluggable handlers, alerting, retention, schema versioning,
redaction, and a migration plan from scattered ad hoc telemetry into
one `data/events.jsonl`.

## Status of this memo

**Standards Track**, `Draft`. Foundational: RFCs 0002-0009 and 0011
reference this envelope from their §4.1 Observability sections.
Last-call **SHOULD** use the long form (14 days) of RFC 0000 §5.

## 1. Introduction

### 1.1 Motivation

Telemetry in a typical reference stack is split across five surfaces:
`data/scores.db` (`generations`, `scores`),
`coordination/channels/evolution/CHANGELOG.md` (L5 audit log),
`/tmp/agent-os-tick.log` (stdout of
`infrastructure/scripts/tick.sh`), Discord channels (human mirror),
and `infrastructure/dashboard/server.py` (planned, reading SQLite
directly). Each has its own shape and reader; no operator can ask
*"what happened with trace `e4c2…` between 19:00 and 19:10?"*
without writing a new reader per source.
`docs/ARCHITECTURE-LAYERS.md` §3a.2 names this the **Observability
Plane** and states the fix: one envelope, one append-only stream,
many pluggable handlers. This RFC is the contract that makes that
mechanical.

### 1.2 Scope

In scope: canonical JSON **event envelope** (§3.5) + JSON Schema
(Appendix B); NDJSON wire format at `data/events.jsonl`
(§3.1-3.2); `event.emit`/`query`/`tail` (§3.4.1-2); metrics
(§3.4.3) and traces (§3.4.4) as conventional events;
per-component `health()` (§3.4.5); handler configuration
contract (§4.2; full schema in RFC 0009); alerting (§3.4.6);
retention, rotation, redaction (§4.4, §5); schema versioning
(§3.7); migration (§7).

### 1.3 Non-goals

Out of scope: dashboard visual layout; OpenTelemetry wire format
in v1 (semantics-compatible only, §6.1); message broker
(filesystem-only in v1, §6.4); cross-layer application messages
(RFC 0012's job, §1.5); L5 state source-of-truth (git stays
authoritative; this RFC only defines *events* describing L5
actions).

### 1.4 Terminology

RFC 2119 keywords per RFC 0000 §1.3. **Event** - one JSON document
conforming to §3.5. **Stream** - append-only sequence at
`data/events.jsonl`. **Handler** - a consumer plugged in via §4.2.
**Projection** - derived store maintained by a handler, always
rebuildable from the stream. **Emitter** - any code path calling
`event.emit`. **Trace** - events sharing one `trace_id` across
layers. **Span** - optional finer unit within a trace
(`span_id`), closed by `trace.end` with `duration_ms`.

### 1.5 Relationship to RFC 0012 (Message Envelope)

Both RFCs define a "JSON envelope" but they are **distinct**: RFC
0012 moves application data *between* layers (`from`/`to`/`reply_to`;
consumable; deletable; 1:1 or 1:N). RFC 0010 describes what a layer
*did* (`layer`/`component`/`actor`; immutable; append-only; N:M).
They share three fields by design for trivial correlation:
`trace_id`, `provenance`, `ts`. When a layer receives a message it
**MUST** copy the message's `trace_id` into every event it emits
while handling that work; when emitting a fresh top-level message
it **SHOULD** reuse its enclosing `trace_id` or mint a new one via
`trace.start`.

## 2. Requirements

- **REQ-1 (MUST):** Every event **MUST** validate against Appendix B.
- **REQ-2 (MUST):** Every event **MUST** include non-null
  `schema_version`, `event_id`, `ts`, `trace_id`, `parent_trace`
  (nullable), `layer`, `component`, `op`, `actor`, `level`,
  `outcome`, `provenance`.
- **REQ-3 (MUST):** Every event **MUST** carry a `trace_id`; if
  none is inherited, call `trace.start` to mint one.
- **REQ-4 (MUST):** Wire format **MUST** be NDJSON - one event per
  line, UTF-8, `\n`-terminated.
- **REQ-5 (MUST):** Emission **MUST NOT** raise into the caller;
  failures log to stderr and drop.
- **REQ-6 (MUST):** Lines **SHOULD** stay <= 64 KiB; larger payloads
  **MUST** be externalized and referenced by `refs.payload_sha256`.
- **REQ-7 (MUST):** Writes **MUST** use `O_APPEND` (or equivalent)
  so concurrent writers do not tear lines.
- **REQ-8 (MUST):** Handlers **MUST** implement back-pressure
  internally; they **MUST NOT** block the emitter.
- **REQ-9 (MUST):** `inputs`, `outputs`, `tags`, `refs`, `error.*`
  **MUST NOT** contain secrets; redaction is applied at the
  emitter boundary per §5.
- **REQ-10 (MUST):** `data/events.jsonl` mode **MUST** be `0640`,
  owner = runtime user.
- **REQ-11 (SHOULD):** Emission p99 **SHOULD** be <= 1 ms for <= 4
  KiB payloads on reference hardware.
- **REQ-12 (SHOULD):** Long-running components **SHOULD** expose
  `health()` (§3.4.5) and emit `component_health` at least every
  60 s.
- **REQ-13 (MAY):** Emitters **MAY** pre-assign `event_id` for
  retry deduplication; the SQLite projection **SHOULD** enforce
  uniqueness.
- **REQ-14 (MAY):** Consumers **MAY** maintain additional
  projections (SQLite, Parquet, Prometheus) as handlers.

## 3. Design

### 3.1 Transport

Per RFC 0001 §8 row 0010: **same-host append-only file** plus an
optional SQLite projection. Primary stream: `data/events.jsonl`,
opened with `O_APPEND` per write. Optional projection
`data/events.db` is populated by the sqlite handler and always
rebuildable from the stream. Live subscription (`event.tail`) is a
file-watch (inotify / kqueue / polling). No network transport in
v1 - cross-host delivery is a handler (Discord, Prometheus).
Rationale: the filesystem is an adequate N:M bus at one-box scale
(RFC 0001 §5.1), inspectable with `tail -f` and `jq`, survives
restarts, imposes zero operational surface.

### 3.2 Encoding

NDJSON (RFC 8259 objects separated by `\n`); one event = one line,
independently parseable. UTF-8, no BOM. Numeric fields are JSON
numbers; `duration_ms` is always an integer. Timestamps are RFC 3339
UTC with millisecond precision: `2026-04-24T20:00:00.123Z`. The
canonical form is always the JSON line; the SQLite projection uses
standard SQL column types.

### 3.3 RPC shape / interaction model

**Pub/sub on an append-only log** (RFC 0001 §7). Emitters
fire-and-forget; handlers fan out independently.

```
 L0 L1 L2 L3 L4 L5 L6 L7 Control   (emitters)
    \  \  \  | /  /  /  /
     +--+--+-+-+--+--+--+
              v
     data/events.jsonl   <- single append-only stream
              |
  +-----+-----+-----+------+-----+----+
stdout jsonl sqlite discord dashbd prom alert-rules
              |
              v
      data/events.db   (queryable projection)
```

Emitters do not know which handlers are configured; handlers do
not know which emitter produced a line. That is the architectural
point of the plane.

### 3.4 Operations

| Verb                | Shape                   | Purpose                        |
|---------------------|-------------------------|--------------------------------|
| `event.emit`        | fire-and-forget         | Emit one event                 |
| `event.query`       | request/response        | Bounded historical query       |
| `event.tail`        | streaming callback      | Live subscription              |
| `metric.*`          | fire-and-forget         | Sugar over `event.emit`        |
| `trace.*`           | fire-and-forget + id    | Span lifecycle                 |
| `health()`          | in-process callable     | Per-component status           |
| `alert.register`    | declarative rule        | Standing predicate over stream |

#### 3.4.1 `event.emit(layer, op, data)`

```python
event.emit(
  layer: "L0"|...|"L7"|"Control"|"Observability",
  op:    str,       # snake_case verb
  data:  dict,      # merged into the envelope (§3.5)
) -> None
```

The emitter builds a §3.5 envelope - filling `ts`, minting
`event_id` (UUIDv7) and `trace_id` if not inherited - applies the §5
redactor, serializes to one JSON line, appends to
`data/events.jsonl` via `O_APPEND`, and fans out to configured
handlers in parallel. Returns as soon as the line hits the stream.
**MUST NOT** raise (REQ-5); on I/O failure logs stderr with prefix
`[observability-emit-fail]` and returns. `data` **MUST** be
JSON-serializable; unknown keys land in `tags` if short
string-valued else are dropped with a stderr warning. Callers
**MAY** supply `event_id` (REQ-13) for retry dedup - SQLite
projection enforces uniqueness. Intra-process ordering = call
order; cross-process tie-breaker is lexicographic `(ts, event_id)`
(UUIDv7/ULID are time-ordered). Target <= 1 ms p99 for <= 4 KiB
(REQ-11); reference impl is a buffered writer flushing on line
boundaries.

#### 3.4.2 `event.query` and `event.tail`

```python
event.query(filter, since=None, until=None, limit=1000) -> list[Event]
event.tail(filter, handler, catchup=False) -> Subscription
```

Predicate grammar in v1 is narrow: `dict` (equality AND),
`list[dict]` (union OR), `"jq: ..."` (raw `jq` over the stream), or
`"sql: ..."` (raw SQL against the SQLite projection). Exposed via
`agentctl tail --filter 'layer=L5,op=verify'` (RFC 0009).
`event.tail` follows new lines; subscriber exceptions **MUST** be
caught and logged - a faulty subscriber **MUST NOT** stop the stream.

#### 3.4.3 Metrics

Metrics are events, not a second system:

| Call                                | Event `op`       |
|-------------------------------------|------------------|
| `metric.incr(name, tags, by=1)`     | `metric_incr`    |
| `metric.gauge(name, value, tags)`   | `metric_gauge`   |
| `metric.observe(name, value, tags)` | `metric_observe` |

`inputs.name`, `inputs.value` (gauge/observe), `inputs.by` (incr,
default 1); `tags` carry the label set. Aggregation (windows,
percentiles, rate) is a handler's job - emitter stays
dependency-free, aggregation swappable.

#### 3.4.4 Traces

```python
trace.start(name, *, tags={}) -> trace_id
trace.child(parent, name, *, tags={}) -> span_id
trace.end(trace_id, outcome, *, ...) -> None
```

`trace.start` emits `op="trace_start"`, mints a UUIDv7 `trace_id`,
sets `parent_trace=null`. `trace.child` emits the same `op` with
`parent_trace` set and a shared `trace_id`. `trace.end` emits
`op="trace_end"` with `duration_ms` and an `outcome`. Spans **MAY**
nest; the reference impl uses a context-local stack so `event.emit`
inside `with trace.span(…):` inherits trace/span fields
automatically. Semantics align with OpenTelemetry Trace/Span (§6.1)
so a future exporter handler can translate without re-instrumenting
emitters.

#### 3.4.5 Health contract

Every long-running component **SHOULD** expose `health()`:

```json
{ "status": "ready | degraded | failing | paused",
  "message": "one-line summary", "checks":  [
    {"name":"ollama_reachable","ok":true, "detail":"200 OK 12ms"},
    {"name":"disk_space",      "ok":true, "detail":"45 GB free"},
    {"name":"events_jsonl_open","ok":false,"detail":"EACCES"} ],
  "last_ok": "2026-04-24T19:50:00.000Z", "last_fail": null }
```

Script-based components (any `run.sh`) **MUST** accept `--health`,
print this JSON, exit 0 if `status ∈ {ready, degraded}` else 1.
In-process daemons **MUST** expose `health() -> dict`. Each
component **SHOULD** emit `op=component_health` every 60 s with
`outcome` mapping status (`ready|degraded -> success`, `failing ->
failure`, `paused -> skipped`). `agentctl status` (RFC 0009)
aggregates; Discord `#incidents` fires when any component flips to
`failing`.

#### 3.4.6 Alerting

```python
alert.register(rule, handler, name, throttle="5m") -> AlertId
```

A **rule** is declarative - `<expr> <op> <threshold> in <window>
for <scope>` - e.g. `error_rate > 0.10 in 5m for layer=L5` or
`count(op=infer,outcome=failure) > 3 in 1m for component=researcher`.
An alerting handler tails the stream, maintains a sliding window,
and fires `handler` when the predicate crosses true. Firing
**MUST** emit `layer=Observability, op=alert_fire`, deduped via
throttle. Alerts being events means "recent alerts" is just
another query.

### 3.5 Data model - the canonical event envelope

The interoperability contract of this RFC; formal JSON Schema in
Appendix B.

```json
{ "ts": "2026-04-24T20:00:00.123Z", "schema_version": "1",
  "event_id":     "018f5d83-6b88-7a2e-9f10-2a9d4c8e3b11",
  "trace_id":     "018f5d83-6b88-7a2e-9f10-2a9d4c8e3b10",
  "parent_trace": null, "span_id": null,
  "layer": "L5", "component": "cortex", "op": "verify",
  "actor": {"kind":"agent","id":"cortex"},
  "level": "info", "outcome": "success", "duration_ms": 142000,
  "provenance": "llm",
  "inputs":  {"branch":"gen/028/router-extraction"},
  "outputs": {"tests_passed":true,"generation":28},
  "error":   null,
  "tags":    {"campaign":"daily-briefing","model":"gemma4:31b"},
  "refs":    {"commit":"abc1234","branch":"gen/028/router-extraction"} }
```

#### 3.5.1 Field reference

| Field            | Type         | Req? | Constraint / Notes                                          |
|------------------|--------------|------|-------------------------------------------------------------|
| `ts`             | string       | Yes  | RFC 3339 UTC with ms precision; `Z` suffix                  |
| `schema_version` | string       | Yes  | `"1"`; additive minor bumps to `"1.N"`                      |
| `event_id`       | string       | Yes  | UUIDv7 (**RECOMMENDED**) or ULID; globally unique           |
| `trace_id`       | string       | Yes  | UUID (v4 or v7); groups one causal chain                    |
| `parent_trace`   | string\|null | Yes  | `event_id` of parent, or `null` for a root                  |
| `span_id`        | string\|null | No   | Optional finer unit within a trace                          |
| `layer`          | enum         | Yes  | `L0`…`L7` \| `Control` \| `Observability`                   |
| `component`      | string       | Yes  | `^[a-z][a-z0-9_.-]*$`, <= 64 chars                           |
| `op`             | string       | Yes  | `^[a-z][a-z0-9_]*$`, <= 48 chars                             |
| `actor`          | object       | Yes  | `{kind: agent\|human\|system\|cron, id: string}`            |
| `level`          | enum         | Yes  | `debug` \| `info` \| `warn` \| `error` \| `critical`        |
| `outcome`        | enum         | Yes  | `success` \| `failure` \| `partial` \| `pending` \| `skipped` |
| `duration_ms`    | integer      | No   | Non-negative; present on timed ops and `trace_end`          |
| `provenance`     | enum         | Yes  | `llm` \| `tool` \| `human` \| `cron` \| `system`            |
| `inputs`         | object       | No   | Small summary; large payloads -> `refs.payload_sha256`       |
| `outputs`        | object       | No   | Small summary; large payloads -> `refs.payload_sha256`       |
| `error`          | object\|null | No   | `{type, message, details}`; present when `outcome=failure`  |
| `tags`           | object       | No   | `string -> string`, low cardinality                          |
| `refs`           | object       | No   | `string -> string` for git / file / content refs             |

#### 3.5.2 Non-negotiable correlation fields

Five fields are **not** negotiable on any minor revision -
removing or retyping any is a **v2** change (§3.7):

1. **`ts`** - anchors temporal ordering.
2. **`event_id`** - unique identity, deduplication, retries.
3. **`trace_id`** - the single join field for causal-chain
   reconstruction across layers.
4. **`layer`** - partitions the stream by ARCHITECTURE-LAYERS.md.
5. **`op`** - separates "what was tried" from "who tried it" and
   "how it went."

Secondary but still required: `actor.kind`, `level`, `outcome`,
`provenance`, `parent_trace` - these sustain the standard views
(logs by severity, metrics by outcome, provenance filters, tree
reconstruction).

### 3.6 Error model

Two orthogonal paths. **Emission errors** (emitter failed to write)
**MUST NOT** propagate (REQ-5); log to stderr with prefix
`[observability-emit-fail]`, bump an in-memory counter, surface via
the emitter's `events_jsonl_writable` health check. **Event-level
errors** (the *observed* op failed) use `outcome="failure"` and
populate `error`:

```json
"error": { "type":"OllamaUnreachable",
           "message":"connection refused on :11434",
           "details": {"retry_count":3,"elapsed_ms":15000} }
```

`type` <= 64 chars; `message` <= 512 chars; large diagnostics go via
`refs.payload_sha256`.

### 3.7 Versioning

Envelope carries `schema_version` (REQ-2). v1 is Appendix B. Adding
an optional field is a minor revision (bump to `1.1`, `1.2`, …);
consumers that don't know the field **MUST** ignore it
(forwards-compatible read). Removing a field, retyping, or
tightening an enum is **v2** and **MUST** be specified in a new RFC
superseding this one; during v1/v2 coexistence, emitters **MAY**
write `"2"` and consumers **MUST** dispatch on the version.
`tags` and `refs` are open; new conventional keys **SHOULD** be
registered in Appendix B.2.

### 3.8 Concurrency & ordering

Intra-process, call order = file order. Cross-process, POSIX atomic
`O_APPEND` guarantees up to `PIPE_BUF` (>= 4096); since lines can
reach 64 KiB (REQ-6), the reference implementation uses a
single-writer buffered handler or advisory `flock` for larger
lines. Tie-breaker on equal `ts` is lexicographic `event_id`
(UUIDv7 is time-ordered, ULID is lexicographic by construction).
Retries reuse the original `event_id` (REQ-13) so consumers dedupe.

### 3.9 Authentication & authorization

Writes are permission-bounded (REQ-10: mode `0640`, owner = runtime
user); any process as that user can emit. Reads are gated by file
permissions - operators use `agentctl` (RFC 0009); external readers
go through a handler adding its own authn/authz (e.g. dashboard).
Cross-host delivery (Discord mirror, Prometheus exporter) uses
credentials configured per RFC 0009.

## 4. Operational considerations

### 4.1 Observability (of the observability plane)

The plane emits its own `layer="Observability"` events: `emit_fail`,
`handler_drop`, `stream_rotated`, `projection_rebuild_start`/`_done`,
`alert_fire`/`_clear`, `component_health`. Canonical meta-alert:
`count(op=handler_drop) > 0 in 1m`.

### 4.2 Configuration

Handler configuration lives in the **Control Plane** (RFC 0009) at
`config/layers/observability.yaml`:

```yaml
apiVersion: agent-os/v1
kind: Observability
metadata: { layer: Observability }
spec:
  stream: { path: data/events.jsonl, max_line_kb: 64 }
  handlers:
    - { type: stdout, level: info }
    - { type: jsonl,  path: data/events.jsonl, rotate: daily, keep_days: 30 }
    - { type: sqlite, path: data/events.db, batch_size: 100, flush_ms: 500 }
    - { type: discord, channel: "#system-alerts", min_level: error,
        throttle: 5m, dedup_key: "{layer}/{op}" }
    - { type: dashboard, endpoint: /api/events }
    - { type: prometheus, port: 9090,
        metric_filter: ["latency_ms", "error_rate", "qps"] }
  redaction:
    deny_keys: [bot_token, api_key, password, cookie, authorization]
    deny_value_patterns:
      - '^xox[baprs]-'                            # Slack
      - '^[A-Za-z0-9_-]{24}\.[A-Za-z0-9_-]{6}\.'  # Discord bot
      - '^sk-[A-Za-z0-9]{20,}'                    # OpenAI
  alerts:
    - { name: l5_verify_failures, throttle: 15m,
        rule:    "count(layer=L5,op=verify,outcome=failure) > 2 in 10m",
        handler: "discord:#incidents" }
```

Every handler **MUST** implement:

```python
class Handler(Protocol):
    def handle(self, event: dict) -> None: ...
    def health(self) -> dict: ...
    def flush(self) -> None: ...   # best-effort
    def close(self) -> None: ...
```

Back-pressure (REQ-8) is each handler's responsibility (buffer,
drop with counter, downgrade). Handlers **MUST NOT** block the
emitter. RFC 0009 specifies the JSON Schema, hot-reload, and
`agentctl apply` flow for the YAML above.

### 4.3 Failure modes

| Failure                          | Behavior                                                          |
|----------------------------------|-------------------------------------------------------------------|
| `events.jsonl` not writable      | `emit_fail` on stderr; drop; emitter health -> `degraded`.         |
| Line exceeds `max_line_kb`       | Truncate `inputs`/`outputs`; hash in `refs.payload_sha256`.       |
| Handler buffer full              | Handler drops; emits `handler_drop` meta-event.                   |
| Handler raises                   | Exception caught & logged; handler `degraded`; stream unaffected. |
| Clock skew                       | Tie-break on `event_id` (§3.8).                                   |
| Partial NDJSON after crash       | Consumers **MUST** skip unterminated trailing line and resume.    |
| Projection corruption            | Handler rebuilds from stream; emits `projection_rebuild_*`.       |

### 4.4 Retention and rotation

`data/events.jsonl` rotates daily at 00:00 UTC into
`data/events.jsonl.YYYY-MM-DD`, retained 30 days by default
(configurable; deleted, not archived). `data/events.db` retains
all time - SQLite handles >= 10⁸ rows easily. On startup, if the
projection is missing or corrupted, the sqlite handler rebuilds by
streaming every retained file in order. Stream = source of truth;
projection = cache.

### 4.5 Performance budgets

Per-emission p99 <= 1 ms for <= 4 KiB payloads (REQ-11); <= 5 ms for
4-64 KiB. Handler fan-out does **not** count toward the emitter
budget. Write throughput target >= 10,000 events/s (NVMe SSD);
a typical early deployment is ~10 events/s. SQLite projection
visibility lag <= 2 s.

## 5. Security considerations

Events are durable and often mirrored off-host; secrets in events
are secrets leaked.

- **Redaction at emitter boundary (MUST).** Every event is run
  through the §4.2 redactor before serialization: recursively over
  `inputs`, `outputs`, `tags`, `refs`, `error.details`; regex scrub
  of `error.message`; deny-list check on `component`, `op`,
  `actor.id`.
- **Deny-list categories (MUST).** Discord bot tokens, Ollama auth
  headers, OpenAI/Anthropic API keys, env vars matching
  `.*(TOKEN|KEY|SECRET|PASSWORD|COOKIE).*`, GitHub PATs.
  Authoritative list is RFC 0009 policy; this RFC mandates it
  exists and is applied.
- **Payload externalization (MUST).** When `inputs`/`outputs` >
  4 KiB, store at `data/blobs/<sha256>` (mode `0640`), replace
  with `{"_hash":"sha256:..."}`; set `refs.payload_sha256`.
- **File permissions (MUST, REQ-10).** `events.jsonl`, rotations,
  `events.db` mode `0640`, owner = runtime user. Line-atomic
  writes (REQ-7) prevent torn lines.
- **Human PII.** Discord mirrors **MUST** be limited to metadata
  (channel, author id, length, <= 140-char preview). Full text
  stays in Discord.
- **Read-side authz.** The dashboard handler (RFC 0008) **MUST**
  authenticate operators before exposing `/api/events`.

## 6. Alternatives considered

**6.1 Full OpenTelemetry (OTLP) from day one.** Rejected for v1:
requires a collector daemon and HTTP/protobuf or gRPC per emitter -
multiplicative surface for no benefit at one-box scale. NDJSON +
`jq` wins at 3 a.m. The envelope is **deliberately OTel-adjacent**
(`trace_id`, `span_id`, `duration_ms`, span lifecycle) so a future
OTel exporter handler can translate without re-instrumenting
emitters.

**6.2 Structured syslog (RFC 5424).** Rejected - payload structure
is thin (we'd build NDJSON on top); tool ecosystem is
platform-specific; implementations SHOULD support ordinary Linux and
macOS development environments.

**6.3 Pure SQLite (no NDJSON stream).** Rejected - loses `tail -f`,
atomic crash-safe append, and trivial torn-write recovery. SQLite
projection is additive, not primary.

**6.4 Message broker (NATS / Redis Streams / Kafka).** Rejected v1
(RFC 0001 §4 "Boring before clever"). When we exceed single-box a
broker-backed handler can be added without invalidating emitters.

**6.5 Event sourcing for L5 genome state.** Deferred - L5 has a
git-backed source of truth. `events.jsonl` is authoritative for
*observations of* L5; `genome/` and `data/scores.db` remain
authoritative for L5's own state.

**6.6 CloudEvents envelope.** Partial adoption by similarity
(`id`<->`event_id`, `type`<->`op`, `time`<->`ts`). Not adopted as wire
format: `source` must be a URI (awkward in-process) and it lacks
first-class `trace_id`, `actor`, `outcome`, `provenance`. A
CloudEvents export is a candidate handler.

## 7. Mapping to reference implementations

| Artifact today                                  | Role              | Post-RFC migration |
|-------------------------------------------------|-------------------|--------------------|
| `data/scores.db` (`generations`, `scores`)       | L5 metrics store  | Rebuilt as SQLite projection over `op ∈ {score, verify, commit}`. Legacy tables kept for read-path compatibility. |
| `coordination/channels/evolution/CHANGELOG.md`   | L5 audit log      | Continues as human-facing Markdown view, **generated** by a handler from `layer=L5` events. |
| `/tmp/agent-os-tick.log`                    | raw tick stdout   | Replaced by `layer=L4, component=tick` events; file deleted once the tick script emits directly. |
| Discord `#town-square`, `#agent-activity`, `#system-alerts`, `#incidents` | human delivery | Become `type: discord` handlers filtered by `layer`/`level`/`op`. |
| `infrastructure/dashboard/server.py` (planned)   | dashboard UI      | Reads `data/events.db` projection and tails `events.jsonl`. |
| `infrastructure/scripts/tick.sh`                 | cron heartbeat    | Emits `layer=L4, op=tick_start/tick_done` with `duration_ms`. |
| `infrastructure/scripts/ollama-lock.sh`          | concurrency ctrl  | Emits `layer=L1, op=lock_acquire/lock_release`. |
| `agents/researcher/tools/*.sh`                   | L2 capability ops | Emit `layer=L2, op=<tool>` with `inputs`, `outputs`, `duration_ms`. |
| `infrastructure/scripts/chat-monitor.sh`      | L7 ingress        | Emits `layer=L7, op=chat_message_in` with redacted content per §5. |

**Migration (non-destructive, revertable per phase):**

1. **Phase 0 - land library.** Ship `lib/observability.{py,sh}`;
   no call sites changed.
2. **Phase 1 - parallel emission.** Existing writes keep flowing
   and events are emitted; divergence is a bug.
3. **Phase 2 - flip readers.** Dashboard and Discord mirror become
   handlers; `post.sh`/`mirror.sh` deprecated.
4. **Phase 3 - legacy stores as projections.** Sqlite handler
   regenerates `scores.db` from the stream; direct writes removed.
5. **Phase 4 - retire legacy surfaces.** `/tmp/*.log` removed;
   `scores.db` read-only; Discord posts only via handler.

At every phase `data/events.jsonl` is source of truth; legacy
stores exist for read-path compatibility or rollback.

## 8. Reference implementation

None yet - this RFC is `Draft`. Target layout: `lib/observability/`
(Python `emit`/`query`/`tail`/`metric`/`trace`/`health`);
`lib/observability/handlers/` (`stdout`, `jsonl`, `sqlite`,
`discord`, `dashboard`, `prometheus`); `lib/observability.sh` (bash
wrapper); `config/layers/observability.yaml` (defaults);
`config/schemas/observability-event.schema.json` (copy of Appendix
B); `tests/observability/` (MUST-conformance tests for §2).
Budget: <= 600 LOC Python + <= 150 LOC shell + <= 300 LOC tests.

## 9. Open questions

1. **UUIDv7 library.** CPython 3.13 ships no UUIDv7; pin
   `uuid-utils` or vendor ~20 lines.
2. **Blob store retention.** Deferred to RFC 0009 (14 vs 30 days
   pending payload-size telemetry).
3. **Backpressure to emitters.** Should `event.emit` return
   `{overloaded:true}` on metric overload? Likely yes for metrics,
   no for events.
4. **OTel semantic mapping.** `actor.kind="human"` has no clean
   OTel equivalent - resource attr, separate span, or drop?
5. **Schema registry location.** Conventional `tags.*`/`refs.*`
   here (B.2) or a dedicated registry RFC? Current lean: here,
   cadence tied to minor bumps.
6. **Regulatory retention > 30 days.** Knob exists; no normative
   minimum in v1.
7. **Cross-host v2 broker.** NATS JetStream vs Redis Streams vs
   Kafka - deferred.
8. **Query DSL evolution.** v1 ships dict + `jq:`/`sql:` raw
   escapes; typed DSL warranted once usage data exists.
9. **Privacy budget.** Per-human-actor per-day event caps - out of
   v1 scope.

## 10. References

- IETF RFC 2119/8174 (keywords via RFC 0000); RFC 8259 (JSON); RFC
  3339 (timestamps).
- [NDJSON spec](https://github.com/ndjson/ndjson-spec);
  [ULID](https://github.com/ulid/spec);
  [UUIDv7 draft](https://www.ietf.org/archive/id/draft-peabody-dispatch-new-uuid-format-04.html).
- [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/);
  [CloudEvents 1.0](https://github.com/cloudevents/spec) (§6.6).
- Agent-OS RFC 0000 (process), RFC 0001 (design principles, row
  0010), RFC 0009 (control plane / handler config), RFC 0012
  (message envelope, §1.5); `docs/ARCHITECTURE-LAYERS.md` §3a.2.

## Appendix A - Worked examples

Each example is one complete NDJSON line (pretty-printed here).
A.3 is the trace root; A.2 and A.1 chain via `parent_trace`. A.1
externalizes prompt/completion bodies - only hashes and token
counts travel inline.

### A.1 - L1 `infer` (Ollama synthesis call)

```json
{ "ts": "2026-04-24T20:00:00.120Z", "schema_version": "1",
  "event_id":     "018f5d83-6b88-7a2e-9f10-2a9d4c8e3b12",
  "trace_id":     "018f5d83-6b88-7a2e-9f10-2a9d4c8e3b10",
  "parent_trace": "018f5d83-6b88-7a2e-9f10-2a9d4c8e3b11",
  "span_id": null, "layer": "L1", "component": "substrate.ollama",
  "op": "infer", "actor": {"kind":"system","id":"ollama-adapter"},
  "level": "info", "outcome": "success", "duration_ms": 4812,
  "provenance": "llm",
  "inputs":  {"model":"gemma4:31b","prompt_sha256":"sha256:9b7d1e4f...",
              "prompt_tokens":1823,"temperature":0.7,"top_p":0.9},
  "outputs": {"completion_tokens":742,"finish_reason":"stop",
              "completion_sha256":"sha256:3a2c0e11..."},
  "error": null,
  "tags": {"campaign":"daily-briefing","model":"gemma4:31b",
           "route_class":"synthesis"},
  "refs": {"payload_sha256":"sha256:9b7d1e4f..."} }
```

### A.2 - L3 `agent_invoke` (Researcher agent run)

```json
{ "ts": "2026-04-24T20:00:00.110Z", "schema_version": "1",
  "event_id":     "018f5d83-6b88-7a2e-9f10-2a9d4c8e3b11",
  "trace_id":     "018f5d83-6b88-7a2e-9f10-2a9d4c8e3b10",
  "parent_trace": "018f5d83-6b88-7a2e-9f10-2a9d4c8e3b0f",
  "span_id": null, "layer": "L3", "component": "researcher",
  "op": "agent_invoke", "actor": {"kind":"agent","id":"researcher"},
  "level": "info", "outcome": "success", "duration_ms": 38245,
  "provenance": "llm",
  "inputs":  {"task":"daily ai research digest",
              "inbox_items":7,"context_kb":42},
  "outputs": {"conclusions_written":3,"tokens_used":2565,
              "conclusions_path":"campaigns/daily-briefing/conclusions/2026-04-24/"},
  "error": null,
  "tags": {"campaign":"daily-briefing","role":"producer"},
  "refs": {"dropbox_in":"coordination/dropbox/researcher/tasks/t-2026-04-24-0200.md",
           "dropbox_out":"coordination/dropbox/researcher/out/t-2026-04-24-0200.md"} }
```

### A.3 - L4 `dispatch` (Conductor routing; root of the trace)

```json
{ "ts": "2026-04-24T20:00:00.100Z", "schema_version": "1",
  "event_id":     "018f5d83-6b88-7a2e-9f10-2a9d4c8e3b0f",
  "trace_id":     "018f5d83-6b88-7a2e-9f10-2a9d4c8e3b10",
  "parent_trace": null, "span_id": null, "layer": "L4",
  "component": "orchestrator.dispatch", "op": "dispatch",
  "actor": {"kind":"cron","id":"tick-2026-04-24T20:00Z"},
  "level": "info", "outcome": "success", "duration_ms": 14,
  "provenance": "cron",
  "inputs":  {"campaign":"daily-briefing","target":"researcher",
              "schedule":"0 */2 * * *"},
  "outputs": {"task_id":"t-2026-04-24-0200",
              "dropbox":"coordination/dropbox/researcher/tasks/t-2026-04-24-0200.md"},
  "error": null, "tags": {"campaign":"daily-briefing"}, "refs": {} }
```

### A.4 - L5 `verify` (Genome verifying a generation)

```json
{ "ts": "2026-04-24T20:03:22.455Z", "schema_version": "1",
  "event_id":     "018f5d84-1a22-7f91-bc03-d7a5918e0402",
  "trace_id":     "018f5d84-1a22-7f91-bc03-d7a5918e0400",
  "parent_trace": "018f5d84-1a22-7f91-bc03-d7a5918e0401",
  "span_id": null, "layer": "L5", "component": "cortex.verify",
  "op": "verify", "actor": {"kind":"agent","id":"cortex"},
  "level": "info", "outcome": "success", "duration_ms": 142000,
  "provenance": "llm",
  "inputs":  {"branch":"gen/028/router-extraction",
              "proposal_path":"genome/proposals/028.md",
              "test_plan":["unit","integration","smoke"]},
  "outputs": {"tests_passed":true,"generation":28,"score":0.84,
              "score_breakdown":{"relevance":0.88,"accuracy":0.82,
                                 "novelty":0.81}},
  "error": null,
  "tags": {"campaign":"daily-briefing","model":"gemma4:31b","rubric_v":"2"},
  "refs": {"commit":"abc1234","branch":"gen/028/router-extraction",
           "changelog_line":"coordination/channels/evolution/CHANGELOG.md#L128"} }
```

### A.5 - Health check emission (`component_health`)

Carries the entire health JSON inside `outputs` so consumers can
reconstruct state without a second call. `outcome` maps status per
§3.4.5 (`degraded -> partial`, `warn` level).

```json
{ "ts": "2026-04-24T20:00:30.000Z", "schema_version": "1",
  "event_id":     "018f5d83-7c11-7001-9a20-6c4f8e912d77",
  "trace_id":     "018f5d83-7c11-7001-9a20-6c4f8e912d77",
  "parent_trace": null, "span_id": null, "layer": "L1",
  "component": "substrate.ollama", "op": "component_health",
  "actor": {"kind":"system","id":"ollama-adapter"},
  "level": "warn", "outcome": "partial", "duration_ms": 12,
  "provenance": "system", "inputs": {},
  "outputs": { "status":"degraded",
    "message":"GPU VRAM 15.2/16 GB - tight",
    "checks":[
      {"name":"ollama_reachable","ok":true, "detail":"200 OK 12ms"},
      {"name":"disk_space",      "ok":true, "detail":"45 GB free"},
      {"name":"gpu_vram",        "ok":false,"detail":"15.2/16 GB"}],
    "last_ok":"2026-04-24T19:50:00.000Z","last_fail":null },
  "error": null, "tags": {"hostname":"wsl2-primary"}, "refs": {} }
```

## Appendix B - JSON Schema for the envelope

Normative interop contract. Canonical path:
`config/schemas/observability-event.schema.json`.

```json
{ "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id":     "https://agent-os/schemas/observability-event/1",
  "title":   "Agent-OS Observability Event Envelope",
  "type":    "object", "additionalProperties": false,
  "required": ["ts","schema_version","event_id","trace_id",
               "parent_trace","layer","component","op","actor",
               "level","outcome","provenance"],
  "$defs": {
    "uuid": { "type":"string", "pattern":
      "^[0-9a-f]{8}-[0-9a-f]{4}-[47][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$" },
    "ulid": { "type":"string", "pattern":"^[0-9A-HJKMNP-TV-Z]{26}$" },
    "uid":  { "oneOf":[{"$ref":"#/$defs/uuid"},{"$ref":"#/$defs/ulid"}] }
  },
  "properties": {
    "ts": { "type":"string",
            "pattern":"^\\d{4}-\\d{2}-\\d{2}T\\d{2}:\\d{2}:\\d{2}\\.\\d{3}Z$" },
    "schema_version": { "type":"string", "pattern":"^1(\\.[0-9]+)?$" },
    "event_id":     { "$ref":"#/$defs/uid" },
    "trace_id":     { "$ref":"#/$defs/uuid" },
    "parent_trace": { "oneOf":[{"type":"null"},{"$ref":"#/$defs/uid"}] },
    "span_id":      { "oneOf":[{"type":"null"},
                               {"type":"string","minLength":8,"maxLength":64}] },
    "layer":     { "type":"string",
                   "enum":["L0","L1","L2","L3","L4","L5","L6","L7",
                           "Control","Observability"] },
    "component": { "type":"string","minLength":1,"maxLength":64,
                   "pattern":"^[a-z][a-z0-9_.-]*$" },
    "op":        { "type":"string","minLength":1,"maxLength":48,
                   "pattern":"^[a-z][a-z0-9_]*$" },
    "actor": { "type":"object", "required":["kind","id"],
               "additionalProperties": false,
               "properties": {
                 "kind": { "type":"string",
                           "enum":["agent","human","system","cron"] },
                 "id":   { "type":"string","minLength":1,"maxLength":128 } } },
    "level":       { "type":"string",
                     "enum":["debug","info","warn","error","critical"] },
    "outcome":     { "type":"string",
                     "enum":["success","failure","partial","pending","skipped"] },
    "duration_ms": { "oneOf":[{"type":"null"},
                              {"type":"integer","minimum":0}] },
    "provenance":  { "type":"string",
                     "enum":["llm","tool","human","cron","system"] },
    "inputs":  { "type":"object","additionalProperties":true },
    "outputs": { "type":"object","additionalProperties":true },
    "error":   { "oneOf":[{"type":"null"},
      { "type":"object", "required":["type","message"],
        "additionalProperties": false,
        "properties": {
          "type":    { "type":"string","minLength":1,"maxLength":64 },
          "message": { "type":"string","maxLength":512 },
          "details": { "type":"object","additionalProperties":true } } }] },
    "tags": { "type":"object", "additionalProperties": false,
      "patternProperties": {
        "^[a-z][a-z0-9_]*$": { "type":"string","maxLength":128 } } },
    "refs": { "type":"object", "additionalProperties": false,
      "patternProperties": {
        "^[a-z][a-z0-9_]*$": { "type":"string","maxLength":256 } } }
  },
  "allOf": [
    { "if":   { "properties":{"outcome":{"const":"failure"}},
                "required":["outcome"] },
      "then": { "required":["error"],
                "properties":{"error":{"type":"object"}} } }
  ] }
```

### B.1 - Conventional `op` values (non-exhaustive; grown via minor bumps)

| `layer`        | `op`                                                                             |
|----------------|----------------------------------------------------------------------------------|
| L0             | `compute_probe`                                                                  |
| L1             | `infer`, `embed`, `tokenize`, `model_load`, `lock_acquire`, `lock_release`        |
| L2             | `tool_invoke`                                                                    |
| L3             | `agent_invoke`, `agent_state_read`, `agent_state_write`                          |
| L4             | `dispatch`, `schedule`, `pipe`, `barrier`, `gate`, `fan_out`, `fan_in`, `tick_start`, `tick_done` |
| L5             | `evaluate`, `hypothesize`, `implement`, `verify`, `commit`, `revert`, `score`    |
| L6             | `campaign_activate`, `campaign_deactivate`, `campaign_dispatch`, `campaign_conclude` |
| L7             | `discord_message_out`, `chat_message_in`, `dashboard_query`, `cli_command`     |
| Control        | `config_get`, `config_set`, `config_apply`, `config_reload`, `layer_scale`        |
| Observability  | `emit_fail`, `handler_drop`, `stream_rotated`, `projection_rebuild_start`, `projection_rebuild_done`, `alert_fire`, `alert_clear`, `component_health`, `trace_start`, `trace_end`, `metric_incr`, `metric_gauge`, `metric_observe` |

### B.2 - Conventional `tags` / `refs` keys

| Key                    | Scope  | Meaning                                 |
|------------------------|--------|-----------------------------------------|
| `tags.campaign`        | L3-L7  | Campaign slug                           |
| `tags.model`           | L1, L3 | Model identifier actually used          |
| `tags.route_class`     | L1     | Router class (scoring / synthesis / …)  |
| `tags.role`            | L3     | Agent archetype                         |
| `tags.rubric_v`        | L5     | Scoring rubric schema version           |
| `tags.hostname`        | any    | Physical host                           |
| `refs.commit`          | L5, L6 | Git commit sha                          |
| `refs.branch`          | L5     | Git branch name                         |
| `refs.payload_sha256`  | any    | Hash when payload externalized          |
| `refs.dropbox_in`      | L3, L4 | Inbound message file path               |
| `refs.dropbox_out`     | L3, L4 | Outbound message file path              |
| `refs.changelog_line`  | L5     | Pointer into evolution CHANGELOG        |

## Appendix C - Changelog

| Date       | Change                                                                      |
|------------|-----------------------------------------------------------------------------|
| 2026-04-24 | Initial draft. Envelope v1, JSON Schema, five worked examples, migration plan. |

---

## Answers to RFC 0000 §6 questions

1. **Transport?** Append-only NDJSON file (`data/events.jsonl`) +
   optional SQLite projection; cross-host delivery is a handler
   (§3.1).
2. **Encoding?** NDJSON (UTF-8, `\n`-terminated); RFC 8259 JSON per
   line (§3.2).
3. **RPC shape?** Pub/sub on an append-only log; fire-and-forget
   emission; N:M fan-out via handlers; `event.tail` streaming
   subscription (§3.3-3.4).
4. **Operations?** `event.emit/query/tail`,
   `metric.incr/gauge/observe`, `trace.start/child/end`,
   `health()`, `alert.register` - see §3.4.
5. **Schema?** 18-field envelope in §3.5; formal JSON Schema in
   Appendix B.
6. **Versioning?** `schema_version`; additive -> `1.N`
   (forwards-compatible); remove/retype/enum-tighten -> v2 in a new
   RFC (§3.7).
7. **Failed call?** Emission **MUST NOT** throw (REQ-5); stderr
   `[observability-emit-fail]`; surfaced via emitter's own
   `health()`. Observed-op failures use `outcome="failure"` +
   `error` (§3.6).
8. **Events emitted?** Meta-events with `layer="Observability"`:
   `emit_fail`, `handler_drop`, `stream_rotated`,
   `projection_rebuild_*`, `alert_fire/clear`, `component_health`,
   `trace_start/end`, `metric_*` (§4.1, Appendix B.1).
9. **Health probe?** Each handler and long-running component
   implements `health()` (§3.4.5); `agentctl status` (RFC 0009)
   aggregates; every daemon adds `events_jsonl_writable`.

*End of RFC 0010.*
