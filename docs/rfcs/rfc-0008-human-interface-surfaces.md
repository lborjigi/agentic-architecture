# RFC 0008 - Human Interface Surfaces (L7)

| Field         | Value                                              |
|---------------|----------------------------------------------------|
| Number        | 0008                                               |
| Title         | Human Interface Surfaces                           |
| Status        | Draft                                              |
| Type          | Standards Track                                    |
| Layer / Plane | L7 - Interface                                     |
| Author        | Agent-OS maintainers                               |
| Created       | 2026-04-24                                         |
| Updated       | 2026-04-24                                         |
| Supersedes    | -                                                  |
| Superseded-by | -                                                  |
| Requires      | RFC 0000, RFC 0001                                 |
| Companion     | `../ARCHITECTURE-LAYERS.md` §3 (L7)      |
| References    | RFC 0009 (Control Plane), RFC 0010 (Event Envelope), RFC 0012 (Message Envelope), RFC 0013 (Policy) - informatively |

## Abstract

This RFC specifies the **L7 Interface API** - the single contract through
which humans observe and control the Agent-OS system. It defines five core
operations (`publish`, `subscribe`, `query`, `command`, `notify`) and five
canonical surfaces (Chat, Dashboard, CLI, Webhooks/API, Skills), each
implementing some subset of those operations. Transport and encoding
follow RFC 0001 §8 row 0008. A channel taxonomy, per-surface authentication
model, rate-limiting requirements, a stable dashboard read-view set, a
command allowlist discipline, and the zero-token Discord-monitoring pattern
are all normative here.

## Status of this memo

**Draft.** No review has occurred. Depends on RFC 0000 and RFC 0001;
references RFCs 0009, 0010, 0012, and 0013 informatively - those
cross-references become normative once the referenced RFCs reach Accepted.

## 1. Introduction

### 1.1 Motivation

Today a typical deployment speaks to humans through chat APIs (for example
Discord), ad-hoc shell scripts, a yet-to-be-built dashboard, and ad-hoc
task files under a configurable IDE hand-off directory (for example
`<ide-config>/tasks/*.md`). Each path was often grown by accident;
each has its own error model, auth assumption, and idea of what a
"message" is. Without an L7 contract, agents below L7 reach into
Discord directly (layer violation), dashboards couple to internal
schemas, operators have no single place to discover which commands
exist, and adding Slack requires rewriting every caller. This RFC
makes L7 a narrow, stable façade: below it, nothing knows whether the
human is on Discord, a terminal, or a browser tab.

### 1.2 Scope

- The five core operations every L7 surface **MUST** expose or reject.
- The five canonical surfaces and their transport/encoding pairings.
- The channel taxonomy used across chat and chat-mirrored surfaces.
- Authentication and rate-limiting requirements per surface.
- The stable dashboard read-view set with a JSON response envelope.
- The command allowlist discipline and required event emissions.
- The zero-token Discord-monitoring pattern as an L7 <-> agent bridge.
- What L7 itself emits into the observability plane.

### 1.3 Non-goals

- **CLI internals** - verb set and flag grammar are RFC 0009's concern.
- **Event envelope shape** - delegated to RFC 0010.
- **Message envelope shape** - delegated to RFC 0012.
- **Policy rule language** - delegated to RFC 0013.
- **Internal DB schema** - dashboards expose a stable projection; the
  underlying store is free to evolve.

### 1.4 Terminology

Uses RFC 2119 keywords per RFC 0000 §1.3. Additionally:

- **Surface** - one concrete L7 implementation (e.g. the Discord
  adapter). A surface **MAY** implement any subset of the five core
  operations; it **MUST** declare which.
- **Channel** - a named pub/sub topic. Channels are surface-agnostic;
  one logical channel **MAY** be realized on multiple surfaces.
- **View** - a named, stable read-projection over system state.
- **Command** - an imperative operator action routed through L7.
- **Actor** - the identity that initiated a message or command.

## 2. Requirements

- **REQ-1 (MUST):** Every L7 surface **MUST** expose a declarative
  manifest listing its supported core operations, its transport and
  encoding, its authentication model, and its rate limits.
