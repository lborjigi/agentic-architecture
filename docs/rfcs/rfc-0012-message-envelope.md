# RFC 0012 - Message Envelope & Provenance

| Field         | Value                                       |
|---------------|---------------------------------------------|
| Number        | 0012                                        |
| Title         | Message Envelope & Provenance               |
| Status        | Draft                                       |
| Type          | Standards Track                             |
| Layer / Plane | Cross-cutting (every layer, both planes)    |
| Author        | Agent-OS maintainers                        |
| Created       | 2026-04-24                                  |
| Updated       | 2026-04-24                                  |
| Supersedes    | -                                           |
| Superseded-by | -                                           |
| Requires      | RFC 0000, RFC 0001                          |
| Companion     | `../ARCHITECTURE-LAYERS.md` §4.5; RFC 0009 (secrets), RFC 0010 (observability event envelope) |

## Abstract

This RFC specifies the **Message Envelope**: the small, stable set of
header fields every cross-layer or cross-agent message carries in
Agent-OS. It is the "who/what/when" of inter-component communication
and the substrate on which provenance, tracing, deduplication, and
signatures are built. The envelope is a **schema, not an RPC** - it
rides on whatever transport the carrying RFC specifies (YAML
frontmatter for L3/L4 file-drops; JSON preamble or HTTP headers for
L1/L7 HTTP paths). Two renderings, one schema, lossless conversion.
It is the sibling of the observability event envelope (RFC 0010):
messages wear this envelope as they flow, and events emitted while
processing them reference the message's `msg_id` and share its
`trace_id`. This is the backbone of "one envelope everywhere" (RFC
0001 §5), and the precondition for uniform provenance, causal
tracing, and audit.

## Status of this memo

Draft; no peer review yet. Foundational - RFCs 0002-0011 cite it, so a
schema change here is fleet-wide; review window **SHOULD** match the
longest last-call among dependents (14 days for any RFC touching L5).

## 1. Introduction

### 1.1 Motivation

Every cross-layer message in Agent-OS carries a header today, but the
shape was invented per-site: `coordination/dropbox/*` uses YAML
frontmatter with `from`/`to`/`ts`/`type`/`priority`; RFC 0002 passes
`metadata: { caller, trace_id }` in the L1 body; RFC 0003 passes a
`context` object on tool invocations; RFC 0010 events reinvent the same
fields under different names. Costs: (1) **no uniform provenance** - a
report under `campaigns/*/conclusions/` may be operator-authored or
LLM-synthesised with nothing to tell you which; once L5 Genome writes
code, "human vs LLM" becomes safety-critical; (2) **no cross-layer
trace** - a 0.6 score in `data/scores.db` cannot be mechanically linked
back to the Researcher, tools, L1 call, or model params; (3) **no
deduplication key** - redelivered tasks look fresh; (4) **no tamper
evidence** - an L5 proposal rewriting production scripts rides the same
transport as a routine task; (5) **no one envelope** - the drift RFC
0001 §5 exists to prevent. This RFC fixes all five with one envelope,
two renderings, a precise field list, and a canonical JSON Schema.

### 1.2 Scope

In: field list (REQUIRED + OPTIONAL) with types/semantics; two
renderings (YAML frontmatter, JSON object) with lossless mapping;
provenance values and "most-untrusted wins"; identity tuple
`{kind, id, generation}`; `trace_id` / `parent_msg` / `correlates_with`
propagation; dedup via `msg_id`; `envelope_version` compatibility
policy; optional HMAC-SHA-256 signatures; validation (Appendix B);
redaction policy; migration path.

### 1.3 Non-goals

Transport (carrying RFC owns bytes); body (opaque); observability event
envelope (RFC 0010, §3.10); secret provisioning (RFC 0009); policy
(future RFC 0013); end-to-end body encryption (future).

### 1.4 Terminology

RFC 2119 keywords per RFC 0000 §1.3. **Envelope** = header fields
specified here; **Body** = opaque payload; **Rendering** = YAML-frontmatter
or JSON serialisation; **Actor** = tuple `{kind, id, generation?}`;
**Provenance** = trust tag describing how the body came to exist;
**Causal chain** = tree of messages linked by `parent_msg` and sharing
a `trace_id`; **Signature** = HMAC-SHA-256 digest bound to a per-actor
secret.

## 2. Requirements

### 2.1 Producer

- **REQ-1 (MUST):** Every cross-layer or cross-agent message **MUST**
  carry a conforming envelope (§3.5).
- **REQ-2 (MUST):** Producers **MUST** populate every REQUIRED field.
- **REQ-3 (MUST):** `msg_id` **MUST** be globally unique - ULID or
  UUIDv7 (lexicographic = temporal); UUIDv4 **MUST NOT** be used.
- **REQ-4 (MUST):** `trace_id` **MUST** be carried unchanged across
  every hop; a hop **MUST NOT** mint a new `trace_id` unless it is a
  root cause.
- **REQ-5 (MUST):** `provenance` **MUST** be assigned per §3.5.4;
  aggregated bodies **MUST** use a list (§3.5.4.2).
- **REQ-6 (SHOULD):** `parent_msg` **SHOULD** be set when the producer
  is processing an inbound message.
- **REQ-7 (MAY):** `correlates_with` **MAY** be set alongside
  `parent_msg` when the semantic reply target differs from the causal
  parent.
