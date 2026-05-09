# RFC 0002 - Substrate Inference API

| Field         | Value                                       |
|---------------|---------------------------------------------|
| Number        | 0002                                        |
| Title         | Substrate Inference API                     |
| Status        | Draft                                       |
| Type          | Standards Track                             |
| Layer / Plane | L1 (Substrate)                              |
| Author        | Agent-OS maintainers                        |
| Created       | 2026-04-24                                  |
| Updated       | 2026-04-24                                  |
| Supersedes    | -                                           |
| Superseded-by | -                                           |
| Requires      | RFC 0000, RFC 0001, RFC 0010, RFC 0012      |
| Companion     | `../ARCHITECTURE-LAYERS.md` §3 L1           |

## Abstract

This RFC specifies the L1 Substrate inference interface - the contract
by which every caller in Agent-OS (L2 tools, L3 agents, L5 genome)
obtains a completion, an embedding, a tokenisation, or a model roster
from whatever inference runtime is configured below. It defines a
task-class **Model Router** as a first-class sub-layer, adopts the
OpenAI-compatible HTTP/1.1 + JSON request-response plus SSE-streaming
surface as the wire format, and standardises the concurrency, error,
versioning, and telemetry envelopes every conforming implementation
**MUST** honour. It replaces today's implicit "curl `localhost:11434`
with a hardcoded model behind a global `flock`" convention with a single
contract that Ollama, vLLM, llama.cpp, OpenAI, and Anthropic adapters
can all satisfy unchanged above the line.

## Status of this memo

This is a **Standards Track** RFC in `Draft`; it has not entered
last-call. It is the first interface RFC downstream of RFC 0001 and
is expected to drive the most-cited contract in the corpus.
Reviewers **SHOULD** pay particular attention to the router schema
(§3.5), the error envelope (§3.6), and the `acquire` / `release`
fairness rules (§3.8).

## 1. Introduction

### 1.1 Motivation

A reference deployment today treats inference as a curl call. `gemma4:31b` is
hardcoded in ~a dozen shell scripts, a global `flock` at
`/tmp/agent-os-ollama.lock` serialises every GPU request, and the
ad-hoc JSON parser in `infrastructure/scripts/ollama-response.sh`
applies four heuristic fallbacks to recover structured output from a
free-form field. That worked for one model on one GPU but blocks every
next step: swapping runtime (Ollama -> vLLM) touches every script;
adding a cheaper model for scoring touches every script; concurrency
is all-or-nothing; observability ends at `.log` files because there is
no shared boundary at which to emit "one inference happened";
timeouts, retries, and OOM detection are reinvented per caller.

The fix is a stable L1 contract. Everything above L1 calls `infer`,
`embed`, `tokenize`, `acquire`, `release`, `list_models`, `health`.
Anything below L1 is pluggable.

### 1.2 Scope

The seven core operations; the task-class Model Router; the wire
format (HTTP/1.1 + JSON unary, SSE streaming); the typed error
envelope; capability-negotiated versioning; the `acquire` / `release`
lease protocol; security limits; the observability event per call;
the YAML config schema for `config/layers/L1-substrate.yaml`; the
migration path from existing reference-stack code.

### 1.3 Non-goals

**Which model** is best for a task (deployment concern);
**fine-tuning, LoRA, weight storage** (below the API);
**prompt engineering** (L3 concern - L1 accepts opaque prompts);
**multi-modal inputs** (images/audio/video - deferred, §9);
**tool-use / function-calling schemas** (L2 per RFC 0003);
**agent-level retry loops** (L3 / L5).

### 1.4 Terminology

Uses RFC 2119 keywords per RFC 0000 §1.3. Additionally: **backend**
(a concrete inference runtime - Ollama, vLLM, OpenAI, …);
**task class** (symbolic label - `scoring`, `synthesis`, `code_gen`,
`embedding`, `classification` - that the router maps to a concrete
model + params); **model** (concrete identifier known to a backend,
e.g. `gemma4:31b`); **completion** (structured result of `infer`);
**chunk** (one SSE event from `infer_stream`); **lease** (value from
`acquire`, surrendered to `release`); **router** (L1 sub-layer that
resolves `(task_class, params) -> (model, merged_params, backend)`);
**capability** (named feature like `streaming`, `reasoning`,
`json_mode` that a model MAY advertise via `list_models`).

## 2. Requirements

- **REQ-1 (MUST):** Conforming servers **MUST** accept requests
  encoded as `application/json` over HTTP/1.1 on the operations in §3.4.
- **REQ-2 (MUST):** Conforming servers **MUST** expose `infer_stream`
  using Server-Sent Events (`text/event-stream`) per the W3C spec.
