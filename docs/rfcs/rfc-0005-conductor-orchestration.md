# RFC 0005 - Conductor Orchestration Primitives

| Field         | Value                                       |
|---------------|---------------------------------------------|
| Number        | 0005                                        |
| Title         | Conductor Orchestration Primitives          |
| Status        | Draft                                       |
| Type          | Standards Track                             |
| Layer / Plane | L4 (Operational)                            |
| Author        | Agent-OS maintainers                        |
| Created       | 2026-04-24                                  |
| Updated       | 2026-04-24                                  |
| Supersedes    | -                                           |
| Superseded-by | -                                           |
| Requires      | RFC 0000, RFC 0001; references RFC 0004, RFC 0010, RFC 0012 |
| Companion     | `../ARCHITECTURE-LAYERS.md` §3 (L4), §4.4   |

## Abstract

This RFC specifies the L4 **Conductor** interface for Agent-OS. The
Conductor decides *when* and *where* work happens and moves typed
envelopes between agents. It does not decide *what* the work is (L6) or
*how* to do it (L3). This RFC defines nine orchestration primitives -
`dispatch`, `schedule`, `pipe`, `lock`, `barrier`, `gate`, `fan_out`,
`fan_in`, and pub/sub `channel` - their filesystem-based realization,
the coordination directory layout, retry and circuit-breaker semantics,
the health probe, and the events the Conductor emits to the
observability bus. Conforming implementations of L4 can be driven by
any conforming L6 and will drive any conforming L3 unchanged.

## Status of this memo

Draft, authored 2026-04-24. Derived from `ARCHITECTURE-LAYERS.md` §3 L4
and the default choices in RFC 0001 §8 row 0005. References schemas
owned by RFCs 0004, 0010, and 0012 (all TBD).

## 1. Introduction

### 1.1 Motivation

Today, the reference stack often conflates three responsibilities in
`infrastructure/scripts/tick.sh`: scheduled dispatch (L4), per-tick
agent round-robin (L4), and evolution triggering (L5). The evolution
trigger leak is called out in `ARCHITECTURE-LAYERS.md` §3 L4 as a
layering cheat. Without a written contract, a second implementation
would reinvent the directory conventions, lock semantics, and retry
policy and silently diverge. This RFC writes them down so any
conforming L6 author, L3 author, or reviewer can reason about
orchestration without reading shell scripts.

### 1.2 Scope

- The nine orchestration primitives and their operational semantics.
- The coordination filesystem layout (dropboxes, channels, handoff).
- File naming, envelope carriage, idempotency, and dedup rules.
- Lock semantics on POSIX `flock`, including stale-lock recovery.
- The cron-based scheduler and its single tick entry point.
- Retry policy, dead-lettering, and circuit-breaker declaration.
- The `health()` contract.
- Events emitted to the Observability Plane (RFC 0010).

### 1.3 Non-goals

- **Mission semantics.** Success-or-failure of a campaign is L5/L6.
- **Agent internals.** See RFC 0004.
- **Evolution scheduling.** L5 has its own scheduler (RFC 0006); the
  L4 tick **MUST NOT** trigger evolution directly.
- **Cross-host orchestration.** Single-box deployment only in this
  revision.
- **Exactly-once delivery.** At-least-once with slug-based idempotency;
  consumers are responsible for duplicate detection beyond that.

### 1.4 Terminology

RFC 2119 keywords are used per RFC 0000 §1.3. In addition:

- **Dropbox** - a directory `coordination/dropbox/<agent>/` treated as
  an inbox; writes are atomic file renames, reads are `find`-style scans.
- **Channel** - a directory `coordination/channels/<topic>/` treated as
  a pub/sub topic; multiple producers append, multiple consumers tail.
- **Envelope** - the message header defined in RFC 0012 (YAML
  frontmatter + Markdown body).
- **Tick** - one invocation of the top-level `tick.sh` heartbeat, which
  runs every N minutes via cron (default N=10).
- **Lease** - a time-bounded reservation of a named resource, released
  on expiry or explicit `release`.
- **Slug** - the stable tail of a filename used for idempotency
  (e.g. `daily-briefing-2026-04-24`).
- **Dead-letter directory** - `coordination/dropbox/<agent>/.deadletter/`
  where messages that exceed retry limits are quarantined.

## 2. Requirements

Normative behavior of conforming L4 implementations.