- **REQ-8 (MUST):** Producers **MUST** validate against the JSON
  Schema (Appendix B) before emission.

### 2.2 Consumer

- **REQ-9 (MUST):** Consumers **MUST** validate the envelope before
  processing the body.
- **REQ-10 (MAY):** Consumers **MAY** reject invalid envelopes with a
  typed error `envelope_invalid` (§3.6).
- **REQ-11 (SHOULD):** Consumers **SHOULD** deduplicate by `msg_id`
  where idempotency matters.
- **REQ-12 (MUST):** Consumers emitting RFC 0010 events **MUST**
  propagate `trace_id` and **SHOULD** include `msg_id` in `refs`.

### 2.3 Signatures and versioning

- **REQ-13 (SHOULD, v1):** Messages on sensitive paths **SHOULD** carry
  a `signature` (L5 Genome proposals, Control Plane `config.apply`,
  cross-org webhooks).
- **REQ-14 (MUST, v2):** v2 **MUST** upgrade REQ-13 to MUST once RFC
  0009 secret provisioning lands.
- **REQ-15 (MUST):** v1 messages **MUST** set `envelope_version: 1`.
  Absence of `envelope_version` declares a v0 message; see §2.4.
- **REQ-16 (MUST):** Consumers **MUST** tolerate unknown OPTIONAL
  fields silently; additive OPTIONAL fields ship in minor revisions;
  removing/renaming/re-typing bumps `envelope_version` to 2.

### 2.4 Backwards compatibility (v0)

Code that predates this RFC uses informal message shapes. Existing messages
under `coordination/dropbox/` and `coordination/channels/` use an
informal "v0" frontmatter defined in the implementation plan (§5a): `from`, `to`,
`timestamp`, `type`, `priority`, plus optional `generation`,
`campaign`, `task_id`. This subsection REQUIRES that v1 consumers
keep reading v0 messages rather than rejecting them, so the RFC
lands as a migration, not a break.

- **REQ-17 (MUST):** A message whose frontmatter omits
  `envelope_version` **MUST** be read as v0. Consumers **MUST NOT**
  raise `envelope_invalid` solely on the absence of `envelope_version`.
- **REQ-18 (MUST):** v0 messages **MUST** be canonicalized to v1 by
  the reader, using the mapping in Appendix D. Specifically:
  - `timestamp` (v0) -> `ts` (v1).
  - String `from: "cortex"` (v0) -> `from: {kind: "agent", id: "cortex"}` (v1).
    The `kind` is inferred from a known-actor table (see Appendix D §D.2).
  - Missing `msg_id` (v0) -> synthesize a ULID from the file path
    and mtime (`ulid_from(filepath, mtime)`), so the same message
    always canonicalizes to the same id.
  - Missing `trace_id` (v0) -> the reader **MAY** adopt the
    synthesized `msg_id` as `trace_id` for that chain's root. No
    causal chain is reconstructed for v0 messages; they are treated
    as isolated root events.
  - Missing `provenance` (v0) -> `"unknown"`. Policy checks that key
    off `provenance` **MUST** fail closed (treat as untrusted)
    rather than fail open.
- **REQ-19 (SHOULD):** New producers **SHOULD** emit v1 from day one
  (add `envelope_version: 1` and the five new REQUIRED fields
  `msg_id`, `trace_id`, `provenance`, structured `from`, structured
  `to`). v0 is not a target; it is a floor.
- **REQ-20 (MUST):** v0 is **frozen** as of 2026-04-24: no further
  fields MAY be defined in v0. Any new field requires a v1 message.
- **REQ-21 (MAY):** A migration tool (`infrastructure/scripts/envelope-
  canonicalize.sh`, see RFC 0012 §7) **MAY** rewrite v0 messages to
  v1 in-place during a maintenance window. Doing so is OPTIONAL; the
  file system retains git history, so the transform is not
  destructive.

This framing makes pre-RFC messages in `coordination/`
**v0-compliant by construction** without requiring an immediate
rewrite of historical files.

## 3. Design

### 3.1 Transport

**Not applicable** per RFC 0001 §8 row 0012 - this RFC defines schema,
not transport. The envelope rides on whatever the carrying RFC uses:
RFC 0002 (L1) -> HTTP/JSON, carried in the `metadata` object or
`X-Agent-OS-*` headers; RFC 0003 (L2) -> STDIO + JSON lines, carried in
the `context` object; RFC 0004/0005 (L3/L4) -> file-drop, carried as
YAML frontmatter at the head of the `.md` file; RFC 0006 (L5) -> git
branch + file, carried as YAML frontmatter on the branch-description
file; RFC 0008 (L7 webhook) -> HTTP/JSON preamble plus `X-Agent-OS-*`
header mirror; RFC 0010 (observability) -> NDJSON but uses its own
envelope (§3.10).

### 3.2 Encoding - two renderings, one schema

**YAML frontmatter** (default for file-based messages) - a leading
`---` block; YAML-native types; ISO-8601 UTC strings; plain ULID/UUID
strings. Parsers **MUST** use safe-load (RFC 0001 §12). See A.1.

**JSON object** (HTTP, STDIO) - an object at a well-known position
(RFC 0002 `metadata`, RFC 0003 `context`, or top-level `envelope`).
Field names are **identical** to the YAML rendering. See A.2.