- **REQ-3 (MUST):** Conforming servers **MUST** accept a task-class
  label and resolve it via the router in §3.5; clients supplying
  `model` directly **MAY** bypass the router (§3.5.3).
- **REQ-4 (MUST):** Conforming servers **MUST** return errors using
  the typed envelope in §3.6.
- **REQ-5 (MUST):** Conforming servers **MUST** version their public
  surface at `/v1/…` and **MUST NOT** make breaking changes within a
  major version; new optional parameters **SHOULD** be added via the
  capability-negotiation rules in §3.7.
- **REQ-6 (MUST):** Conforming servers **MUST** implement
  `acquire` / `release` leases per §3.8, including a per-lease timeout
  and FIFO fairness by default.
- **REQ-7 (MUST):** Conforming servers **MUST** expose `list_models`
  and `health` per §3.4.6 and §3.4.7.
- **REQ-8 (MUST):** Conforming servers **MUST** emit one Observability
  event per inference call per RFC 0010 on the RFC 0012 envelope.
- **REQ-9 (MUST):** Conforming servers **MUST** enforce the size and
  rate limits in §5 as hard cutoffs, returning a typed error.
- **REQ-10 (SHOULD):** Conforming servers **SHOULD** mirror the
  OpenAI-compatible routes (`/v1/chat/completions`, `/v1/embeddings`)
  alongside the native routes, letting existing OpenAI SDKs target the
  substrate unchanged.
- **REQ-11 (SHOULD):** Conforming servers **SHOULD** support
  `tokenize` / `detokenize`; implementations that cannot (e.g. hosted
  providers without an exposed tokeniser) **MUST** return
  `unsupported_operation` rather than synthesising a guess.
- **REQ-12 (MAY):** Conforming servers **MAY** support batched
  embeddings (`text: string[]`) and batched inference via streaming.

## 3. Design

### 3.1 Transport

**HTTP/1.1** for unary request-response. **HTTP/1.1 with Server-Sent
Events** (`Content-Type: text/event-stream`) for token streaming. RFC
0001 §8 row 0002 sets this as the default; the five decision axes
resolve the same way here:

| Axis | Answer | Consequence |
|------|--------|-------------|
| Locality | same-host (Ollama, vLLM) **or** cross-org (OpenAI, Anthropic) | HTTP spans both |
| Cardinality | 1:1 (unary) or 1:N (stream) | HTTP unary + SSE |
| Volume | Low QPS, GPU-bound | JSON latency negligible; debuggability wins |
| Author | Machine | JSON, not YAML |
| Trust | Local trusted; cross-org semi-trusted | Bearer token header |

TLS is **REQUIRED** for cross-host listeners, **OPTIONAL** for
same-host loopback. A same-host adapter **MAY** expose a Unix domain
socket as a non-normative convenience; wire format remains HTTP/1.1.

### 3.2 Encoding

**JSON** (RFC 8259) for all request bodies, unary responses, and SSE
`data:` lines. Reasons: every runtime already speaks it; debuggable
with `curl | jq`; lossless for the shapes exchanged (no binary
tensors); matches the RFC 0001 master table. Protobuf / MessagePack
**MUST NOT** be adopted at this layer without meeting the RFC 0001 §9
override criteria - see §6.2.

### 3.3 RPC shape

Two shapes, per RFC 0001 §7:

1. **Request/response** for `infer`, `embed`, `tokenize`, `detokenize`,
   `acquire`, `release`, `list_models`, `health`.
2. **Streaming response (SSE)** for `infer_stream` only.

`infer` and `infer_stream` are not idempotent at the model level
(sampling is stochastic); an optional `request_id` field enables
dedup at any backend cache. `acquire` is not idempotent. `release` is.

### 3.4 Operations

All routes rooted at `/v1/`. Request body is `application/json`;
response body is `application/json` except `infer_stream`.

#### 3.4.1 `infer` - synchronous completion

`POST /v1/infer`. Request fields: `task_class` (**REQUIRED** unless
`model` is set); `prompt` (string); `model` (optional override);
`params` (object - `temperature`, `top_p`, `max_tokens`,
`repeat_penalty`, `stop`, `seed`; caller fields override the router's
defaults per-field); `metadata` (`caller`, `trace_id`, `parent_id`).

Response: `id`, `model`, `task_class`, `text`, `finish_reason`,
`usage: {prompt_tokens, completion_tokens, total_tokens}`, `backend`,
`duration_ms`. `finish_reason` ∈ { `stop`, `length`, `content_filter`,
`error` }.