- **REQ-2 (MUST):** Every chat message crossing L7 (in or out) **MUST**
  carry the RFC 0012 envelope (`from`, `to`, `ts`, `trace_id`,
  `provenance`). Payload is Markdown; the envelope is YAML frontmatter
  for file-based surfaces or an HTTP header (`X-Agent-Envelope`, JSON)
  for HTTP surfaces.
- **REQ-3 (MUST):** Every `command` invocation **MUST** be checked
  against an allowlist before dispatch. The allowlist is declared in
  `config/layers/L7-interface.yaml` under `commands.allowed[]`.
- **REQ-4 (MUST):** Every `command` invocation - successful, denied, or
  errored - **MUST** emit exactly one RFC 0010 event with `layer=L7`,
  `op=command`, `actor=<origin identity>`, and `outcome ∈ {success,
  denied, error, deduped}`.
- **REQ-5 (MUST):** Every outbound adapter **MUST** honour the upstream
  provider's rate limit (e.g. Discord's 5 msg/s per channel and 50
  req/s per bot). Exceeding the limit **MUST** produce exponential-
  backoff retry, never silent message loss.
- **REQ-6 (MUST):** Any webhook surface that triggers a `command`
  inbound **MUST** verify an HMAC signature over the raw request body.
  The shared secret is stored per RFC 0009's secret-management section.
- **REQ-7 (MUST):** Outbound webhooks **MUST** carry an
  `Idempotency-Key` header (convention per RFC 0003) and retry with
  exponential backoff (1 s, 2 s, 4 s, 8 s, 60 s; <= 5 attempts).
- **REQ-8 (MUST):** Dashboard read-view responses **MUST** use the
  envelope `{ "data": …, "meta": {…}, "error": null }` on success and
  `{ "data": null, "meta": {…}, "error": { "code", "message", "details" }}`
  on failure. `meta` **MUST** include `ts`, `version`, and `trace_id`.
- **REQ-9 (SHOULD):** Dashboard reflow rate **SHOULD** be capped at one
  push per 10 s per SSE subscriber. Live updates **SHOULD** be pushed
  via SSE rather than client polling.