**HTTP header projection** - for L7 webhooks where a preamble is
impossible, fields **MAY** project onto `X-Agent-OS-*` headers
(`-Msg-Id`, `-Trace-Id`, `-From`, etc.); actors use the compact form
`<kind>:<id>[@<generation>]`; `tags` and `signature` **SHOULD** stay
in the body.

**Lossless conversion.** YAML <-> JSON **MUST** be lossless: round-trip
produces byte-identical YAML modulo insignificant whitespace (§8).

### 3.3 RPC shape, 3.4 Operations

**N/A** - no RPC. Five local library routines: `build(fields)`,
`render(envelope, format)`, `parse(bytes, format)` (rejects on schema
violation), `validate(envelope)` (JSON Schema), `sign(envelope, body,
secret)` (HMAC-SHA-256, §3.9).

### 3.5 Data model - the envelope fields

`R` = REQUIRED; `O` = OPTIONAL.

| Field              | R/O | Type                                | Semantics |
|--------------------|-----|-------------------------------------|-----------|
| `envelope_version` | R   | integer (=1)                        | Schema version. Bumped only on breaking changes. |
| `msg_id`           | R   | ULID or UUIDv7                      | Globally unique, lexicographically sortable. |
| `ts`               | R   | ISO-8601 UTC, ms precision          | When the message was produced. |
| `from`             | R   | Actor tuple                         | Sender. §3.5.3. |
| `to`               | R   | Actor tuple                         | Intended recipient. |
| `type`             | R   | enum (§3.5.5)                       | Message kind. |
| `priority`         | R   | `low\|normal\|high\|critical`       | Scheduling hint. Default `normal`. |
| `provenance`       | R   | enum or list of enums (§3.5.4)      | Trust tag. |
| `trace_id`         | R   | ULID or UUIDv7                      | Causal-chain id; constant across a chain. |
| `parent_msg`       | R (nullable) | ULID / UUIDv7 or `null`    | `msg_id` that directly caused this, or `null` if root. |
| `campaign`         | O   | slug                                | L6 campaign, if any. |
| `task_id`          | O   | slug                                | Campaign-scoped task identifier. |
| `generation`       | O   | integer                             | L5 generation the whole message was produced under. |
| `correlates_with`  | O   | `msg_id`                            | Semantic-reply pointer (§3.5.6). |
| `content_type`     | O   | MIME type                           | Body encoding (e.g. `text/markdown`). |
| `signature`        | O   | object                              | HMAC-SHA-256 of envelope+body (§3.9). |
| `tags`             | O   | map<string, scalar>                 | Operator annotations; cap at 32 keys. |

Unknown fields **MUST** be tolerated by consumers per REQ-16. Producers
**MUST NOT** overload `tags` to carry fields that belong in the
envelope proper; add them via a minor revision instead.

#### 3.5.2 `msg_id` and `trace_id` format

Both **MUST** be either a **ULID** (Crockford base32, 26 chars -
preferred; `ls -1` on a file-drop gives arrival order for free) or a
**UUIDv7** (RFC 9562, for third-party-mandated UUID paths). UUIDv4
**MUST NOT** be used.

#### 3.5.3 Identity tuple `{kind, id, generation}`

| `kind`    | `id` example             | `generation`                | Meaning |
|-----------|--------------------------|-----------------------------|---------|
| `agent`   | `researcher`, `cortex`   | L5 gen integer (REQ for versioned agents) | Runtime instance of an L3 agent (RFC 0004). |
| `human`   | `U123`, `operator`       | absent                      | Discord snowflake, OS username, or operator slug. |
| `tool`    | `web_search@1`           | encoded in id after `@`     | Specific major version of an L2 tool (RFC 0003). |
| `cron`    | `tick`, `dispatcher`     | absent                      | Scheduled trigger. |
| `system`  | `controller`, `substrate`| absent                      | Control/observability daemon (RFC 0009/0010). |
| `channel` | `evolution`, `#ai-news`  | absent                      | Pub/sub channel; only valid as `to`. |

Compact header form: `<kind>:<id>[@<generation>]` (e.g. `agent:researcher@7`,
`human:U123`, `tool:web_search@1`).

#### 3.5.4 Provenance values

Exactly one string, OR a non-empty array of them (§3.5.4.2):

| Value     | Meaning |
|-----------|---------|
| `human`   | Authored/last-edited by a human (e.g. a `campaign.yaml` commit). |
| `llm`     | Produced by a language model call. **MUST** be used for any report from `synthesize.sh` or equivalent. A digest built by *re-invoking* the LLM over other LLM reports is `llm`. |
| `tool`    | Deterministic tool output (search, KB hits, `git diff`). |
| `cron`    | Scheduled trigger (dispatch/evolution tick). |
| `system`  | Control/observability plane emission (`config.apply`, health probe). |
| `derived` | Transformation of other messages without a fresh LLM call (e.g. a digest rearranging existing LLM reports). Upstream `msg_id`s **SHOULD** be in `tags.derived_from`. |

##### 3.5.4.2 Mixed provenance - "most untrusted wins"

Blended bodies (e.g. a human edits an LLM draft) **MAY** list
provenances in arrival order: `provenance: [llm, human]`. Downstream
code **MUST** honour the **most-untrusted** value for trust decisions.
Trust rank, most-trusted first: `human > system > cron > tool >
derived > llm`. Thus `[human, llm]` is treated as `llm` for audit,
policy gates, and UI badges; the full list is preserved for auditors.