```json
// request
{ "task_class": "synthesis", "prompt": "...",
  "params": { "temperature": 0.7, "top_p": 0.9, "max_tokens": 1024 },
  "metadata": { "caller": "agents/researcher", "trace_id": "01HX…" } }
// response
{ "id": "cmpl-01HX…", "model": "gemma4:31b", "task_class": "synthesis",
  "text": "• …", "finish_reason": "stop",
  "usage": { "prompt_tokens": 873, "completion_tokens": 142,
             "total_tokens": 1015 },
  "backend": "ollama@localhost:11434", "duration_ms": 3182 }
```

#### 3.4.2 `infer_stream` - streaming completion

`POST /v1/infer/stream` with `Accept: text/event-stream`. Request body
identical to §3.4.1. Each SSE event is a single-line JSON object on
`data:`. The stream **MUST** terminate with a sentinel `data: [DONE]`
(mirroring the OpenAI convention). The final data chunk before
`[DONE]` **MUST** carry `finish_reason` and `usage`:

```
data: {"delta":"• Agent-OS ","finish_reason":null}
data: {"delta":"separates what ","finish_reason":null}
data: {"delta":"","finish_reason":"stop","usage":{...},"id":"cmpl-…"}
data: [DONE]
```

#### 3.4.3 `embed` - embedding vectors

`POST /v1/embed`. `input` **MAY** be a string or `string[]`; the
router maps `task_class: embedding` to the configured embedding model.
Response: `{ model, dimension, vectors: [[...]], usage }`.

#### 3.4.4 `tokenize` and `detokenize`

```
POST /v1/tokenize    { "model": "gemma4:31b", "text": "Hello, world." }
POST /v1/detokenize  { "model": "gemma4:31b", "tokens": [12, 3456, ...] }
```

Responses mirror requests with the other field populated. **REQUIRED**
where supported; **MUST** return `unsupported_operation` otherwise
(REQ-11).

#### 3.4.5 `acquire` / `release` - concurrency control

```
POST /v1/acquire  { "resource": "gpu:0", "timeout_s": 600,
                    "caller": "agents/researcher" }
             -> { "lease": "lease-01HX…", "resource": "gpu:0",
                 "expires_at": "2026-04-24T20:10:00Z" }
POST /v1/release  { "lease": "lease-01HX…" }    -> 204
```

Full semantics in §3.8.

#### 3.4.6 `list_models`

`GET /v1/models` -> `{ "models": [ModelMetadata] }`. Each entry:
`id`, `backend`, `context_window`, `max_output`, `capabilities[]`
(e.g. `streaming`, `json_mode`, `embedding`, `reasoning`),
`embedding: bool`, `dimension` (for embedding models), `modality[]`,
`status` ∈ { `ready`, `loading`, `failed`, `unavailable` }.

#### 3.4.7 `health` - readiness probe

`GET /v1/health` returns the standard Agent-OS health envelope
(RFC 0000 §6 req 9; ARCHITECTURE-LAYERS.md §3a.2): `status` ∈
{ `ready`, `degraded`, `failing`, `paused` }; `message`; `checks[]`
of `{name, ok, detail}` at minimum probing `backend_<name>`,
`router_config`, `gpu_vram`, `lease_queue`; `last_ok`; `last_fail`.

### 3.5 Data model - the Model Router

The Model Router is the single biggest addition this RFC makes.
ARCHITECTURE-LAYERS.md §3 L1 and §7 flag the absence of a router as
the **top architectural debt** in early stacks.

#### 3.5.1 Internal architecture

```
 caller --POST /v1/infer {task_class, prompt}-->  L1 Substrate
                                                      |
        +---------------------------------------------+
        v
   +------------+   +------------+   +----------------+   +------------+
   |  Router    |-->|  Lease     |-->| Backend        |-->|  Event     |
   | (table +   |   | manager    |   | adapter        |   | emitter ->  |
   |  fallback) |   | acq/rel    |   | Ollama|vLLM|…  |   | RFC 0010   |
   +------------+   +------------+   +----------------+   +------------+
```

#### 3.5.2 Per-class fields

Every row in the table **MUST** specify:

| Field            | Type       | Req'd | Meaning |
|------------------|------------|-------|---------|
| `model`          | string     | yes   | Primary model id |
| `temperature`    | float 0-2  | yes   | Sampling temperature |
| `top_p`          | float 0-1  | no    | Nucleus sampling |
| `max_tokens`     | int        | yes   | Output cap |
| `repeat_penalty` | float      | no    | Repetition penalty |
| `fallback`       | string     | yes   | Model used if primary unavailable / context-overflow |
| `backend`        | string     | no    | Pin to a named backend |
| `timeout_s`      | int        | no    | Per-call timeout |

Canonical table is shown in full in §4.2 with the rest of the
configuration.