- **REQ-1 (MUST).** Expose the nine primitives enumerated in §3.4 with
  the semantics specified there.
- **REQ-2 (MUST).** Encode every moved message using the RFC 0012
  envelope schema.
- **REQ-3 (MUST).** Name message files
  `<YYYYMMDDTHHMMSSZ>_<sender>_<type>_<slug>.md` - UTC timestamp (no
  colons), kebab-case sender, `<type> ∈ {task,result,event,proposal}`,
  slug kebab-case <= 40 chars.
- **REQ-4 (MUST).** Write new messages via atomic rename (`write
  .tmp -> fsync -> rename`) so consumers never observe torn files.
- **REQ-5 (MUST).** Consumers mark a message processed by renaming to
  `<original>.done`. The Conductor **MUST NOT** delete messages on
  behalf of a consumer.
- **REQ-6 (MUST).** Two files sharing a `<type>_<slug>` tail in the
  same dropbox are duplicates: **MUST** refuse a second dispatch while
  the first is pending; **MAY** overwrite if the new envelope carries
  a newer `ts` and identical `trace_id`.
- **REQ-7 (MUST).** Mutual exclusion **MUST** use advisory `flock(2)`
  on `/tmp/agent-os-<resource>.lock`.
- **REQ-8 (MUST).** Each lock acquire **MUST** record owner PID and
  ISO-8601 `acquired_at` inside the lock file for stale detection.
- **REQ-9 (SHOULD).** Treat a lock whose PID is no longer live as
  stale after `2 x timeout_s`; break on `force=true`.
- **REQ-10 (MUST).** The scheduler **MUST** be driven by a single
  top-level `tick.sh` under POSIX cron (or equivalent systemd timer).
  The tick **MUST** be idempotent; a concurrent tick **MUST** detect
  the first via `flock` on `/tmp/agent-os-tick.lock` and exit
  without side effects.
- **REQ-11 (MUST).** The L4 tick **MUST NOT** call L5 Genome
  primitives (`evaluate`, `hypothesize`, `apply`, `verify`). RFC 0006
  owns the evolution scheduler.
- **REQ-12 (MUST).** Every schedulable artefact **MUST** declare
  `schedule: "<cron expr UTC>"`; the Conductor parses cron in UTC.
- **REQ-13 (MUST).** On consumer crash, the next tick **MUST** either
  retry (<= `max_attempts`) or dead-letter. Default: 3 attempts at
  1m / 5m / 30m backoff.
- **REQ-14 (SHOULD).** Support per-target circuit breakers declared
  in L4 config (RFC 0009). After K failures, skip the target for M
  minutes (default K=3, M=15).
- **REQ-15 (MUST).** Every dispatch, lock acquire/release, circuit
  break, and dead-letter **MUST** emit an RFC 0010 event with
  `layer: "L4"`.
- **REQ-16 (MUST).** Implement `health()` returning at least
  `pending_by_dropbox`, `oldest_pending_age_s`, `scheduler_lag_s`,
  `lock_holders[]`.
- **REQ-17 (MUST).** Topic subscribers **MUST** be registered
  declaratively (file under the channel or L4 config entry), not
  in-process, so they survive Conductor restarts.
- **REQ-18 (SHOULD).** Rate-limit per-topic publish by default
  (1 msg / sender / topic / minute).

## 3. Design

### 3.1 Transport

Per RFC 0001 §8 row 0005: **filesystem, directories-as-queues,
files-as-messages**. Locks are POSIX `flock` on well-known files. No
daemon, no port, no in-memory state that is not reconstructable from
the filesystem. Rationale: inspectable with `ls`/`cat`/`tail -F`/`find`,
survives restarts, adequate for single-box scale. See §6.1 for why not
a broker.

### 3.2 Encoding

**Markdown + YAML frontmatter** per RFC 0012 envelope. Frontmatter
carries `from`, `to`, `ts`, `trace_id`, `provenance`, `type`, `slug`,
and optional `schedule`, `retries`, `deadline`. The body is payload.

```markdown
---
from: orchestrator
to: researcher
ts: 2026-04-24T20:00:00Z
trace_id: t-abc123
parent_trace: t-abc122
provenance: cron
type: task
slug: daily-briefing-2026-04-24
deadline: 2026-04-24T21:00:00Z
retries: 0
---
# Task: daily-briefing
Produce a research briefing on AI news since 2026-04-23.
```