#### 3.5.5 Type vocabulary

Closed set; extensions require an RFC amendment.
`task` ("please do X"; Conductor -> Agent); `result` (output of a
completed task; Agent -> Agent/Channel); `score` (evaluation;
Analyst -> scores DB/Channel); `proposal` (system change; Cortex ->
Genome); `finding` (durable insight; Agent -> KB); `notification`
(human-surface informational; System -> Herald -> Discord); `command`
(imperative, typically operator-issued; Human -> Control Plane); `ack`
(rare; Agent -> Conductor); `error` (failure report; any -> parent).

#### 3.5.6 Trace propagation: `trace_id`, `parent_msg`, `correlates_with`

Three distinct link fields:

- **`trace_id`** - "what causal chain am I part of?" Minted at the root
  (dispatch, webhook-in, human command); carried unchanged through every
  descendant message and every RFC 0010 event. The spine of
  `agentctl trace <trace_id>` (RFC 0009).
- **`parent_msg`** - "which message directly caused me?" Null at the
  root; predecessor's `msg_id` otherwise. The chain of `parent_msg`
  pointers is a tree rooted at the trace origin.
- **`correlates_with`** - "which message am I semantically replying to?"
  Usually equal to `parent_msg` and omitted. Distinct when, e.g., an
  Analyst's score is posted to `#evolution` in response to a separate
  "please-score" task (which becomes `parent_msg`), but semantically
  replies to the report being scored (`correlates_with`).

```
 dispatch (cron)   trace=T  msg=D  parent=null
      |
      v
 task -> researcher trace=T  msg=R  parent=D
      | (tool calls + L1 infer all carry trace=T, parent=R)
      v
 result -> analyst  trace=T  msg=S  parent=R
      |
      v
 score -> #evolution trace=T msg=X  parent=S'  correlates_with=S
```

### 3.6 Error model

The envelope has no error channel - errors ride in message **bodies**
(`type: error`) or in the transport's own error envelope (e.g. RFC
0002's `{error: {type, message, retryable, details}}`). This RFC
contributes one normative error class: **`envelope_invalid`** (JSON
Schema validation failed). Transports with typed errors (RFC 0002,
0003) **MUST** include it in their closed set; transports that return
exit codes (RFC 0004) **MUST** map it to an unambiguous value and emit
an event. Consumers **MAY** reject (REQ-10) or accept in degraded mode
with a warning event. On an outbound `error` message, the originating
`msg_id` **SHOULD** be `parent_msg` and `trace_id` **MUST** be
preserved.

### 3.7 Versioning

`envelope_version: 1` under this RFC. Adding OPTIONAL fields is
additive and ships in minor revisions (v1.1, …); `envelope_version`
stays at 1; consumers tolerate unknowns (REQ-16). Removing, renaming,
re-typing, or promoting an OPTIONAL field to REQUIRED requires a
superseding RFC that bumps to `envelope_version: 2`; old and new
**MUST** coexist for at least one release cycle. New renderings may be
added in minor revisions provided round-trip losslessness is preserved.
No capability negotiation - envelopes are flat and small.

### 3.8 Concurrency and ordering

`msg_id` uniqueness (REQ-3) is a producer-side invariant; consumers
**MAY** dedup. Redelivery **MUST NOT** produce new work or a new
event. Envelope-layer ordering is not guaranteed; where it matters
(L4 dropbox processing), the carrying RFC specifies the rule -
typically lexicographic filename order, which coincides with ULID-
prefixed `msg_id`. `ts` is advisory; consumers **MUST NOT** use it
for causal ordering - use `trace_id` + `parent_msg`.

### 3.9 Authentication - signatures

Signatures are **OPTIONAL in v1, normative on sensitive paths in v2**
(REQ-13, REQ-14). v1 algorithm: HMAC-SHA-256 over a canonical
serialisation of envelope-plus-body, keyed by a per-actor shared
secret. Procedure: (1) JSON-render the envelope (§3.2) with
`signature` removed; (2) recursively sort object keys
lexicographically; (3) compact-serialise to UTF-8; (4) append `\n`
then the raw body bytes as transmitted; (5) `HMAC-SHA-256(secret,
step-4)`, hex-encode. The field:

```json
{ "signature": { "alg": "HMAC-SHA-256", "actor": "agent:cortex@28", "value": "a0f7c82b3d4e5f6071829304a5b6c7d8e9f0112233445566778899aabbccddee" } }
```

`alg` is a closed set (`HMAC-SHA-256` in v1). `actor` names the key
holder; verifiers look up the secret in `config/secrets/<actor>.hmac`
(mode 0600; RFC 0009 owns rotation and distribution); verifiers re-run
the algorithm and **MUST** use constant-time comparison; mismatch is
`envelope_invalid` with `detail.reason: "signature_mismatch"`. v2
**WILL** replace HMAC shared secrets with per-actor Ed25519 keys.

### 3.10 Relationship to the observability event envelope (RFC 0010)

Two distinct envelopes, two distinct purposes. RFC 0012 wraps messages
flowing **between** components (intent, identity, causation, trust, and
a body). RFC 0010 wraps events **about** system behaviour (log/metric/
span with `op`, `outcome`, `duration_ms`, `level`, `layer`; no body).