#### 3.5.3 Capability-negotiation algorithm

Given `(task_class, prompt, caller_params)`:

```
1. row := router_table[task_class]          # else -> model_not_found
2. params := merge(row, caller_params)      # caller wins per-field
3. model := row.model
4. if not backend.has_model(model):
     model := row.fallback
     if not backend.has_model(model): -> backend_unavailable
5. needed := tokenize(prompt) + params.max_tokens + safety_margin
6. if needed > model.context_window:
     model := row.fallback
     if needed > fallback.context_window: -> context_window_exceeded
7. resolved := (model, params, pick_backend(model))
8. emit event "substrate.route"
9. return resolved
```

The algorithm is **deterministic** for (task_class, prompt length,
backend health). A caller **MAY** pin a model by setting `model` in
the request; steps 1-4 are skipped and the router acts only as a
context-window guard.

#### 3.5.4 Fallback semantics

Fallback is **single-hop**. If the primary fails steps 4-6, the
fallback is tried exactly once. The router **MUST NOT** recurse into a
fallback's fallback. That keeps the routing DAG shallow and debuggable.

### 3.6 Error model

All errors use a typed envelope `{"error": {type, message, retryable,
details}}`. HTTP status codes are advisory; `error.type` is
authoritative. Example:

```json
{ "error": {
    "type":      "context_window_exceeded",
    "message":   "Prompt 65432 tok > gemma4:31b window 32768 (+4096 reserve).",
    "retryable": false,
    "details":   { "model": "gemma4:31b", "context_window": 32768,
                   "prompt_tokens": 65432, "reserved_output": 4096 } } }
```

Normative error types (closed set; implementations **MUST NOT** invent
new types without an amending RFC):

| `error.type`              | HTTP | Retryable | Meaning |
|---------------------------|------|-----------|---------|
| `model_not_found`         | 404  | no        | Task class / model not in router or roster |
| `context_window_exceeded` | 400  | no        | Prompt + reserve > window; fallback also failed |
| `invalid_parameters`      | 400  | no        | Out-of-range sampling, malformed JSON, missing field |
| `rate_limited`            | 429  | yes       | Backend or caller-allowlist QPS cap |
| `backend_unavailable`     | 503  | yes       | Backend down, unreachable, OOM, loading |
| `timeout`                 | 504  | yes       | Per-call timeout or lease acquire timeout |
| `unsupported_operation`   | 501  | no        | E.g. `tokenize` on hosted-only backend |
| `policy_denied`           | 403  | no        | Caller not allow-listed; size cap tripped |
| `internal_error`          | 500  | maybe     | Otherwise unclassified |

`retryable: true` is a **hint** - "the same request, sent again after
a backoff, MAY succeed." Retry policy lives at L3/L4. `details` is
error-type-specific; it **MUST NOT** leak internal stack traces or
filesystem paths to cross-org callers.

### 3.7 Versioning

The public surface is mounted at `/v1/`. Evolution rules:

1. **Additive changes** (new optional params, new response fields,
   new `capabilities`, new `finish_reason` values documented in
   advance) **MAY** ship under `/v1/` without bump.

2. **Capability negotiation** is the primary extensibility mechanism.
   To opt into a new parameter like `reasoning: true`, a caller
   first calls `GET /v1/models`, checks `capabilities` on the target,
   and sends the parameter only if advertised. The server **MUST**
   ignore unknown parameters silently (open-world) unless the
   parameter is prefixed `strict_`, in which case it **MUST** error
   with `invalid_parameters`.

3. **Breaking changes** (removed fields, changed types, reshuffled
   error codes) require `/v2/`. Old and new **MUST** coexist for at
   least one release cycle; `Deprecation:` and `Sunset:` headers
   (RFC 8594, RFC 9745) **SHOULD** be emitted on routes scheduled for
   removal.

4. Router-YAML schema follows the same rules; renamed / removed
   fields bump `apiVersion:` on the config file.

### 3.8 Concurrency, ordering, idempotency

Ollama on one GPU serialises work. Today's `flock` is correct but
crude - every agent waits for every other agent even for cheap ops
(`tokenize`) or embarrassingly parallelisable ones (vLLM batching).
The L1 API **MUST** expose a lease primitive that today's `flock`
satisfies trivially, that a vLLM continuous-batching implementation
satisfies by making `acquire` nearly free (many concurrent leases),
and whose caller-visible contract is identical across both.