Machine-to-machine state (cron indices, round-robin cursors) is JSON
under `coordination/state/<name>.json`. Human-authored schedules live
in the mission manifest (RFC 0007, YAML).

### 3.3 RPC shape

**File-drop + polling**, with one scheduled tick as the pacemaker.

- Producer writes via atomic rename into a dropbox or channel.
- Consumer `find`s pending files each tick, processes one, renames to
  `.done`.
- Scheduler evaluates every `schedule:` cron expression each tick and
  enqueues matching dispatches.

L4 has no synchronous request/response. A caller that wants a reply
uses `correlation_id` (RFC 0012) and polls its own dropbox.

### 3.4 Operations

Pseudocode signatures; concrete realization in §3.5-§3.12.

```
dispatch(task: Envelope, target: AgentId) -> TaskId
schedule(workflow: Manifest, cron_expr: str) -> JobId
pipe(producer: AgentId, consumer: AgentId) -> PipeId
lock(resource: str, owner: str, timeout_s: int) -> Lease
barrier(events: list[EventRef]) -> None
gate(predicate: Predicate, a: Branch, b: Branch) -> SelectedBranch
fan_out(task: Envelope, targets: list[AgentId]) -> list[TaskId]
fan_in(task_ids: list[TaskId], timeout_s: int) -> list[Result]
channel.publish(topic: str, msg: Envelope) -> MsgId
channel.subscribe(topic: str, handler: Path) -> SubscriptionId
```

### 3.5 Directory conventions

```
coordination/
  +-- dropbox/
  |   +-- <agent>/                # per-agent inbox (1:1, consumer-owned)
  |       +-- 20260424T200000Z_orchestrator_task_daily-briefing.md
  |       +-- 20260424T200000Z_orchestrator_task_daily-briefing.md.done
  |       +-- .deadletter/        # quarantined after max_attempts
  +-- channels/                   # pub/sub topics (N:M)
  |   +-- tasks/                  # dispatched tasks awaiting collection
  |   +-- proposals/              # cortex's informed-then-act stream (L5)
  |   +-- evolution/              # accepted generations
  |   |   +-- CHANGELOG.md        # append-only roll-up
  |   +-- incidents/              # errors, degraded health
  |   +-- town-square/            # broadcast summaries
  +-- handoff/                    # cross-generation state
  +-- state/                      # machine-written indices (JSON)
      +-- tick-counter.json
      +-- circuit-breakers.json
      +-- agent-rr.json
```

Each channel **MUST** carry an append-only `CHANGELOG.md` roll-up.
`state/` is rebuildable from the rest of `coordination/` and **MAY**
be deleted without data loss.

### 3.6 File naming and deduplication

Canonical pattern: `<YYYYMMDDTHHMMSSZ>_<sender>_<type>_<slug>.md`,
where timestamp is UTC without colons, sender is kebab-case,
`<type> ∈ {task, result, event, proposal}`, and slug <= 40 chars is
the idempotency key.

Dedup (REQ-6): two files with the same `<type>_<slug>` tail in the
same dropbox are the same logical message. A dispatcher about to
write a duplicate **MUST** scan for `*_<type>_<slug>.md` (not
`.done`); if present it **MUST** emit `dispatch.deduplicated` and
return the existing `TaskId`, and **MAY** overwrite via atomic
rename iff the new envelope carries a newer `ts` and identical
`trace_id`.

### 3.7 Scheduler

Cron-based, UTC, one top-level tick. Every schedulable artefact
declares `schedule: "<cron expr>"`. The tick script
(`infrastructure/scripts/tick.sh`) does only:

1. Acquire `flock` on `/tmp/agent-os-tick.lock`.
2. `git pull --rebase --quiet` (optional multi-host sync).
3. Probe L1 health; if down, emit `tick.skipped` and exit.
4. Call the cron-matcher to evaluate schedules and enqueue tasks.
5. Run one round-robin agent per tick (bounded GPU budget).
6. Run channel adapters (e.g. Discord intake/mirror).
7. Commit `coordination/` changes.
8. Emit `tick.completed`.

Under REQ-11, the tick **MUST NOT** call `cortex/run.sh` or any L5
entry point; it **MAY** only `dispatch` an envelope to Cortex's
dropbox, and the L5 Genome scheduler (RFC 0006) decides whether Cortex
actually runs.

### 3.8 Pipes

`pipe(A, B)`: A writes into `coordination/dropbox/B/`; B processes;
B writes to its configured next destination. Three chained agents
produce three file-drops:

```
A --drop--> dropbox/B --drop--> dropbox/C --drop--> channel/<topic>
```

A pipe **MUST** persist as a manifest in
`config/layers/L4-conductor.yaml` (RFC 0009), not in process memory.
The Conductor **MAY** coalesce consecutive drops within one tick, but
the audit trail **MUST** still show each hop as a separate file with
its own envelope and `parent_trace`.

### 3.9 Locks

`lock(resource, owner, timeout_s) -> Lease` is realized via `flock(2)`
on `/tmp/agent-os-<resource>.lock`. Lock file contents **MUST**
be:

```
owner=<agent-id>
pid=<caller pid>
acquired_at=<ISO-8601 UTC>
timeout_s=<integer>
```

- `timeout_s` is the *maximum hold time*, not the acquire deadline.
  Held longer -> any caller **MAY** re-`lock(..., force=true)` which
  **MUST** emit `lock.broken` with the prior holder's fields.
- Stale detection (REQ-9): if `kill -0 <pid>` fails, the lock is stale
  and **MAY** be broken without `force=true`. Liveness **MUST** be
  verified on every contested acquire.
- Release: normal path is `flock -u`; POSIX releases on holder exit
  automatically. The Conductor **SHOULD** zero the lock file on clean
  release.

Well-known locks today: `/tmp/agent-os-ollama.lock` (L1
serialization), `/tmp/agent-os-tick.lock` (tick idempotency),
`/tmp/agent-os-finetune.lock` (pauses the tick during training).

### 3.10 Barriers and gates

`barrier(events[])` blocks until every named event has appeared in
the referenced channel or dropbox; it is realized as a poll loop on
the tick cadence. `barrier` **SHOULD** carry a `deadline` envelope
field; deadline exceeded -> `barrier.timed_out` and a failure result.

`gate(predicate, a, b)` is a declarative if-then-else evaluated by
the Conductor before dispatch. The precise grammar is reserved (§9.1);
the initial implementation **MUST** accept at least:

- `ok(<event-ref>)` - true if a named event arrived with `outcome:
  success`.
- `count(<channel>) > N` - channel depth comparison.

### 3.11 Fan-out / fan-in

`fan_out(task, targets)` copies the envelope to each target dropbox,
each with the same `slug` but a distinct `trace_id` (preserving
`parent_trace`). Returns `[TaskId]`. The Conductor **MUST** persist
the manifest at `coordination/state/fanout-<parent_trace>.json`:

```json
{
  "parent_trace": "t-abc123",
  "targets": ["researcher-a", "researcher-b", "researcher-c"],
  "task_ids": ["t-111", "t-112", "t-113"],
  "deadline": "2026-04-24T21:00:00Z"
}
```

`fan_in(task_ids, timeout_s)` polls the target dropboxes (or their
configured output channels) until every id has a `.done` sibling and
a result envelope. It **MUST** return results aligned with the input
order; missing results at `timeout_s` **MUST** appear as
`Result{status: "timeout"}`. The manifest **MUST** be retained so the
retry system can collect stragglers later.

```
           +------------+
           |  producer  |
           +------+-----+
                  | fan_out
     +------------+------------+
     v            v            v
+---------+  +---------+  +---------+
|dropbox/A|  |dropbox/B|  |dropbox/C|
+----+----+  +----+----+  +----+----+
     |            |            |
     v            v            v
+---------+  +---------+  +---------+
|  A run  |  |  B run  |  |  C run  |
+----+----+  +----+----+  +----+----+
     |            |            |
     +------------+------------+
                  | fan_in (poll)
                  v
           +------------+
           | aggregator |
           +------------+
```

### 3.12 Channels (pub/sub)

```
channel.publish(topic, msg)   # writes a file into channels/<topic>/
channel.subscribe(topic, handler_path)   # registers a handler
```

Subscriptions are declarative (REQ-17). Each channel **MUST** have a
`subscribers.yaml`:

```yaml
channel: town-square
subscribers:
  - handler: infrastructure/scripts/mirror.sh
    min_level: info
    throttle_s: 60
  - handler: agents/herald/tools/digest.sh
    min_level: notice
    throttle_s: 900
```

On publish, the Conductor:

1. Writes the message via atomic rename.
2. Appends a one-line summary to `channels/<topic>/CHANGELOG.md`.
3. For each matching subscriber, enqueues a handler invocation at the
   next tick (or inline if running in the same tick and the subscriber
   is registered as `mode: inline`).