```
  MESSAGE (RFC 0012)                EVENT (RFC 0010)
  --------------------              ------------------
  msg_id: X                         ts, trace_id,
  trace_id: T            <---refs---> layer, op, actor,
  from, to, type                    outcome, duration_ms,
  provenance, body                  refs: [msg_id=X]
```

Consumers emit one or more RFC 0010 events whose `trace_id` **MUST**
equal the message's and whose `refs` **SHOULD** include `msg_id`. The
event's `provenance` **MUST** equal the message's when it describes
processing of that message (not a sub-call under the consumer's own
identity). This keeps large-bodied messages out of the high-
cardinality event stream - a 40 KB report is one message and one
event; the event references the message by `msg_id`.

## 4. Operational considerations

### 4.1 Observability

The envelope is not itself emitted - it rides with the message.
Consumers processing a message **MUST** emit RFC 0010 events with
`trace_id` copied, `provenance` copied (most-untrusted when a list),
`refs.msg_id` set, and `tags.campaign`/`tags.task_id`/`tags.generation`
passed through if present. This makes `agentctl trace <trace_id>`
return a complete causal view.

### 4.2 Configuration

No runtime configuration. Signature secrets live under
`config/secrets/` per RFC 0009, loaded on demand.

### 4.3 Failure modes

Producer omits a REQUIRED field -> schema validate at produce time,
producer **MUST** fail fast. Consumer receives invalid envelope ->
`envelope_invalid`, **MAY** reject, **MUST** emit >= `warn`. `msg_id`
collision -> treat as redelivery, `debug` event. Signature mismatch ->
`envelope_invalid` (`detail.reason=signature_mismatch`), reject, `warn`.
Clock skew (`ts` > +5 min) -> `warn` but still process. Unknown
OPTIONAL field -> process normally (REQ-16). Unknown `type` -> reject
`envelope_invalid`; operator intervention.

## 5. Security considerations

**Envelope fields are metadata; NOT redactable** - body redaction (RFC
0009) leaves the envelope intact so audit/trace/dedup keep working.
**Provenance is trust**: a bug that labels LLM output as `human`
silently upgrades trust; producers **MUST** be correct, and "most-
untrusted wins" (§3.5.4.2) is the safety net. **Signatures are
optional in v1** as a bootstrap concession; sensitive paths **SHOULD**
adopt signatures before v2 tightens. **HMAC shared secrets are
symmetric** and adequate only for same-host trust; v2 introduces
asymmetric keys. **YAML safe-load** (RFC 0001 §12) is REQUIRED for
every parser, otherwise a `!!python/object` frontmatter tag grants
code execution. **Identity spoofing**: without signatures, `from` is
an assertion, not proof - v1 code **MUST NOT** make policy decisions
on unsigned `from` outside trust-equivalent domains. **`tags`
cardinality**: keep short and controlled; producers **MUST NOT** dump
bodies into `tags`. **`trace_id` leaks structure** (which messages
share a chain); low sensitivity, like a web request-id, but never a
secret. **Clock skew vs signatures**: v2 **SHOULD** include a `ts`
tolerance to blunt replay windows.

## 6. Alternatives considered

**OpenTelemetry / W3C Trace Context as the wire format** - rejected
for v1, adopted in concept: `traceparent` is a semantic superset of
`trace_id`+`parent_msg`, but its opaque hex form is inscrutable in
Markdown frontmatter; future RFCs **MAY** translate at the L7 boundary.
**A flat `_meta` blob** - rejected, loses schema enforcement; explicit
typed fields let one JSON Schema catch shape errors everywhere. **Full
envelope inside every observability event** - rejected: events are
high-cardinality and small-payload, embedding a multi-KB `tags` map
multiplies event volume; RFC 0010 uses `refs` instead, the same
trade-off OTel makes between span attributes and linked logs.
**Protobuf envelope** - rejected, same reasoning as RFC 0002 §6.2: a
few-hundred-byte envelope is dominated by body cost, and codegen is
misaligned with shell-scripted producers; reserved as an RFC 0001 §9
override. **Per-RFC bespoke envelopes (status quo)** - rejected: this
is the drift RFC 0001 §5 exists to prevent; carrying RFCs own *where*
the envelope sits on their transport, the schema is owned here.

## 7. Mapping to reference implementations

The `coordination/dropbox/` and `coordination/channels/` trees
described throughout `ARCHITECTURE-LAYERS.md` §3 L4 **do not yet exist**
in the repository at the time of this RFC - the architecture document
describes the target. Other sites already carry envelope fragments:

| Site | Fields present | Gap |
|------|----------------|-----|
| RFC 0002 request `metadata` | `caller`, `trace_id`, `parent_id` | `msg_id`, `provenance`, `envelope_version`, tuple `from`/`to` |
| RFC 0003 request `context` | `trace_id`, `actor`, `provenance`, `ts`, `cwd` | `msg_id`, `from`/`to`, `parent_msg`, `envelope_version` |
| RFC 0004 frontmatter (illustrative) | `id`, `from`, `to`, `ts`, `trace_id`, `provenance`, `parent`, `reply_to` | name drift (`id`->`msg_id`, `parent`->`parent_msg`); `envelope_version`; tuple actors |
| `data/scores.db` | `generation`, timestamps | no envelope; no `trace_id`; correlating scores to source reports is manual |