**`acquire` semantics.** `POST /v1/acquire` takes `resource` (opaque;
canonical: `gpu:0`, `cpu-pool`, `remote-openai`), `timeout_s` (default
inherited from `workers.timeout_s`; `0` = non-blocking try), and
`caller`. Returns a `lease` string with TTL equal to
`workers.timeout_s` from grant; leases auto-expire so a crashed caller
does not deadlock. TTL renewal is **NOT** supported in v1 (see §9).
Fairness is FIFO by default. Implementations **MAY** expose a
`priority` hint in a future amendment but **MUST NOT** apply priority
silently. Non-blocking backends (OpenAI HTTP, vLLM with free slots)
**MUST** still return a valid lease - possibly a sentinel
`"lease-noop"` that `release` recognises.

**`release` semantics.** Idempotent - releasing an expired or unknown
lease returns `204`. **MUST NOT** block. Does **NOT** cancel
in-flight inference triggered under the lease; cancellation is done
by closing the connection.

**Implicit (auto-) leases.** `infer` / `infer_stream` / `embed`
calls **MUST** either require an already-held lease (backend
advertises `requires_lease: true` in `list_models`) or acquire+release
internally. v1 **SHOULD** prefer auto-leasing; callers doing their
own batching (L4 `fan_out`) **MAY** acquire once, run many calls,
release once.

**Mapping to future backends:**

| Scenario | How the same API is honoured |
|----------|------------------------------|
| Today - Ollama + `flock` | Router wraps calls in a single `flock` around acquire..release |
| vLLM with N slots | `acquire` grants up to N concurrent leases; past N it blocks |
| Two GPUs | `acquire('gpu:0')` vs `acquire('gpu:1')` route to different daemons |
| OpenAI remote | `acquire` is a token-bucket rate limit, not a mutex |
| llama.cpp multi-slot | Slot = lease; queue bounded by slot count |

### 3.9 Authentication & authorisation

Same-host loopback is trust-equal with the caller (filesystem already
grants that access). For any cross-host or cross-org deployment:
bearer token in `Authorization: Bearer <token>`; token scope ∈
{ `read`, `infer`, `admin` }; per-caller model allow-list (§5);
per-caller rate limit. Tokens are issued out-of-band; rotation and
storage are a Control Plane concern (RFC 0009).

## 4. Operational considerations

### 4.1 Observability

Per REQ-8 and RFC 0010, every call to `infer`, `infer_stream`,
`embed`, `tokenize`, `detokenize` **MUST** emit exactly one event on
completion (success or failure) using the envelope from RFC 0012
plus the RFC 0010 observability fields. Sample event in Appendix A.
`acquire` and `release` **MAY** emit lease-lifecycle events;
**RECOMMENDED** when debugging queue starvation.

Raw prompts and completions **MUST NOT** appear in the event itself.
They **MAY** be written to a content-addressable store and
referenced by hash if retention is enabled - privacy and retention
is an L7 / policy concern.

### 4.2 Configuration

All runtime configuration is sourced from
`config/layers/L1-substrate.yaml` per RFC 0009. JSON Schema at
`config/schemas/L1-substrate.schema.json`:

```yaml
# config/layers/L1-substrate.yaml
apiVersion: agent-os/v1
kind: Substrate
metadata: { layer: L1 }
spec:
  backends:
    - name: ollama
      type: ollama
      endpoint: http://localhost:11434
      models: [gemma4:31b, gemma4:8b, nomic-embed-text, qwen2.5-coder:14b]
    - name: openai
      type: openai
      endpoint: https://api.openai.com/v1
      auth_env: OPENAI_API_KEY
      models: [gpt-4o-mini]

  router:
    scoring:        { model: gemma4:8b,         temperature: 0.1,
                      max_tokens: 1024, fallback: gemma4:31b }
    synthesis:      { model: gemma4:31b,        temperature: 0.7,
                      top_p: 0.9, max_tokens: 4096, repeat_penalty: 1.1,
                      fallback: gpt-4o-mini }
    code_gen:       { model: qwen2.5-coder:14b, temperature: 0.2,
                      max_tokens: 8192, fallback: gemma4:31b }
    embedding:      { model: nomic-embed-text,  temperature: 0.0,
                      max_tokens: 0, fallback: all-minilm }
    classification: { model: gemma4:8b,         temperature: 0.0,
                      max_tokens: 256, fallback: gemma4:31b }

  workers: { count: 1, timeout_s: 600 }
  lock:    { path: /tmp/agent-os-ollama.lock, type: exclusive }

  limits:
    max_prompt_tokens:     32768
    max_output_tokens:     8192
    max_requests_per_min:  120
    max_bytes_per_request: 1048576   # 1 MiB

  allowlists:
    "agents/researcher": [ synthesis, scoring, embedding ]
    "agents/analyst":    [ scoring, classification, embedding ]
    "agents/cortex":     [ synthesis, code_gen, scoring ]
    "agents/herald":     [ synthesis ]
    "*":                 [ health, list_models ]
```