### 3.13 Data model

Envelope: RFC 0012 (cross-cutting). Conductor-specific state objects
live under `coordination/state/`:

```json
// circuit-breakers.json
{
  "researcher": {
    "failures": 0,
    "cooldown_until": null
  },
  "analyst": {
    "failures": 3,
    "cooldown_until": "2026-04-24T20:15:00Z"
  }
}
```

```json
// agent-rr.json
{
  "round_robin_idx": 2,
  "updated_at": "2026-04-24T20:00:00Z"
}
```

### 3.14 Error model

Errors are envelopes with `type: event` and `provenance: l4-conductor`,
carrying `op`, `target`, `outcome`, `reason`, `attempt`, and
`next_retry_at`. Retry classification:

| Reason                   | Retry? | Action                                      |
|--------------------------|--------|---------------------------------------------|
| consumer-crashed         | yes    | exponential backoff; dead-letter at N       |
| l1-unavailable           | yes    | defer to next tick                          |
| lock-timeout             | yes    | backoff with jitter                         |
| envelope-invalid         | no     | dead-letter immediately, emit `bad-envelope` |
| policy-denied (RFC 0013) | no     | dead-letter with `provenance: policy`       |
| circuit-open             | n/a    | skip; re-evaluate at `cooldown_until`       |

### 3.15 Versioning

The envelope schema is owned by RFC 0012; this RFC inherits its
version field. For the Conductor itself:

- The directory layout (§3.5) **MUST NOT** be renamed without a
  superseding RFC; additions (new channels) are free.
- New primitives **MAY** be added without breaking callers, provided
  the nine listed in REQ-1 keep their signatures.
- The cron grammar is POSIX cron; implementations **MAY** accept the
  extended Quartz grammar but **MUST** accept POSIX.

### 3.16 Concurrency & ordering

- Within one dropbox, consumers process files in lexicographic
  (ISO-timestamp-then-filename) order. Producers writing in the same
  second **MUST** use monotonic suffixes to avoid dedup collisions.
- Across dropboxes there is no ordering guarantee; use channels with
  explicit sequence numbers if needed.
- All dispatches are idempotent under REQ-6; retries are safe.
- Callers **SHOULD NOT** hold the Ollama lock while blocking on
  another agent's dropbox.

### 3.17 Authentication & authorization

Identity is carried in the envelope per RFC 0012. The Conductor is
trusted by virtue of running on the same host (RFC 0001 §12).
Authorization (e.g. "only Cortex writes to `channels/evolution/`") is
declarative in L4 config plus filesystem permissions:

```yaml
channels:
  evolution:
    writers: [cortex]
    readers: [herald, mirror]
```

Denials surface as §3.14 `policy-denied` errors.

## 4. Operational considerations

### 4.1 Observability

Every L4 operation emits one RFC 0010 event with `layer: "L4"`,
`op`, `actor` (the Conductor), and `trace_id`. Minimum `op` set:
`tick.{started,completed,skipped}`,
`dispatch.{enqueued,deduplicated,retry,dead-lettered}`,
`lock.{acquired,released,broken}`,
`barrier.{satisfied,timed_out}`, `gate.selected`,
`fan_out.started`, `fan_in.completed`,
`circuit.{opened,closed}`, `channel.published`.

### 4.2 Configuration

L4 config lives at `config/layers/L4-conductor.yaml` (RFC 0009):

```yaml
apiVersion: agent-os/v1
kind: Conductor
metadata: { layer: L4 }
spec:
  tick:     { interval_s: 600, lock: /tmp/agent-os-tick.lock }
  scheduler: { timezone: UTC, max_skew_s: 60 }
  retry:
    max_attempts: 3
    backoff_s: [60, 300, 1800]
    deadletter_dir: coordination/dropbox/{agent}/.deadletter
  circuit_breakers:
    default:   { threshold: 3, cooldown_min: 15 }
    per_agent: { cortex: { threshold: 2, cooldown_min: 30 } }
  channels:
    evolution: { writers: [cortex], readers: [herald, mirror] }
  pipes:
    - { id: daily-report, stages: [researcher, analyst, herald] }
```

Hot reload: the tick re-reads this file each invocation; changes take
effect on the next tick (<= `interval_s`).

### 4.3 Failure modes