**Migration path.** (1) Ship this RFC and freeze field names; cited
RFCs get a patch-level harmonisation (`id`->`msg_id`,
`parent`->`parent_msg`, tuple actors). (2) Producer backfill: every
emitter adds `envelope_version: 1`, `msg_id`, `trace_id` (propagate or
mint), and `provenance`. (3) Consumer tolerance: every receiver
validates at the boundary; legacy messages get safe defaults
(`envelope_version: 1`, `priority: normal`, `provenance: system` with a
warning event). (4) Observability wiring: every RFC 0010 event carries
`refs.msg_id` and the propagated `trace_id`, unlocking
`agentctl trace <trace_id>`. (5) Signatures on sensitive paths once RFC
0009 secret storage lands. (6) One-shot audit script sweeps
`coordination/` for envelopes missing REQUIRED fields. No L5 Genome
step is needed - consumers tolerate unknown OPTIONAL fields by REQ-16.

## 8. Reference implementation

**None yet.** Planned:

```
infrastructure/envelope/
+-- envelope.py       # build / render / parse / validate / sign
+-- envelope.sh       # shell wrapper over envelope.py
+-- schema.json       # JSON Schema from Appendix B
+-- tests/            # YAML<->JSON roundtrip, HMAC roundtrip, corpus
```

Every producer gains `source envelope.sh && envelope_new --from
agent:researcher@7 --to agent:analyst --type result --provenance llm …`
(shell) or `Envelope.new(...)` (Python). The wrapper owns `msg_id`
minting, `trace_id` propagation (reads `$AGENT_OS_TRACE_ID`), and schema
validation.

## 9. Open questions

(1) ULID vs UUIDv7 - pin v1 to ULID only to avoid mixed corpora?
(2) `correlates_with` as a list - aggregated digests may point at
many predecessors; defer to v1.1. (3) Envelope-only signatures for
streaming bodies - add `signature.body_hash_alg` in v1.1? (4) HMAC
rotation cadence - RFC 0009's concern; this RFC **SHOULD** suggest
~90 days. (5) HTTP header length caps (8 KiB) - large `tags` cannot
project to headers (§3.2). (6) Top-level `generation` vs
`from.generation` - top-level names the L5 generation under which
the message was produced; `from.generation` names a specific agent's
generation; they may differ (e.g. a verify-step system message sets
the top-level while `from.generation` is absent); a dedicated example
is future work. (7) Redaction marker - `tags.redacted: true` when
RFC 0009 elides body content? Formalise in v1.1.

## 10. References

Agent-OS: RFC 0000 (process); RFC 0001 (design principles - §5 "one
envelope everywhere", §8 row 0012); RFC 0002 (Substrate - envelope in
request `metadata`); RFC 0003 (Capability - envelope in `context`);
RFC 0004 (Agent Runtime - YAML frontmatter); RFC 0009 (Control Plane -
secrets for §3.9); RFC 0010 (sibling observability event envelope;
§3.10); `docs/ARCHITECTURE-LAYERS.md` §4.5 (Identity & Provenance).