Hot reload: `agentctl apply -f config/layers/L1-substrate.yaml`
(RFC 0009). The router table is atomically swapped; in-flight
requests complete against the old table.

### 4.3 Failure modes

| Condition | Error type / behaviour | Retryable |
|-----------|------------------------|-----------|
| Ollama daemon down or model loading | `backend_unavailable` | yes |
| Prompt > window, fallback also too big | `context_window_exceeded` | no |
| Caller not on allow-list | `policy_denied` | no |
| GPU OOM mid-stream | SSE closes with `backend_unavailable` chunk | yes |
| Lease TTL elapsed while caller still running | auto-released; request continues | - |
| Config reload with invalid YAML | old config remains active; health `degraded` | - |
| Backend returns malformed JSON | wrapped as `internal_error` | maybe |

The substrate **MUST NOT** silently fall through from `ollama` to
`openai` on policy grounds - fallback is only on availability /
context-window criteria (§3.5.4). Cross-provider routing is explicit.

## 5. Security considerations

- **Input validation.** Prompts **MUST** be UTF-8; token arrays
  **MUST** be non-negative integers; NUL bytes rejected with
  `invalid_parameters`.
- **Size caps.** `max_prompt_tokens` (default 32768) enforced by a
  string-length pre-check (defeats tokenisation-bomb inputs) and a
  post-tokenisation exact check; body default 1 MiB;
  `max_output_tokens` silently clamps caller `max_tokens`.
- **Per-caller rate limit and allow-list** (§4.2). Callers **MUST
  NOT** invoke a model or task class outside their allow-list entry;
  unknown callers fall through to `*`.
- **Prompt-injection blast radius.** L1 is content-agnostic and
  **MUST NOT** attempt to sanitise prompt content; injection
  hardening is L3 / L5.
- **Secret redaction.** Bearer tokens, API keys, and `Authorization`
  headers **MUST NOT** appear in emitted events;
  implementations **SHOULD** keep an explicit header redaction list.
- **TLS** required for any non-loopback listener. Per RFC 0001 §12,
  `localhost` HTTP is not a trust boundary - stronger guarantees
  need a Unix socket with filesystem permissions or TLS + bearer.
- **Provenance.** Every event carries `provenance: "llm"`
  (RFC 0012); responses **MAY** include
  `x-agent-os-provenance: llm; model=…; trace_id=…`.

## 6. Alternatives considered

### 6.1 Pure library linkage (llama.cpp as a `.so`)

Link `libllama.cpp` into every caller; `infer()` becomes a C call.
Ties every caller to the llama.cpp ABI; swapping runtime relinks
everything. Cannot expose the same surface to cross-org backends
(OpenAI is not a library). Violates RFC 0001 principle 2
(`ltrace` is worse than `curl | jq`) and principle 7 (local-first,
network-optional - this is local-only). **Rejected as the default.**
An adapter **MAY** implement the L1 API as a thin HTTP shim in
front of a linked llama.cpp - a backend choice, not an API choice.

### 6.2 gRPC + Protobuf

Define `.proto` files, generate stubs, run over HTTP/2. RFC 0001 §9
sets four criteria for overriding the HTTP/JSON default; none are
met: no measured throughput pressure, no polyglot hot path (L2-L5
is shell + bash + python), no operator constraint. Every caller
needs generated stubs; today every caller is a shell script. Not
how OpenAI, Anthropic, or Ollama expose themselves - an L1 in gRPC
needs a gRPC<->HTTP gateway in front of every external provider.
Debuggability regression: no `curl`, no `jq`, no `tail | grep`.
**Rejected as the default.** Reserved as an override if profiling
ever shows JSON per-chunk in `infer_stream` exceeding ~10% of wall
time - a 2027-or-later question.

### 6.3 Pin forever to a single model

Hardcode `gemma4:31b` everywhere, as today. Empirically false:
`gemma4:31b` is overkill for classification / scoring, underkill for
code generation (weaker than `qwen2.5-coder:14b`), and the wrong
type for embeddings. ARCHITECTURE-LAYERS.md §7 names the absent
router as the #1 architectural debt; hosted providers and local
runtimes have no common model id, so cross-provider fallback is
impossible with a single pinned name. **Rejected.**

### 6.4 OpenAI-compatible only, no task-class router

Adopt the OpenAI REST surface verbatim; callers specify `model:`
directly. Pushes model selection back to every caller - the debt
§6.3 enumerates. **Partially adopted:** the wire surface is
OpenAI-compatible (REQ-10) and callers **MAY** set `model:`, but
the default path is `task_class:` with routing.