| Failure                         | Detection                     | Response                                       |
|---------------------------------|-------------------------------|------------------------------------------------|
| Consumer crash mid-process      | no `.done` after attempts     | dead-letter; `circuit.opened` on Kth           |
| Dropbox disk full               | dispatch write fails          | emit `dispatch.failed`; back off               |
| Envelope YAML unparseable       | frontmatter parse error       | dead-letter; emit `bad-envelope`               |
| `flock` contention > timeout    | `flock -w` non-zero           | retry with jitter; emit `lock.timeout`         |
| Clock skew across hosts         | `scheduler_lag_s > max_skew`  | emit `scheduler.skew`                          |
| Runaway publisher               | rate-limit exceeded           | drop excess; emit `channel.throttled`          |
| Tick overrun                    | next cron before prior done   | second tick sees lock, exits idempotently      |

### 4.4 Health

`health()` returns `{status, message, checks[], pending_by_dropbox,
oldest_pending_age_s, scheduler_lag_s, lock_holders[]}`. `checks[]`
covers at least `tick_recent`, `scheduler_lag`, `dropbox_depth`,
`oldest_pending`, `circuit_breakers`, `locks`. `lock_holders[]`
entries carry `{resource, owner, pid, acquired_at}`. Status is one of
`ready | degraded | failing | paused` per the `ARCHITECTURE-LAYERS.md`
§3a.2 health contract.

## 5. Security considerations

- **Dropbox ownership.** Each `dropbox/<agent>/` **MUST** be owned by
  the agent's runtime user with mode `0700`; the Conductor sits in
  the agent's group. Cross-agent writes bypass the declarative
  `pipes:` config and **MUST** be denied at the filesystem level.
- **Lock files in `/tmp`.** Content is metadata only (no secrets); a
  malicious local reader learns only scheduling timing, which is
  already visible from the filesystem.
- **YAML safe-load.** Envelope parsers **MUST** use safe-load (RFC
  0001 §12) and reject unknown top-level keys.
- **Atomic rename.** REQ-4 is security-relevant: a consumer that
  parses a torn YAML header can be made to act on forged fields.
- **Rate limits.** REQ-18 protects the event bus against a looping L3.
- **Trust boundary.** The Conductor enforces declared writers/readers.
  Policy violations (RFC 0013) **MUST** emit a `policy.denied` event;
  they **MUST NOT** silently drop messages.

## 6. Alternatives considered

### 6.1 A real message broker (Kafka, NATS, Redis Streams)

Rejected for single-box deployment. Brokers buy durable replication,
partitioned consumers, and cross-host delivery - none needed today.
Cost: one more daemon, one more debug target, one more 3am failure
mode. A future RFC MAY specify a bridge (rsync dropboxes, mirror to
NATS) if cross-host becomes required.

### 6.2 systemd timers instead of cron

Acceptable. systemd gives `journalctl` logging and `Persistent=true`
missed-tick recovery. A conforming implementation **MAY** use systemd
instead of cron; POSIX cron remains the default for portability
(macOS, BSDs, minimalist containers).

### 6.3 inotify / fsevents instead of polling

Rejected for reliability. Watches survive unmount/NFS/restart poorly;
a producer writing during a watcher restart is missed. Polling is
coarser but deterministic. Implementations **MAY** add inotify as a
latency-reduction optimization on top of the polling contract, but
**MUST NOT** depend on it for correctness.

### 6.4 SQLite work queue

Rejected as premature. Transactional claim-and-update is nicer, but
moves the audit trail into a blob inspectable only via `sqlite3`. RFC
0010 already uses SQLite for its queried projection; keeping L4
itself on the filesystem avoids a circular dependency.

### 6.5 Absorbing evolution scheduling into the L4 tick

Rejected - the leak REQ-11 exists to close. Evolution has different
cadence (hours), different guards (constitution, rate limits), and
different stop conditions (verify failures). RFC 0006 owns the L5
scheduler.

## 7. Mapping to reference implementations

### 7.1 What exists