External: [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html)
(UUIDv7); [ULID spec](https://github.com/ulid/spec);
[W3C Trace Context](https://www.w3.org/TR/trace-context/);
[RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) (HMAC);
[FIPS 180-4](https://csrc.nist.gov/publications/detail/fips/180/4/final) (SHA-256);
[RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) (JSON);
[JSON Schema 2020-12](https://json-schema.org/specification-links.html#2020-12).

## Appendix A - Worked examples

### A.1 YAML-frontmatter task envelope (L4 dropbox)

File: `coordination/dropbox/researcher/01HX8Y6Z7W3KMN2QR5T9VZABCD-task.md`

```markdown
---
envelope_version: 1
msg_id: 01HX8Y6Z7W3KMN2QR5T9VZABCD
ts: 2026-04-24T19:59:00.000Z
from:  { kind: cron, id: dispatcher }
to:    { kind: agent, id: researcher }
type: task
priority: normal
provenance: cron
trace_id: 01HX8Y6Z7W3KMN2QR5T9VZABCD
parent_msg: null
campaign: daily-briefing
task_id: moe-inference-efficiency-2026-04-24
content_type: text/markdown
tags: { dispatch_slot: "20:00" }
---

# Task

Produce an ~800-word note on **recent advances in mixture-of-experts
inference efficiency**. Cite primary sources; prefer arXiv and official
blog posts. Save durable findings to the KB via `kb-add`.
```

At the root of a chain, `parent_msg` is `null` and `trace_id == msg_id`
(the dispatcher mints both together).

### A.2 JSON envelope - L2 tool invocation

The envelope rides as the `context` key of an RFC 0003 request line.
Field names are identical to the YAML rendering.

```json
{
  "id": "req-01HX8Y6Z7X1A2B3C4D5E6F7G8H",
  "args": { "query": "mixture-of-experts inference efficiency", "max_results": 5 },
  "context": {
    "envelope_version": 1,
    "msg_id": "01HX8Y6Z7X1A2B3C4D5E6F7G8H",
    "ts": "2026-04-24T20:00:03.182Z",
    "from": { "kind": "agent", "id": "researcher", "generation": 7 },
    "to":   { "kind": "tool",  "id": "web_search@1" },
    "type": "command",
    "priority": "normal",
    "provenance": "llm",
    "trace_id":   "01HX8Y6Z7W3KMN2QR5T9VZABCD",
    "parent_msg": "01HX8Y6Z7W3KMN2QR5T9VZABCD",
    "campaign": "daily-briefing",
    "task_id":  "moe-inference-efficiency-2026-04-24"
  }
}
```

`trace_id` is unchanged from A.1 - the researcher propagated it.
`from.generation: 7` pins the causal record across future generation
bumps.

### A.3 A full causal chain

Dispatch -> researcher task -> tool invocations + L1 inference -> report ->
analyst score -> cortex evaluation. `trace_id = T` for steps 1-6; step
7 starts a new chain (`T2`).

| # | msg_id  | from                | to                  | type    | parent_msg      | prov |
|---|---------|---------------------|---------------------|---------|-----------------|------|
| 1 | D       | cron:dispatcher     | agent:researcher@7  | task    | null (root,T=D) | cron |
| 2 | TOOL-S  | agent:researcher@7  | tool:web_search@1   | command | D               | llm  |
| 3 | TOOL-K  | agent:researcher@7  | tool:kb_query@1     | command | D               | llm  |
| 4 | L1      | agent:researcher@7  | system:substrate    | command | D (infer)       | llm  |
| 5 | R       | agent:researcher@7  | agent:analyst@4     | result  | D (report)      | llm  |
| 6 | SCORE   | agent:analyst@4     | channel:evolution   | score   | R; correlates=R | llm  |
| 7 | E-TASK  | cron:evolver        | agent:cortex@28     | task    | null (new T=T2) | cron |

Observations: (a) messages 1-6 share `trace_id = D`, so `agentctl
trace D` returns all six plus their RFC 0010 events chronologically;
(b) message 6 illustrates §3.5.6 - `parent_msg = R` (causal spawner)
and `correlates_with = R` (semantic reply target) coincide, but a
separate `please-score` task `S` would make them diverge; (c) message
7 is its own root (new `trace_id = T2`, `parent_msg = null`) even
though it consumes prior traces; its `correlates_with` **MAY** point
at SCORE; (d) "most-untrusted wins" (§3.5.4.2) resolves blended
provenance. This chain answers: **"Why did this score drop?"** - walk
`trace_id` from score through report, tools, inference, model params;
**"What did the LLM cause in the last 24h?"** - filter events on
`provenance = llm AND ts > now-24h`, join by `msg_id`; **"Did a human
edit this?"** - `provenance: [llm, human]` announces a hybrid; bare
`llm` disavows human edit.

## Appendix B - JSON Schema (the interop contract)

Normative. Validators **MUST** reject messages whose envelope does not
conform. The schema lives at
`config/schemas/message-envelope-v1.schema.json` once §8 lands.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id":     "https://agent-os.dev/schemas/message-envelope-v1.json",
  "title":   "Agent-OS Message Envelope v1",
  "type":    "object",
  "required": ["envelope_version","msg_id","ts","from","to","type","priority","provenance","trace_id","parent_msg"],
  "additionalProperties": true,
  "properties": {
    "envelope_version": { "const": 1 },
    "msg_id":     { "$ref": "#/$defs/Id" },
    "ts":         { "type": "string", "format": "date-time" },
    "from":       { "$ref": "#/$defs/Actor" },
    "to":         { "$ref": "#/$defs/Actor" },
    "type":       { "enum": ["task","result","score","proposal","finding","notification","command","ack","error"] },
    "priority":   { "enum": ["low","normal","high","critical"] },
    "provenance": {
      "oneOf": [
        { "$ref": "#/$defs/Prov" },
        { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/Prov" } }
      ]
    },
    "trace_id":   { "$ref": "#/$defs/Id" },
    "parent_msg": { "oneOf": [ { "$ref": "#/$defs/Id" }, { "type": "null" } ] },
    "campaign":        { "type": "string", "pattern": "^[a-z][a-z0-9-]{0,63}$" },
    "task_id":         { "type": "string", "pattern": "^[a-z0-9][a-z0-9-]{0,127}$" },
    "generation":      { "type": "integer", "minimum": 0 },
    "correlates_with": { "$ref": "#/$defs/Id" },
    "content_type":    { "type": "string" },
    "signature": {
      "type": "object",
      "required": ["alg","actor","value"],
      "additionalProperties": false,
      "properties": {
        "alg":   { "enum": ["HMAC-SHA-256"] },
        "actor": { "type": "string" },
        "value": { "type": "string", "pattern": "^[0-9a-f]{64}$" }
      }
    },
    "tags": {
      "type": "object",
      "additionalProperties": { "type": ["string","number","boolean"] },
      "maxProperties": 32
    }
  },
  "$defs": {
    "Id":   { "type": "string", "pattern": "^[0-9A-HJKMNP-TV-Z]{26}$|^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-7[0-9a-fA-F]{3}-[89ab][0-9a-fA-F]{3}-[0-9a-fA-F]{12}$" },
    "Prov": { "enum": ["human","llm","tool","cron","system","derived"] },
    "Actor": {
      "type": "object",
      "required": ["kind","id"],
      "additionalProperties": false,
      "properties": {
        "kind":       { "enum": ["agent","human","tool","cron","system","channel"] },
        "id":         { "type": "string", "minLength": 1, "maxLength": 128 },
        "generation": { "type": "integer", "minimum": 0 }
      }
    }
  }
}
```

## Appendix C - Changelog

| Date       | Change                                                 |
|------------|--------------------------------------------------------|
| 2026-04-24 | Initial draft. Defines envelope fields, two renderings, provenance semantics, trace propagation, optional signatures, JSON Schema. |
| 2026-04-24 | Added §2.4 (REQ-17..REQ-21) for v0 backwards compatibility. Added Appendix D with v0->v1 canonicalization rules. Existing pre-RFC `coordination/` messages become v0-compliant by construction. |

## Appendix D - v0 -> v1 canonicalization

### D.1 Field mapping

| v0 field (implementation plan §5a) | v1 field (this RFC §3.5)      | Transform                                            |
|------------------------|-------------------------------|------------------------------------------------------|
| `timestamp`            | `ts`                          | Rename; value already ISO-8601 UTC `Z`.              |
| `from: "<string>"`     | `from: {kind, id, generation}`| Look up `<string>` in §D.2 actor table; strip at-sign suffix if present. |
| `to: "<string>"`       | `to: {kind, id, generation}`  | Same as above; `to: "all"` -> `{kind: "channel", id: "all"}`. |
| `type`                 | `type`                        | Passthrough.                                         |
| `priority`             | `priority`                    | Passthrough; default `normal` if absent.             |
| `generation`           | `from.generation`             | Moved into structured `from` object.                 |
| `campaign`             | `tags.campaign`               | Preserved under `tags` (new v1 optional object).     |
| `task_id`              | `refs.task_id`                | Preserved under `refs`.                              |
| *(missing)*            | `envelope_version: 1`         | Added when canonicalizing to memory.                 |
| *(missing)*            | `msg_id`                      | Synthesize `ulid_from(filepath, mtime)`.             |
| *(missing)*            | `trace_id`                    | Adopt synthesized `msg_id`; this chain is a root.    |
| *(missing)*            | `provenance`                  | `"unknown"` (fail-closed policy; see §2.4 REQ-18).   |

### D.2 Known-actor table

Used to infer `kind` from a bare v0 string. Unknown strings default
to `kind: "agent"` (the historically dominant case).

| v0 string      | v1 `kind`    | Notes                                       |
|----------------|--------------|---------------------------------------------|
| `cortex`       | `agent`      | L5 Genome agent                             |
| `orchestrator` | `agent`      | L4-style agent                              |
| `researcher`   | `agent`      | Producer archetype                          |
| `analyst`      | `agent`      | Critic archetype                            |
| `herald`       | `agent`      | Messenger archetype                         |
| `tick`         | `conductor`  | The L4 tick scheduler                       |
| `cron`         | `conductor`  | Any cron-invoked script                     |
| `discord`      | `human`      | Inbound from Discord users                  |
| `human`        | `human`      | Explicit human                              |
| `ide_assistant`| `agent`      | LLM-driven responder (IDE skill runtime)    |
| `system`       | `system`     | Kernel / L0-substrate origin                |
| `all`          | `channel`    | Broadcast destination                       |
| `town-square`  | `channel`    | Channel actor name                          |

### D.3 Canonicalizer reference (bash)

The reference implementation is
`infrastructure/scripts/envelope-canonicalize.sh` (see RFC 0012 §8).
In pseudocode:

```
parse YAML frontmatter
if envelope_version exists and == 1:
  return as-is
if envelope_version missing:
  ts         = frontmatter.timestamp
  msg_id     = ULID(filepath || mtime)
  trace_id   = msg_id
  from       = structurize(frontmatter.from)   # via D.2
  to         = structurize(frontmatter.to)
  provenance = "unknown"
  envelope_version = 1
  preserve: type, priority, generation, campaign, task_id
  return canonicalized envelope
```

v0 files on disk are **not rewritten** by the reader; canonicalization
happens in memory. A separate migration tool (off by default) can
optionally rewrite v0 files in-place during maintenance windows.

---

*Answers to RFC 0000 §6.* **(1) Transport** - N/A; schema only. §3.1
maps each carrying RFC to where the envelope sits. **(2) Encoding** -
YAML frontmatter (default, file-based) and JSON object (HTTP/STDIO),
identical field names, lossless round-trip; optional `X-Agent-OS-*`
header projection for L7. §3.2. **(3) RPC shape** - N/A; five local
routines (`build`/`render`/`parse`/`validate`/`sign`). §3.3.
**(4) Operations** - N/A. **(5) Schema** - Appendix B (JSON Schema
2020-12, normative); `envelope_version: 1`. **(6) Versioning** -
`envelope_version`; additive OPTIONAL fields in minor revisions;
breaking changes require a superseding RFC. §3.7. **(7) Failed call** -
new normative error class `envelope_invalid`; carrying RFCs **MUST**
surface it in their closed set. §3.6, §4.3. **(8) Events** - envelope
is not itself emitted; every consumer processing an enveloped message
**MUST** emit RFC 0010 events with matching `trace_id` and
`refs.msg_id`. §3.10, §4.1. **(9) Health** - N/A; the validator
library (§8) **SHOULD** ship a self-test that round-trips the Appendix
A corpus and verifies Appendix B validation.