## 7. Mapping to reference implementations

Current state (2026-04-24):

| Concern | Current artefact | Gap |
|---------|------------------|-----|
| Inference call | `curl http://localhost:11434/api/generate` in `agents/researcher/tools/synthesize.sh`, `agents/analyst/tools/score.sh`, `agents/cortex/tools/hypothesize.sh`, `agents/cortex/tools/implement.sh` | no uniform wrapper; each script parses JSON ad-hoc |
| Model selection | hardcoded `gemma4:31b` in ~a dozen scripts | no router |
| Concurrency | `infrastructure/scripts/ollama-lock.sh` (`flock` on `/tmp/agent-os-ollama.lock`) | no lease primitive |
| Response parsing | `infrastructure/scripts/ollama-response.sh` (`ollama_extract_text` / `_extract_json` / `_is_thinking` / `_strip_preamble`) | four heuristic fallbacks - unnecessary with a typed response |
| Streaming / embeddings / tokenise | not used | prerequisites for memory (RFC 0011) and router checks |
| Health | implicit - "does Ollama return 200?" | no standard envelope |
| Observability | `/tmp/*.log` plain text, `data/scores.db` ad-hoc | no RFC 0010 envelope |
| Config | `gemma4:31b` string constant | no `config/layers/L1-substrate.yaml` |
| Policy | none | no caller allow-list |

Closing these gaps requires only: (1) one wrapper
`infrastructure/scripts/substrate.sh` that every agent tool delegates
to in place of raw `curl`; (2) the router config at
`config/layers/L1-substrate.yaml`; (3) a lease helper absorbing
`ollama-lock.sh` behind `acquire` / `release`; (4) an event emitter
stub writing to the RFC 0010 bus. No agent, campaign, or evolution
code changes.

## 8. Reference implementation

**None yet.** A minimal adapter will land after this RFC reaches
`Accepted`. Informative shape:

```
infrastructure/substrate/
+-- substrate.sh       # entry point: infer/embed/lease/models/health
+-- router.sh          # reads config/layers/L1-substrate.yaml
+-- lease.sh           # wraps flock into acquire/release; vLLM-swap
+-- backends/{ollama,openai,llamacpp}.sh
+-- schemas/{request,response,event}.schema.json
```

CLI surface mirrors HTTP 1:1: `substrate infer --task-class synthesis
--prompt-file notes.md`, `substrate embed`, `substrate lease
{acquire,release}`, `substrate models`, `substrate health`. Existing
tools migrate by replacing their `curl` with `substrate infer
--task-class <class> ...`; no other change required. A Python or Go
rewrite may follow - the API is the spec, not the implementation.

## 9. Open questions

1. **Lease TTL renewal.** v1 omits renewal; long synthesis risks
   expiry. Add `PATCH /v1/lease/<id>` in v1.1 or require
   `workers.timeout_s` be set high? **MUST** be resolved before
   leaving `Proposed`.
2. **Priority in `acquire`.** Accept a `priority:` hint in v1 or
   defer? An L5 Genome loop may want to preempt low-priority work.
3. **Multi-modal inputs.** Polymorphic `messages: [...]` now
   (OpenAI chat) or stay text-only until a multi-modal model is on
   the roster?
4. **Tokeniser for hosted models.** Bundle a tiktoken clone for
   exact `tokenize` on OpenAI, or always return
   `unsupported_operation`? Affects router context-window checks.
5. **Idempotency / cancellation.** `request_id` retry dedup and
   `POST /v1/cancel` for unary abort - in or out of v1?

## 10. References

- RFC 0000 - RFC Process and Template.
- RFC 0001 - Interface Design Principles (§8 row 0002, §9 overrides).
- RFC 0009 - Control Plane & `agentctl` (Draft).
- RFC 0010 - Observability Event Envelope (Draft).
- RFC 0012 - Message Envelope & Provenance (Draft).
- `docs/ARCHITECTURE-LAYERS.md` §3 (L1 Substrate), §3a.1
  (control-plane config example), §4.4 (Concurrency).