| RFC concept                | File today                                                    |
|----------------------------|---------------------------------------------------------------|
| Tick (§3.7)                | `infrastructure/scripts/tick.sh`                              |
| Scheduler                  | `infrastructure/scripts/dispatch.sh` (called from `tick.sh`)  |
| Channel publish + dedup    | `infrastructure/scripts/post.sh`                              |
| Channel subscriber         | `infrastructure/scripts/mirror.sh` (channel -> Discord)        |
| Lock (§3.9)                | `infrastructure/scripts/ollama-lock.sh`                       |
| Channel adapters           | `infrastructure/scripts/bookmark-intake.sh`, `bookmark-route.sh` |
| Scheduler archetype agent  | `agents/orchestrator/tools/dispatch.sh`, `collect.sh`         |
| Dropbox layout             | `coordination/dropbox/{researcher,analyst,cortex,herald}/`    |
| Channel layout             | `coordination/channels/{evolution,town-square,...}/`          |
| Tick idempotency lock      | `/tmp/agent-os-tick.lock` in `tick.sh`                   |
| Substrate lock             | `/tmp/agent-os-ollama.lock`                              |

### 7.2 What violates this RFC today

1. **L4<->L5 bleed in `tick.sh`.** Lines 55-76 run Cortex every 3rd tick
   based on Cortex-specific heuristics. REQ-11 forbids this; the
   logic **MUST** move to the L5 scheduler (RFC 0006). After the
   move, `tick.sh` only dispatches and round-robins - classic L4.
2. **No declared retry policy.** Failed runs log and move on; no
   dead-letter directory. REQ-13 requires one.
3. **No circuit breakers.** REQ-14 requires a declarative mechanism;
   today a failing agent is called every tick.
4. **No `health()` implementation.** REQ-16 requires JSON; today
   health is inferred from `tick.log` grep.
5. **No Observability events.** REQ-15 requires RFC 0010 events;
   today the Conductor emits unstructured stdout.
6. **Channel subscriptions are not declarative.** `mirror.sh`
   hardcodes its channels; REQ-17 requires `subscribers.yaml`.
7. **Idempotency is ad hoc.** Slug computation lives inside `post.sh`;
   REQ-3 + REQ-6 require the pattern to be owned by the RFC.

### 7.3 Migration plan (informative)

1. Split `tick.sh` into `tick.sh` (L4 only) and `evolve-tick.sh` (L5).
2. Add `coordination/state/`; move tick-counter, round-robin index,
   circuit-breaker state into JSON there.
3. Introduce `coordination/dropbox/<agent>/.deadletter/`.
4. Wire `events.jsonl` emission (RFC 0010) at every L4 op.
5. Land `config/layers/L4-conductor.yaml` per §4.2.
6. Add `agentctl health L4` (RFC 0009).

## 8. Reference implementation

Partial. The current files listed in §7.1 form a rough sketch of the
Conductor. A full reference implementation satisfying every REQ is
tracked in the migration plan (§7.3) and is expected to land
incrementally as RFCs 0009, 0010, 0012, and this RFC are all at least
Proposed.

## 9. Open questions

1. **Gate predicate grammar.** §3.10 reserves this; candidates are
   JSONPath, `jq` expressions, or a dedicated micro-DSL. TBD before
   leaving Proposed.
2. **Ordering across dropboxes.** Should a mission be able to request
   strict ordering across N dropboxes? If so, the filename-lex ordering
   is insufficient; we'd need a sequence number in the envelope.
3. **Pipe coalescing.** §3.8 says the Conductor MAY coalesce; do we
   want to mandate this (latency) or forbid it (audit clarity)?
4. **Multi-host extension.** Is it time to spec a dropbox rsync bridge
   or do we wait until load demands it?
5. **Back-pressure from consumers.** Should the Conductor stop
   dispatching to a dropbox above a depth threshold? Interacts with
   REQ-14 circuit breakers.

## 10. References