- **REQ-10 (SHOULD):** A channel name **SHOULD** be kebab-case,
  **SHOULD** begin with a domain prefix (`agent-*`, `campaign-*`,
  `system-*`, or a top-level singleton from §3.8), and **SHOULD** be
  <= 32 characters (Discord's channel-name cap).
- **REQ-11 (SHOULD):** The Chat surface **SHOULD** default to the
  zero-token polling pattern (§3.10) rather than hold a Gateway
  WebSocket open continuously. A persistent WebSocket **MAY** be used
  when sub-minute latency is required.
- **REQ-12 (MAY):** A surface **MAY** implement only a subset of the
  five operations. The manifest **MUST** state the subset explicitly.

## 3. Design

### 3.1 Transport

Per RFC 0001 §8 row 0008, L7 uses a composite default - each surface
picks the transport appropriate to its locality and cardinality:

| Surface      | Transport                                                   |
|--------------|-------------------------------------------------------------|
| Chat         | Discord REST (HTTP/1.1 + JSON) outbound; 5-minute HTTP poll OR Gateway WebSocket inbound |
| Dashboard    | HTTP/1.1 + JSON for read views; HTTP + SSE for live feeds   |
| CLI          | STDIO over operator shell (see RFC 0009)                    |
| Webhooks IN  | HTTP/1.1 + JSON + HMAC header                               |
| Webhooks OUT | HTTP/1.1 + JSON + `Idempotency-Key` header                  |
| Skills       | File-drop under configurable paths (for example `<ide-config>/tasks/` and `<ide-config>/handoffs/`); Markdown + YAML frontmatter (RFC 0012) |

No surface invents a custom binary protocol; cross-org surfaces go over
HTTP; local-async surfaces use file-drop; CLI uses STDIO.

### 3.2 Encoding

| Author                  | Encoding                                       |
|-------------------------|------------------------------------------------|
| Machine-to-machine body | JSON                                           |
| Machine event stream    | NDJSON over SSE (`text/event-stream`)          |
| Human chat content      | Markdown inside the RFC 0012 envelope          |
| Surface manifest        | YAML under `config/layers/L7-interface.yaml`   |
| Skill task file         | Markdown with YAML frontmatter                 |

### 3.3 RPC shape

L7 exposes three shapes, one per use-case; all five operations fit one:

```
+---------------------------------------------------------------------+
|                L7 INTERFACE - CORE OPERATIONS                       |
|                                                                     |
|   L3/L4/L5 - publish --+        +-- subscribe -- L3/L4/L5 (readers) |
|                        v        ^                                   |
|                 [ channel registry + pub/sub bus ]                  |
|                        ^        v                                   |
|   +----- query --------+        +-- notify ------+                  |
|   |                    |        |                |                  |
|   |  +--- command -----+        +-----+          |                  |
|   |  |                                |          |                  |
|   v  v                                v          v                  |
|  Chat    Dashboard    CLI    Webhooks IN   Webhooks OUT   Skills    |
| (Discord)(HTTP+SSE)(agentctl)(HTTP+HMAC)   (HTTP+idem)    (files)   |
|                                                                     |
|  Shapes: pub/sub (publish, subscribe) · request/response (query,    |
|          command, notify) · file-drop (Skills).                     |
+---------------------------------------------------------------------+
```

### 3.4 Operations

```python
publish(channel: str, msg: Message) -> None
    # Fan-out to every subscriber of `channel`. `channel` MUST match one
    # of the §3.8 taxonomy; `msg` MUST carry the RFC 0012 envelope.

subscribe(channel: str, handler: Callable[[Message], None]) -> Subscription
    # At-least-once delivery; idempotency is the handler's responsibility.

query(view: str, params: dict) -> Snapshot
    # Read-only projection; `view` MUST match a §3.9 stable view.
    # Result is wrapped in the REQ-8 envelope.

command(action: str, args: dict, actor: Identity) -> Result
    # `action` MUST appear in the allowlist. Returns {ok, outcome, event_id}.

notify(user_or_group: str, level: str, msg: str) -> None
    # level ∈ {"info","warn","error","page"}. Best-effort - not an audit substitute.
```

Surface x operation support matrix:

| Operation   | Chat        | Dashboard    | CLI         | Webhooks IN | Webhooks OUT | Skills      |
|-------------|-------------|--------------|-------------|-------------|--------------|-------------|
| `publish`   | yes          | yes (SSE)     | -           | -           | yes           | -           |
| `subscribe` | yes          | yes (SSE)     | yes (`tail`) | -           | -            | yes (poll)   |
| `query`     | yes (slash)  | yes           | yes          | -           | -            | -           |
| `command`   | yes (mention)| yes (auth'd)  | yes          | yes (HMAC)   | -            | yes (via IDE skills) |
| `notify`    | yes          | yes (toast)   | yes (stderr) | -           | yes           | -           |

### 3.5 Data model

Message (chat payload):

```yaml
from:        <actor id>
to:          <channel or user>
ts:          <ISO 8601 UTC>
trace_id:    <opaque>
provenance:  llm | tool | human | cron
level:       info | warn | error | page   # optional, default info
reply_to:    <message_id>                  # optional
---
<Markdown body>
```

Snapshot (query result) and Result (command outcome):

```json
// Snapshot
{ "data": { /* view-specific */ },
  "meta": { "ts": "2026-04-24T20:00:00Z", "version": "v1",
            "trace_id": "abc123", "view": "campaigns", "duration_ms": 12 },
  "error": null }

// Result
{ "ok": true, "outcome": "success", "event_id": "evt_01HV9Z...",
  "message": "Campaign 'daily-briefing' activated.",
  "details": { /* action-specific */ } }
```

### 3.6 Error model

| Category           | HTTP   | CLI exit | Caller action                        |
|--------------------|--------|----------|--------------------------------------|
| `validation_error` | 400    | 2        | Retry with corrected input           |
| `auth_error`       | 401/403| 77       | Fix credentials                      |
| `not_found`        | 404    | 3        | Verify target                        |
| `rate_limited`     | 429    | 75       | Back off and retry                   |
| `policy_denied`    | 403    | 78       | Escalate (RFC 0013)                  |
| `upstream_error`   | 5xx    | 69       | Adapter retries per §3.7             |
| `internal_error`   | 500    | 70       | Inspect logs                         |

### 3.7 Concurrency & ordering

- **Per-channel FIFO.** `publish()` calls for the same channel **MUST**
  be delivered in call order. Cross-channel order is not guaranteed.
- **Command idempotency.** A 30 s window keyed by `(actor, action,
  hash(args))`; duplicate inside the window **MUST** return the original
  `event_id` with `outcome=deduped`.
- **Outbound webhook retries.** Exponential backoff with jitter per
  REQ-7; duplicate `Idempotency-Key` **MUST** be a no-op at the receiver.
- **Rate limiting.** Per-surface token buckets (§3.12).

### 3.8 Channel taxonomy

L7 formalizes today's Discord channel set as surface-agnostic pub/sub
topics. A channel exists independent of where it is rendered.

| Channel              | Purpose                                       | Who writes                          | Who reads             |
|----------------------|-----------------------------------------------|-------------------------------------|-----------------------|
| `town-square`        | Published findings (human-facing summaries)   | L3 Analyst via `publish`            | Everyone              |
| `proposals`          | Cortex informed-then-act stream (veto window) | L5 Cortex                           | Humans (veto window)  |
| `evolution`          | Applied changes, mirrored from `CHANGELOG.md` | L5 via CHANGELOG mirror             | Humans (audit)        |
| `incidents`          | Errors, degraded health                       | L4 Conductor + cross-cutting probes | On-call               |
| `bookmark-digest`    | User-shared bookmarks inbound                 | Humans                              | L3 Researcher         |
| `daily-briefing`     | Campaign output                               | L3 Analyst                          | Humans                |
| `general`            | Operator chat <-> IDE task bridge             | Humans                              | L7 IDE-task adapter   |
| `agent-activity`     | Per-agent heartbeat                           | L4/L3                               | Humans (live)         |
| `system-alerts`      | Health probes exceeding thresholds            | Observability plane                 | On-call               |

Names **MUST** match `^[a-z][a-z0-9-]{0,31}$` (REQ-10). The channel
registry is declared in `config/layers/L7-interface.yaml`:

```yaml
channels:
  - name: town-square
    description: Published findings (human-facing)
    writers: [role:analyst]
    readers: ["*"]
    surfaces: [discord, dashboard]
  - name: proposals
    writers: [role:cortex]
    readers: [role:operator]
    surfaces: [discord]
    veto_window_s: 3600
  # …
```

### 3.9 Dashboard query views

The dashboard **MUST** expose the following stable read views. These
views are the contract; the underlying store **MAY** change without
bumping `meta.version` so long as the projection is preserved.

| Route                                                      | Purpose                                      |
|------------------------------------------------------------|----------------------------------------------|
| `GET /api/campaigns`                                       | List all campaigns with status + last run    |
| `GET /api/campaign/<name>`                                 | Detail, trend over time, recent conclusions  |
| `GET /api/campaign/<name>/conclusion/<filename>`           | Raw markdown conclusion (`text/markdown`)    |
| `GET /api/events?since=<iso>&layer=<L?>&limit=<n>`         | Observability window (paged NDJSON)          |
| `GET /api/health`                                          | Aggregated per-layer health snapshot         |
| `GET /api/channels`                                        | Channel registry + recent message counts     |
| `GET /api/channel/<name>?since=<iso>&limit=<n>`            | Message history for a channel                |
| `GET /api/channel/<name>/stream` (SSE)                     | Live feed for a channel                      |
| `GET /api/commands`                                        | Allowlisted commands + schemas               |
| `POST /api/command` (auth'd)                               | Invoke a command (body: `{action, args}`)    |

Every response body uses REQ-8's envelope.

### 3.10 Zero-token Discord-monitoring pattern

A representative path using `infrastructure/scripts/chat-monitor.sh` is
formalized as the
**default Chat-inbound adapter**. The design holds no Gateway
WebSocket and invokes no LLM on the polling path:

```
cron */5m -> chat-monitor.sh  (GET messages?after=<last_id>, filter @bot)
                |
                v
         chat-to-ide-task.sh  (writes <ide-config>/tasks/<ts>_<user>_<id>.md
                |                   with RFC 0012 envelope + system snapshot)
                v
         IDE agent automation (hooks or manual)
                |  reads task, analyzes state, drafts reply
                v
         respond-to-chat.sh  (POST /channels/<id>/messages, replies to original)
```

Properties: **zero LLM tokens** on the polling path; **async** up to
the cron interval (acceptable for operator chat); **free audit trail**
(every task is a file); **natural back-pressure** from the cron
period. A deployment **MAY** replace the poll with a Gateway WebSocket
when sub-minute latency is required; the file-drop contract to the IDE
bridge is unchanged.

### 3.11 Authentication

| Surface      | Auth                                                             |
|--------------|------------------------------------------------------------------|
| Chat         | provider token under `config/secrets/`; managed per RFC 0009 |
| Dashboard    | **Local-only by default** (binds loopback and a non-privileged port, for example `127.0.0.1:8080`); optional bearer token via `L7-interface.yaml` in a future minor amendment |
| CLI          | OS user identity on single-host; multi-user -> RFC 0009 `sudo`-style gating |
| Webhooks IN  | **HMAC-SHA256** of raw body, `X-Signature-256: sha256=<hex>`; shared secret per endpoint under `config/secrets/` |
| Webhooks OUT | No inbound auth; provides its own `Idempotency-Key` and optional mTLS when receiver requires |
| Skills       | Inherits IDE editor identity; `provenance = "human"` for commands emitted from an operator IDE session |

Secrets never appear in YAML under `config/layers/`; they live only
under `config/secrets/` with `0600` permissions. Rotation is a
`config/secrets/` edit + adapter restart.

### 3.12 Rate limiting

Every outbound adapter **MUST** honour upstream limits (REQ-5):

- **Discord:** per-channel (5 msg/s) and per-bot (50 req/s) token
  buckets; **MUST** respect Discord's `X-RateLimit-*` response headers
  and `Retry-After`.
- **Dashboard:** server caps reflow to 1 push/10 s per SSE subscriber
  (REQ-9); lagging clients get a snapshot on reconnect.
- **Webhooks OUT:** per-endpoint circuit breaker opens after 3
  consecutive `upstream_error`s; closes after a 30 s half-open probe.
- **Webhooks IN:** body <= 256 KiB (else `413`); per-source IP <= 60
  req/min.
- **Chat publish fan-in:** internal throttle so a burst of agent output
  never exceeds Discord's budget; overflow is batched into a digest.

### 3.13 Command allowlist

Every `command` invocation **MUST** resolve `action` to a row in the
allowlist or be rejected with `policy_denied`.

```yaml
# config/layers/L7-interface.yaml (excerpt)
commands:
  allowed:
    - action: campaign.activate
      description: Activate a mission
      surfaces: [chat, dashboard, cli]
      args_schema: config/schemas/command-campaign-activate.schema.json
      roles: [operator]
    - action: campaign.deactivate
      roles: [operator]
    - action: cortex.pause
      surfaces: [chat, cli]
      roles: [operator, on-call]
    - action: cortex.resume
      roles: [operator, on-call]
    - action: agent.invoke
      surfaces: [cli]
      roles: [operator]
```

Actions outside the allowlist **MUST** be rejected at L7; they never
reach L3/L4. Adding a command is a configuration change per RFC 0009
*and* a policy review per RFC 0013. L7 does not evaluate the role model
itself; it consults the policy check exposed by RFC 0013.

### 3.14 Versioning

- Surface manifests carry `apiVersion: agent-os/v1` per RFC 0009.
- Dashboard read views are versioned by `meta.version`. Additive
  changes keep the version; breaking changes increment it and the
  server serves both versions for two release cycles.
- Channel names are stable identifiers; renaming a channel is breaking
  and **MUST** be accompanied by an alias for one release cycle.

## 4. Operational considerations

### 4.1 Observability

L7 emits RFC 0010 events at each of:

| Trigger                  | `op`         | Key tags                                |
|--------------------------|--------------|-----------------------------------------|
| Message published        | `publish`    | `channel`, `surface`, `provenance`      |
| Subscriber delivery      | `deliver`    | `channel`, `subscriber`, `outcome`      |
| Command invoked          | `command`    | `action`, `actor`, `outcome`, `surface` |
| Dashboard request served | `query`      | `view`, `status_code`, `duration_ms`    |
| Webhook inbound          | `webhook_in` | `endpoint`, `signature_ok`, `action`    |
| Webhook outbound         | `webhook_out`| `endpoint`, `attempt`, `outcome`        |
| Rate-limit throttle      | `throttle`   | `surface`, `bucket`, `sleep_ms`         |

L7 **MUST** propagate an incoming `trace_id` when present and mint a
new one otherwise.

### 4.2 Configuration

Configuration lives in `config/layers/L7-interface.yaml` (RFC 0009).
Hot-reloadable keys:

- `channels[]` - add/rename (with alias)/retire.
- `commands.allowed[]` - add/retire actions.
- `surfaces.chat.rate_limit_msg_per_s` - outbound throttle.
- `surfaces.dashboard.reflow_max_hz` - SSE pacing cap.
- `surfaces.webhooks.in.trusted_sources[]` - IP/hostname allow.

Changing a transport (e.g. switching chat from Discord to Slack)
requires a restart of the affected adapter.

### 4.3 Failure modes

| Condition                        | Behaviour                                                 |
|----------------------------------|-----------------------------------------------------------|
| Upstream chat provider down      | Adapter buffers <= 1 MiB; drops oldest beyond; emits `upstream_error` |
| Dashboard server crashes         | SSE clients reconnect within 5 s, receive a full snapshot |
| Allowlist check fails            | `policy_denied` returned; event emitted; no downstream call |
| Webhook IN HMAC mismatch         | `401 auth_error`; event emitted; no downstream call       |
| IDE task-handoff dir full        | Writer blocks briefly then `internal_error`; `system-alerts` fires |
| Rate-limit max retries exceeded  | `rate_limited` emitted; message dropped                   |
| Policy engine unavailable        | **Fail closed:** all commands denied until policy recovers |

### 4.4 Health probe

Each surface **MUST** expose `health()` returning the shape from
`ARCHITECTURE-LAYERS.md` §3a.2 (`status`, `message`, `checks[]`,
`last_ok`, `last_fail`).

## 5. Security considerations

- **Input validation.** `command.args` **MUST** validate against the
  JSON Schema in the allowlist row; unvalidated commands are `validation_error`.
- **Resource limits.** Webhook IN body <= 256 KiB; chat publish <= 4000
  chars (Discord limit); dashboard SSE per-subscriber buffer <= 1 MiB.
- **Trust boundaries.**
  - Discord is **cross-org, semi-trusted.** Any guild user can post
    arbitrary text. L7 **MUST** treat inbound content as untrusted and
    refuse `command` dispatch unless the message's `actor` has the
    requested role per the allowlist.
  - The Dashboard binds to **loopback only by default.** Binding to a
    non-loopback address requires `surfaces.dashboard.bind_host` *and*
    a bearer-token configuration; a bare public bind without auth
    **MUST** fail startup validation.
  - The CLI trusts the OS user; multi-user deployments require RFC 0009
    `sudo`-style gating.
- **Provenance tagging.** Every message and event carries `provenance
  ∈ {llm, tool, human, cron}` per RFC 0012. Surfaces **MUST** set
  `provenance="human"` for operator-originated actions.
- **Secret hygiene.** No secrets under `config/layers/`; only
  `config/secrets/` with `0600` permissions (RFC 0009).
- **HMAC timing.** Signature verification uses constant-time comparison.
- **Command replay.** The 30 s idempotency window prevents a replayed
  Discord message from double-triggering; every replay **MUST** emit
  `command` with `outcome=deduped`.

## 6. Alternatives considered

- **Slack instead of Discord.** Adapter choice; equivalently capable
  API (`chat.postMessage`, Events API with HMAC). The §3.8 taxonomy is
  name-compatible. Choosing Slack changes `surfaces.chat` and nothing
  else; the zero-token pattern maps directly to Events API + HTTP-mode
  Bolt.
- **GraphQL for the dashboard.** Rejected for the same reasons RFC 0001
  §13 rejected it: our projections are a small fixed set, well-served
  by REST. GraphQL would add a schema registry, resolvers, and N+1
  subtleties for no current benefit.
- **Persistent Discord Gateway WebSocket.** Rejected as *default*. The
  Gateway earns its keep when sub-minute latency is required; it costs
  a continuously-running process. Polling every 5 minutes from cron is
  strictly cheaper for a local-agent deployment. A deployment **MAY**
  flip `surfaces.chat.mode: gateway` without changing the contract above.
- **No dashboard, chat-only.** Rejected. Chat is a poor medium for
  trend reading: reconstructing a 7-day score curve by scrolling a
  channel is strictly worse than a line chart. Dashboard and chat are
  complementary, not substitutable.
- **Embed the CLI in L7.** Rejected. `agentctl` spans all layers. It
  needs its own RFC (0009) so that e.g. `agentctl config set
  L1.router...` is a Control-Plane concern. This RFC references L7's
  *reflection* of CLI verbs (an L7 `command` via `agentctl` still emits
  one L7 event) but does not define the verb set.

## 7. Mapping to reference implementations

| Concept here                 | Illustrative artefact (repo path)                                    | Status |
|------------------------------|----------------------------------------------------------------------|--------|
| Chat publish (outbound)      | `infrastructure/scripts/post.sh` *(planned)*                         | missing |
| Channel mirror               | `infrastructure/scripts/mirror.sh` *(planned)*                       | missing |
| Chat inbound polling         | `infrastructure/scripts/chat-monitor.sh`                             | matches §3.10 |
| Task-file hand-off           | `infrastructure/scripts/chat-to-ide-task.sh`, `<ide-config>/tasks/`   | matches Skills surface |
| Chat reply (outbound reply)  | `infrastructure/scripts/respond-to-chat.sh`                          | needs envelope enrichment |
| Dashboard server             | `infrastructure/dashboard/server.py` *(planned)*                     | missing |
| Dashboard UI                 | `infrastructure/dashboard/static/index.html` *(planned)*             | missing |
| IDE skill entry point        | `<ide-config>/skills/<skill-name>/SKILL.md` (vendor-specific layout)   | compliant |
| Zero-token narrative         | zero-token polling pattern in §3.10                                  | informational source |
| Channel registry             | `config/layers/L7-interface.yaml` *(planned)*                        | not yet centralized |
| Command allowlist            | *(none - currently ad-hoc shell)*                                    | missing |
| Event emission               | scattered (`tick.log`, `scores.db`)                                  | unify with RFC 0010 |
| Health probe                 | *(none)*                                                             | implement §4.4 |

Gap-closure work:

1. Lift the chat channel set into `config/layers/L7-interface.yaml`
   as the canonical registry.
2. Build `infrastructure/dashboard/server.py` exposing the §3.9 views
   with the REQ-8 envelope.
3. Introduce `infrastructure/scripts/post.sh` and `mirror.sh` as thin
   adapters that publish per channel *name* (not per Discord ID).
4. Gate every `respond-to-chat.sh` call from IDE automation behind an
   allowlist + policy check.
5. Wire L7 emissions into the RFC 0010 event bus once that RFC lands.
6. Implement `health()` per surface.

## 8. Reference implementation

None yet. The three scripts in §7 rows 3-5 form a **partial** reference
for the Chat and Skills surfaces; the Dashboard surface has no
in-tree reference yet. A Flask/FastAPI server bound to loopback on a
non-privileged port (for example `127.0.0.1:8080`) is a reasonable first
cut. A conforming
implementation **MUST** ship: the channel registry loader, a Chat
adapter covering all five operations, a Dashboard server covering
`query` + `subscribe`, the command allowlist + policy check + event
emission, and `health()` per surface.

## 9. Open questions

1. **CLI authentication on multi-user hosts.** Defer to RFC 0009.
2. **Dashboard bearer-token scheme.** Defer to a future minor
   amendment; single-operator deployment does not yet justify it.
3. **Webhook receiver discovery.** Should `/api/webhooks` publicly list
   inbound endpoints? Leaning hidden by default.
4. **Two-step confirm for destructive commands.** Likely needed; folded
   into a follow-up once real destructive commands exist.
5. **Channel visibility scopes.** Binary writer/reader today vs.
   explicit classes (`public | operator | on-call`) - v2 concern.
6. **Skill task-file schema.** Frontmatter is ad-hoc Markdown today;
   formalize here or in an IDE-vendor profile - undecided.

## 10. References

- **RFC 0000** - Process and template.
- **RFC 0001** - Interface design principles; §8 row 0008 sets L7 defaults.
- **RFC 0003** / **0009** / **0010** / **0012** / **0013** - forthcoming/reserved.
- `docs/ARCHITECTURE-LAYERS.md` - L7 role, three-plane model.
- RFC 0008 §3.10 - zero-token polling narrative.
- [Discord - rate limits](https://discord.com/developers/docs/topics/rate-limits).
- [SSE - W3C](https://html.spec.whatwg.org/multipage/server-sent-events.html).
- [HMAC - RFC 2104](https://www.rfc-editor.org/rfc/rfc2104).

## Appendix A - Worked example

A trace of `command("campaign.activate", {"name": "daily-briefing"},
actor=…)` originating from a Discord mention.

### A.1 Trigger - operator in `#general`

> `@agent please activate daily-briefing for tomorrow morning`

Message ID `1234567890123456789`, author `operator-alice`, channel
`general`.

### A.2 Poll + file drop - `chat-monitor.sh` -> `chat-to-ide-task.sh`

Cron-triggered poll picks up the mention and writes
`<ide-config>/tasks/2026-04-24_20-00-00Z_operator-alice_1234....md`:

```markdown
---
type: discord_message_task
from: discord:operator-alice
to: L7-ide-task-adapter
ts: 2026-04-24T20:00:00Z
trace_id: 01HV9ZABCDEF
provenance: human
message_id: 1234567890123456789
---

# Discord Message from @operator-alice

**Message:** @agent please activate daily-briefing for tomorrow morning

## Your Task
1. Classify intent -> command (campaign.activate).
2. Invoke: agentctl command campaign.activate --args '{"name":"daily-briefing"}'
3. Post confirmation; mark complete.
```

L7 emits `{layer=L7, op=webhook_in, actor=discord:operator-alice,
outcome=success, tags={channel:general}}` on trace `01HV9ZABCDEF`.

### A.3 IDE automation picks up the task and calls `agentctl`

Fired by the IDE hook configuration (for example `hooks.json`):

```bash
agentctl command campaign.activate \
    --args '{"name":"daily-briefing"}' \
    --actor discord:operator-alice \
    --trace 01HV9ZABCDEF
```

### A.4 `agentctl` -> L7 `command` dispatch

`agentctl` resolves the action in `config/layers/L7-interface.yaml`
(`surfaces: [chat, dashboard, cli]`, `roles: [operator]`), validates
`args` against the JSON Schema, consults RFC 0013 policy
(`discord:operator-alice ∈ role:operator` -> OK), and dispatches to L6:
`mission.activate("daily-briefing")`. L6 updates the manifest.

### A.5 Event emission - RFC 0010

```json
{"ts":"2026-04-24T20:00:05Z","trace_id":"01HV9ZABCDEF","layer":"L7",
 "op":"command","actor":"discord:operator-alice","outcome":"success",
 "duration_ms":128,"provenance":"human",
 "inputs":{"action":"campaign.activate","args":{"name":"daily-briefing"}},
 "outputs":{"activated":true,"manifest":"campaigns/daily-briefing/campaign.yaml"},
 "tags":{"surface":"chat","command_allowed":true,"policy":"allow"}}
```

### A.6 Confirmation reply + audit

```bash
respond-to-chat.sh \
    "yes Activated campaign 'daily-briefing'. Next run: 2026-04-25T08:00:00Z." \
    1234567890123456789
```

`POST /channels/<general>/messages` threads the reply under the
original mention. L7 emits one final `{op=publish,
tags={channel:general, reply_to:1234..., surface:chat}}` event.
The IDE marks the task file complete (for example suffix `.done`).
`GET /api/events?trace_id=
01HV9ZABCDEF` returns all four events in order - a complete audit from
Discord mention -> command -> activation -> confirmation in one query.

## Appendix B - Glossary

See RFC 0000 Appendix B and RFC 0001 Appendix B. Additionally:

- **Surface manifest** - the entry in `config/layers/L7-interface.yaml`
  describing one surface.
- **Allowlist** - the enumerated, configurable set of `action` strings
  an L7 surface is permitted to dispatch.
- **Reflow** - a server-pushed update to a dashboard view (via SSE);
  the unit of rate limiting on live read-views.
- **Veto window** - interval during which humans may reject a Cortex
  proposal on the `proposals` channel before it auto-applies.

## Appendix C - Changelog

| Date       | Change                                                             |
|------------|--------------------------------------------------------------------|
| 2026-04-24 | Initial draft. Five core operations + five surfaces + channel taxonomy + zero-token pattern + dashboard read views + command allowlist. |