- [OpenAI API reference](https://platform.openai.com/docs/api-reference)
  - the de-facto surface the wire format mirrors.
- [Ollama API docs](https://github.com/ollama/ollama/blob/main/docs/api.md).
- [vLLM continuous batching](https://blog.vllm.ai/2023/06/20/vllm.html).
- [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) - JSON.
- [W3C Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html).
- [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594) - `Sunset` header;
  [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745) - `Deprecation`.

## Appendix A - Worked example

End-to-end trace of one `infer` call from the researcher against
today's Ollama backend under RFC 0002 conformance. The researcher
synthesises three bullets from a 3500-token prompt; the campaign
`daily-briefing` supplies a propagating `trace_id`.

### A.1 Caller request

```http
POST /v1/infer HTTP/1.1
Host: substrate.localhost
Content-Type: application/json
Authorization: Bearer <caller-token>
X-Agent-OS-Trace:  01HX8Y6Z7W3KMN2QR5T9VZABCD
X-Agent-OS-Parent: 01HX8Y6Z7W3KMN2QR5T9VZAAAA

{ "task_class": "synthesis",
  "prompt":     "<3500-token notes>",
  "metadata":   { "caller": "agents/researcher" } }
```

### A.2 Substrate pipeline

**Router (§3.5.3).** `row = router.synthesis`; merged params = row
defaults (caller supplied none); `backend(ollama).has_model(gemma4:31b)`
-> true; `needed = 3500 + 4096 + 512 = 8108 <= 131072` -> fits.
Resolved: `(gemma4:31b, params, ollama)`. Emit `substrate.route`.

**Lease.** `acquire({resource:"gpu:0", timeout_s:600,
caller:"agents/researcher"})` -> `lease-01HX8Y6Z7X…` (8 ms; queue
empty). Backing: `flock /tmp/agent-os-ollama.lock`.

**Backend POST.** Adapter translates to Ollama's legacy surface
(`POST /api/generate` at `localhost:11434` with
`{model, prompt, options:{temperature, top_p, num_predict}}`);
3182 ms later Ollama returns the full JSON.

**Release.** `release({lease:"lease-01HX8Y6Z7X…"})` -> `204`; `flock`
dropped.

### A.3 SSE variant

Had the caller hit `/v1/infer/stream`, the transcript would have been
chunked:

```
data: {"delta":"• Agent-OS ","finish_reason":null}
data: {"delta":"separates what ","finish_reason":null}
…
data: {"delta":"","finish_reason":"stop","usage":{...},"id":"cmpl-01HX…"}
data: [DONE]
```

### A.4 Event emitted

One RFC 0010 event appended to `events.jsonl`:

```json
{ "ts":          "2026-04-24T20:00:03.314Z",
  "trace_id":    "01HX8Y6Z7W3KMN2QR5T9VZABCD",
  "parent_trace":"01HX8Y6Z7W3KMN2QR5T9VZAAAA",
  "layer":       "L1",       "op":     "infer",
  "actor":       "substrate","level":  "info",
  "outcome":     "success",  "duration_ms": 3190,
  "provenance":  "llm",
  "inputs":  { "task_class": "synthesis", "model": "gemma4:31b",
               "prompt_tokens": 3500, "caller": "agents/researcher" },
  "outputs": { "completion_tokens": 142, "finish_reason": "stop" },
  "tags":    { "backend": "ollama", "gpu": "gpu:0",
               "fallback": false, "lease_wait_ms": 8,
               "campaign": "daily-briefing" } }
```

### A.5 Caller-visible response

Body shape matches §3.4.1. Response headers include
`x-agent-os-provenance: llm; model=gemma4:31b; trace_id=01HX…` for
downstream provenance propagation.

### A.6 Failure variant - context overflow

Same call with a 200 000-token prompt; router step 6 fails both
primary and fallback:

```json
{ "error": {
    "type":      "context_window_exceeded",
    "message":   "200000 tok > all candidates (gemma4:31b=131072, gpt-4o-mini=128000) + 4096 reserve.",
    "retryable": false,
    "details":   { "task_class": "synthesis", "prompt_tokens": 200000,
      "candidates": [ { "model": "gemma4:31b",  "context_window": 131072 },
                      { "model": "gpt-4o-mini", "context_window": 128000 } ] } } }
```

No lease is held (failure pre-acquire); one RFC 0010 event with
`outcome: "failure"`, `tags.error_type: "context_window_exceeded"`.

## Appendix B - Glossary

See RFC 0000 Appendix B and RFC 0001 Appendix B. Additionally:
**auto-lease** (implicit acquire+release around a single `infer`);
**continuous batching** (vLLM-style scheduling that interleaves
prompts through the forward pass; makes `acquire` nearly
non-blocking up to batch width); **fallback** (single alternate
model attempted when primary is unavailable or context-overflow;
shallow by design); **finish reason** (`stop`, `length`,
`content_filter`, `error`); **native / compatibility route**
(`/v1/infer` vs `/v1/chat/completions`); **roster** (output of
`list_models`); **task class** (`scoring`, `synthesis`, `code_gen`,
`embedding`, `classification`); **window** (context window - max
input + output tokens).

## Appendix C - Changelog

| Date       | Change                                     |
|------------|--------------------------------------------|
| 2026-04-24 | Initial draft                              |