- RFC 0000 - RFC Process and Template.
- RFC 0001 - Interface Design Principles (§8 row 0005).
- RFC 0004 - Agent Runtime Contract (TBD; referenced for `agent.invoke`).
- RFC 0006 - Genome Self-Evolution Protocol (TBD; owns L5 scheduling).
- RFC 0007 - Mission Manifest Schema (TBD; owns `schedule:` field).
- RFC 0009 - Control Plane and `agentctl` (TBD; owns L4 config).
- RFC 0010 - Observability Event Envelope (TBD; owns event schema).
- RFC 0012 - Message Envelope & Provenance (TBD; owns message schema).
- RFC 0013 - Policy & Sandbox Enforcement (Reserved).
- `docs/ARCHITECTURE-LAYERS.md` §3 L4 Conductor, §4.4 Concurrency.
- POSIX `flock(2)`, `rename(2)`, cron(5).
- [Model Context Protocol](https://modelcontextprotocol.io) - prior
  art for filesystem-based agent handoff.

## Appendix A - Worked example: `daily-briefing` mission

Walks the `daily-briefing` campaign through every exercised primitive:
`schedule -> dispatch -> pipe -> lock -> channel.publish`. Cross-reference
for RFC 0004 (agent invoke) and RFC 0012 (envelope).

### A.1 Mission manifest (L6, RFC 0007)

```yaml
# campaigns/daily-briefing/campaign.yaml
name: daily-briefing
schedule: "0 20 * * *"             # 20:00 UTC daily
pipe: [researcher, analyst, herald]
rubric:
  relevance: { weight: 0.3 }
  accuracy:  { weight: 0.3 }
  novelty:   { weight: 0.4 }
min_score: 0.7
outputs:
  conclusions: campaigns/daily-briefing/conclusions/
  channel: town-square
```

### A.2 Schedule -> dispatch (T = 20:00 UTC)

Cron fires `tick.sh`. The scheduler matches `0 20 * * *` and calls
`dispatch(task, researcher)`, producing
`coordination/dropbox/researcher/20260424T200000Z_orchestrator_task_daily-briefing-2026-04-24.md`
with envelope `trace_id: t-ef01`, `provenance: cron`,
`pipe: [researcher, analyst, herald]`. Events:

```
{"layer":"L4","op":"tick.started",      "ts":"2026-04-24T20:00:00Z"}
{"layer":"L4","op":"dispatch.enqueued", "target":"researcher",
 "slug":"daily-briefing-2026-04-24","trace_id":"t-ef01"}
```

### A.3 Researcher processes (T ~ 20:00 - 20:04)

Same tick, round-robin picks `researcher`, sees `TASK_COUNT=1`,
acquires the Ollama lock, runs `agents/researcher/run.sh`. The agent
synthesises the briefing, writes into `analyst`'s dropbox, renames the
inbox file to `.done`, releases the lock. Events: `lock.acquired`,
`dispatch.enqueued` (to analyst), `lock.released`.

### A.4 Analyst scores (T ~ 20:10, next tick)

Round-robin selects `analyst`. It reads the dropbox, applies the
rubric, writes a scored envelope (`score: 0.82`) to `herald`'s
dropbox, renames to `.done`. Because `0.82 >= min_score (0.7)` the
pipe continues; a lower score would have routed to `incidents` via
the gate (§3.10).

### A.5 Herald publishes (T ~ 20:20)

Round-robin picks `herald`. It writes the approved conclusion to the
campaign's output directory and calls `channel.publish("town-square",
…)`, which appends to `channels/town-square/CHANGELOG.md` and writes
the message file. The declarative subscriber `mirror.sh` (§3.12) is
enqueued for the next tick and posts the summary to Discord.

### A.6 Trace reconstruction

All hops share `trace_id: t-ef01`. The Observability bus (RFC 0010)
reconstructs:

```
cron -> dispatch -> researcher -> dispatch -> analyst -> dispatch
     -> herald -> channel.publish -> mirror -> Discord
```

Total wall-clock: ~ 20 min across 3 ticks. Conductor events: ~14.
Zero code-level coupling between the three agents; each knows only
its dropbox contract.

### A.7 Failure recovery

- **Researcher OOMs.** No `.done` appears; next tick fires
  `dispatch.retry` (attempt=2). Attempt=3 -> dead-letter + `circuit.opened`.
- **Ollama hangs.** Stale-PID detection (REQ-9) breaks the lock after
  `2 x timeout_s`; `lock.broken` surfaces to `#incidents`.
- **Duplicate dispatch** from a manual `agentctl dispatch`: dedup
  (REQ-6) collapses to the existing file; `dispatch.deduplicated`
  shows up in the dashboard.

## Appendix B - Glossary

See RFC 0000 Appendix B and RFC 0012 Glossary. Additionally:

- **At-least-once delivery** - every dispatched message lands in the
  target dropbox at least once; consumers must be idempotent (REQ-6
  helps).
- **Idempotency key** - the `<type>_<slug>` tail of a filename.
- **Pacemaker** - the single tick that wakes the scheduler; Agent-OS's
  pacemaker is cron.
- **Round-robin agent** - the per-tick "process exactly one other
  agent" policy in `tick.sh`, bounding GPU contention.

## Appendix C - Changelog

| Date       | Change                                     |
|------------|--------------------------------------------|
| 2026-04-24 | Initial draft (v0).                        |
