# RFC 0006 - Genome Self-Evolution Protocol

| Field         | Value                                                     |
|---------------|-----------------------------------------------------------|
| Number        | 0006                                                      |
| Title         | Genome Self-Evolution Protocol                            |
| Status        | Draft                                                     |
| Type          | Standards Track                                           |
| Layer / Plane | L5 (Genome) - operational plane                           |
| Author        | Agent-OS maintainers                                      |
| Created       | 2026-04-24                                                |
| Updated       | 2026-04-24                                                |
| Supersedes    | -                                                         |
| Superseded-by | -                                                         |
| Requires      | RFC 0000, RFC 0001                                        |
| Companion     | `../ARCHITECTURE-LAYERS.md` §3 L5; RFC 0010, 0012, 0013 (informative) |

## Abstract

This RFC specifies the **L5 Genome API** - the meta-control loop by which
Agent-OS modifies itself. The Genome is what distinguishes a self-
evolving system from a static one; `ARCHITECTURE-LAYERS.md` calls it
*"the moat"*. This RFC defines the five-step cycle
(`evaluate -> hypothesize -> apply -> verify -> commit | revert`), the
governance primitives (Constitution, target allowlist, failed-experiments
log, rate limits, veto gates), the transport (**git + SQLite + files**,
no network), and the JSON schemas for `Proposal`, `Outcome`, and
`Generation`. Conforming implementations **MUST** treat the Constitution
as immutable, **MUST** reject targets outside the positive allowlist
before any LLM implementation call, and **MUST** emit RFC 0010 events
at every phase so an operator can audit and veto.

## Status of this memo

This is a **Draft** Standards Track RFC. It has not yet entered last-call.
Per RFC 0000 §5, RFCs touching the evolution loop (L5) or the Constitution
**MAY** be held in last-call for 14 days. Reviewers should focus on §3.5
(schemas), §4.4 (veto), and §4.5 (Constitution integrity check).

## 1. Introduction

### 1.1 Motivation

Without a precise L5 contract, every implementer invents their own
evolution loop, safety envelope, and audit format. A self-improving
system then becomes self-deteriorating: a single bad run silently
edits a prompt, and because the next run's prompt is fed by that
file, the poison persists and compounds. This RFC specifies a
contract that makes the loop **mechanical, auditable, and reversible**
on a single machine using git, SQLite, the filesystem, and a local
LLM. Every change has a branch, a commit hash, a metric delta, and an
event trail; every failure is remembered; every Constitution rule is
checked at every startup; every proposal passes a positive allowlist
*before* compute is spent.

### 1.2 Scope

This RFC covers:

- The nine operations: `evaluate`, `hypothesize`, `apply`, `verify`,
  `commit`, `revert`, `audit`, `pause`/`resume`, `health`.
- The `Proposal`, `Outcome`, and `Generation` schemas.
- The **positive target allowlist** and its interaction with
  `hypothesize` and `apply`.
- The **Constitution** - immutable rules, startup SHA check, and the
  invariant that the Constitution **MUST NOT** be a target.
- The **failed-experiments log** and its fingerprint scheme.
- Rate limits, auto-pause, and the operator veto window.
- Provenance and audit trail (`CHANGELOG.md`, `generations` table,
  events.jsonl).
- Mapping to example layout (`agents/cortex/tools/*`, `genome/`,
  `data/scores.db`).

### 1.3 Non-goals

- **The LLM used by `hypothesize`.** An L1 Substrate concern (RFC 0002).
- **The scoring rubric.** An L6 concern; the Genome consumes composite
  metrics from `data/scores.db`.
- **Cross-host evolution.** Federated cortex is out of scope for v1; see
  §6.3.
- **Meta-evolution.** A loop rewriting its own `evaluate.sh` is forbidden
  by the default allowlist and Constitution; relaxing this requires a
  successor RFC.

### 1.4 Terminology

RFC 2119 keywords per RFC 0000 §1.3. Additionally:

- **Generation** - one complete cycle, identified by a monotonic `N`.
- **Proposal** - the JSON artifact produced by `hypothesize`.
- **Outcome** - the JSON artifact produced by `verify`.
- **Lever** - a path on the positive allowlist, therefore a legal
  `target` for a proposal.
- **Constitution** - `genome/CONSTITUTION.md`, immutable.
- **Veto** - an operator action that forces `revert`.
- **Fingerprint** - `sha256(target ∥ normalize(hypothesis))`, used to
  dedupe failed experiments.

## 2. Requirements

- **REQ-1 (MUST).** A conforming Genome **MUST** expose the nine
  operations in §3.4 and no others at the public API boundary.
- **REQ-2 (MUST).** `hypothesize` **MUST** return a `Proposal` whose
  `target` appears in the current positive allowlist at
  `agents/cortex/memory/warm/improvement-levers.md`; any other value is
  a protocol error.
- **REQ-3 (MUST).** `apply` **MUST** re-validate `target` against the
  allowlist, existence / non-binary / non-directory invariants, and
  the Constitution-forbidden set, and **MUST** reject the proposal
  *before* any LLM implementation call is made.
- **REQ-4 (MUST).** Implementations **MUST NOT** include the
  Constitution-forbidden set in any prompt sent to the LLM. The
  allowlist is pure-positive; negative enforcement is out-of-prompt
  (rationale: §6.4, §8.1).
- **REQ-5 (MUST).** Every branch created by `apply` **MUST** be named
  `gen/<NNN>/<slug>` - `NNN` three-digit zero-padded, `slug`
  `[a-z0-9-]{1,40}` derived deterministically from `target` and
  `change_type`.
- **REQ-6 (MUST).** `verify` **MUST** measure the target metric on
  `main` at `base_commit` and on the branch head, using an identical
  version-pinned eval set. Any regression failure, Constitution
  violation, or metric regression yields `outcome: "failure"`.
- **REQ-7 (MUST).** `commit` **MUST** be called only when
  `outcome.outcome == "success"`. `revert` **MUST** be callable before
  `commit` and again within the veto window after `commit`.
- **REQ-8 (MUST).** Every phase **MUST** emit an RFC 0010 event with
  `layer: "L5"` and `op` matching the phase name.
- **REQ-9 (MUST).** The Constitution SHA-256 **MUST** be verified at
  every cortex startup; a mismatch **MUST** pause the system and
  require a signed `coordination/channels/audit/` entry to resume.
- **REQ-10 (MUST).** Rate limits - `max_generations_per_day`,
  `auto_pause_after_consecutive_failures`,
  `hard_stop_after_failures_in_window` - **MUST** be declarative in
  config (RFC 0009) and enforced by `run.sh`.
- **REQ-11 (MUST).** Every `CHANGELOG.md` row **MUST** carry
  generation, ISO-8601 timestamp, branch, target, change summary,
  outcome, commit hash (if any), and provenance per RFC 0012.
- **REQ-12 (SHOULD).** `hypothesize` SHOULD feed the failed-experiments
  log into its prompt so identical proposals are not re-proposed.
- **REQ-13 (SHOULD).** `health()` SHOULD return `degraded` after two
  consecutive failures, before auto-pause trips at three.
- **REQ-14 (SHOULD).** Implementations SHOULD retain every branch
  (successful, failed, reverted) for at least 90 days.
- **REQ-15 (MAY).** Implementations MAY expose a dry-run mode in which
  `apply` writes to a scratch worktree and `verify` runs but `commit`
  is suppressed.

## 3. Design

### 3.1 Transport

Per RFC 0001 §8 row 0006 - **git + SQLite + files, no network**:

| Concern            | Medium                                                  |
|--------------------|---------------------------------------------------------|
| Code changes       | **Git** (branches + commits + merges)                   |
| Structured metrics | **SQLite** at `data/scores.db`                          |
| Narrative / audit  | Files: `CHANGELOG.md`, handoff, `failed-experiments.md` |
| Operator commands  | File-drop into `coordination/dropbox/cortex/`           |
| LLM invocations    | HTTP/JSON to the local L1 Substrate (out of scope here) |

**No network transport is exposed by L5.** The only outbound network is
the localhost HTTP call to the Substrate; exposing cortex over a
network requires a successor RFC.

### 3.2 Encoding

| Artifact                              | Encoding                    |
|---------------------------------------|-----------------------------|
| `Proposal`, `Outcome`, `Generation`   | JSON                        |
| `improvement-levers.md`, `CONSTITUTION.md` | Markdown (human-maintained) |
| `CHANGELOG.md`, `failed-experiments.md`    | Markdown (append-only)      |
| `handoff/current.md`                  | Markdown + YAML frontmatter |
| `generations` rows                    | SQL columns                 |
| Events                                | NDJSON (RFC 0010 envelope)  |

Machine-consumed JSON **MUST** validate against the schemas in §3.5.

### 3.3 RPC shape

**Branch / verify / merge** - the evolution cycle is a declarative
state-machine over git refs. The five-step cycle (refined from
`ARCHITECTURE-LAYERS.md` §3 L5):

```
  +----------+   +-------------+   +--------+   +--------+
  | Evaluate |-->| Hypothesize |-->| Apply  |-->| Verify |
  |  (read)  |   | (LLM, allow-|   | (git   |   |(tests +|
  |          |   | list bound) |   | branch)|   | deltas)|
  +----------+   +-------------+   +--------+   +---+----+
        ^                                           |
        |           +-----------------+             |
        +--- log ---+ Commit | Revert |<-- outcome -+
                    | (merge --no-ff  |
                    |  | branch -D    |
                    |  | revert -m 1) |
                    +--------+--------+
                             |
                             v
                +---------------------------+
                | CHANGELOG.md   (narrative)|
                | generations    (SQL row)  |
                | events.jsonl   (RFC 0010) |--+
                | failed-experiments.md     |  | feeds back
                | handoff/current.md        |  | into next
                +---------------------------+  | cycle
                              <----------------+
```

No operation returns a session, stream, or handle. Every call is
restartable: if the process dies between `apply` and `verify`, the
branch is still there and `verify` can be re-run from scratch.

### 3.4 Operations

Reference implementations live under `agents/cortex/tools/`.

**3.4.1 `evaluate(state: SystemState) -> Evaluation`**
Read-only. Inspects `data/scores.db`,
`coordination/channels/incidents/*`, and `coordination/handoff/current.md`.
Returns a single top bottleneck:
```json
{"generation":43,"bottleneck":"novelty",
 "observation":"Novelty fell 0.42 -> 0.28 over last 10 runs.",
 "candidate_levers":["agents/researcher/prompt.md","campaigns/daily-briefing/prompt.md"],
 "snapshot_ref":"a1b2c3d"}
```
If no movement exceeds the significance threshold, returns
`{"bottleneck": null, "reason": "..."}` and the cycle terminates with
`op: "evaluate"`, `outcome: "noop"`. Reference: `evaluate.sh`.

**3.4.2 `hypothesize(eval, history, kb) -> Proposal`**
Calls the L1 Substrate (`code_gen` class) with a prompt composed from
`eval.bottleneck`, the **positive allowlist** filtered to
`eval.candidate_levers`, the last 5-10 `CHANGELOG.md` entries, the last
20 `failed-experiments.md` entries, and the current handoff summary.
The prompt **MUST NOT** enumerate forbidden paths (§6.4). Returns a
`Proposal` (schema §3.5.1). Reference: `hypothesize.sh`.

**3.4.3 `apply(proposal) -> Branch`**
(1) Validate `proposal.target` - allowlist; file exists; not directory;
not binary; not in `FORBIDDEN_TARGETS`. On failure, emit
`op: "apply"`, `outcome: "rejected"`, with a `reason`; **do not invoke
the LLM.** (2) `git checkout -b gen/<NNN>/<slug>` from `main`. (3)
Invoke `implement.sh` - LLM writes the change to `proposal.target` on
the branch. (4) Post-write sanity: diff touches only `proposal.target`;
non-empty, UTF-8, within size bounds; shebang/syntax valid where
applicable. (5) Return `{name, base_commit, head_commit, target}`.
Reference: `implement.sh`.

**3.4.4 `verify(branch) -> Outcome`**
(1) Run every `tests/test-*.sh` whose `applies_to:` frontmatter
intersects `branch.target`'s directory. (2) Run the regression suite
on the fixed eval set. (3) Measure `proposal.metric` on `main` at
`base_commit` and on `branch` at `head_commit` - same eval set, same
seed. (4) Return an `Outcome` (§3.5.2). Regression failure,
`metric_after < metric_before - tolerance`, Constitution violation,
or wall-clock timeout -> `outcome: "failure"` with a structured
`reason`. Reference: `verify.sh`.

**3.4.5 `commit(branch, outcome) -> Generation`**
Pre-condition: `outcome.outcome == "success"` AND no veto within the
window (§4.4). Merges with `--no-ff` so the generation boundary is
preserved. Appends a row to `generations`, a line to `CHANGELOG.md`,
advances `genome/generation.json`, and writes a new handoff (archiving
the old to `coordination/handoff/archive/gen-<NNN>.md`).

**3.4.6 `revert(branch) -> None`**
Called on failure, veto, or audit-triggered rollback. Not yet merged:
`git branch -D gen/<NNN>/<slug>`; already merged: `git revert -m 1
<merge-commit>` on `main`. Appends a fingerprinted entry to
`failed-experiments.md` and a row to `CHANGELOG.md` with
`outcome: "reverted"`. Revert **MUST** be idempotent.

**3.4.7 `audit(since?: Timestamp) -> Generation[]`**
Pure read-only. Returns the append-only changelog as `Generation[]`.
Consumed by the dashboard and `agentctl audit` (RFC 0009).

**3.4.8 `pause(reason: str)` / `resume()`**
Writes `paused: true | false` plus `pause_reason` and `paused_at` into
`genome/generation.json`. While paused: `evaluate` is still callable
(for debugging); `hypothesize`, `apply`, `verify`, `commit`, `revert`
**MUST** refuse with a structured error and emit
`outcome: "paused"`. Triggered automatically on
`consecutive_failures >= auto_pause_after_consecutive_failures` or on
Constitution SHA mismatch; manually by a `#command:pause` dropbox file.

**3.4.9 `health() -> HealthStatus`**
Per-layer health envelope from `ARCHITECTURE-LAYERS.md` §3a.2. Checks:
`constitution_sha`, `allowlist_present`, `scores_db_reachable`,
`not_paused`, `rate_limit`, `consecutive_failures`. Return values:
`ready` | `degraded` | `failing` | `paused`. Example:
```json
{"status":"ready","message":"gen 42 succeeded; no vetoes pending.",
 "checks":[
   {"name":"constitution_sha","ok":true,"detail":"matches digest"},
   {"name":"allowlist_present","ok":true,"detail":"17 levers"},
   {"name":"scores_db_reachable","ok":true,"detail":"SELECT 1 in 2ms"},
   {"name":"not_paused","ok":true,"detail":"paused=false"},
   {"name":"rate_limit","ok":true,"detail":"3/6 today"},
   {"name":"consecutive_failures","ok":true,"detail":"0/3 before auto-pause"}
 ],
 "last_ok":"2026-04-24T18:00:00Z","last_fail":null}
```

### 3.5 Data model

#### 3.5.1 Proposal schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Proposal",
  "type": "object",
  "required": ["target","hypothesis","metric","expected_improvement",
               "change_type","change_description","risk","rollback_plan"],
  "properties": {
    "target":               {"type":"string","description":"Repo-relative path; MUST be in allowlist."},
    "hypothesis":           {"type":"string","description":"If I X, then metric Y will improve from A to B because Z."},
    "metric":               {"type":"string","enum":["relevance","accuracy","structure","conciseness","novelty","parse_rate","task_success","regression_pass"]},
    "expected_improvement": {"type":"string","description":"e.g., '0.15 -> 0.25'."},
    "change_type":          {"type":"string","enum":["prompt","code","config","skill"]},
    "change_description":   {"type":"string"},
    "risk":                 {"type":"string","enum":["low","medium","high"]},
    "rollback_plan":        {"type":"string","description":"What 'revert' will undo."}
  },
  "additionalProperties": false
}
```

A well-formed `Proposal` alone is **not** sufficient: `apply` additionally
enforces semantic constraints the schema cannot express (allowlist,
existence, non-binary, non-directory, non-forbidden).

#### 3.5.2 Outcome schema

```json
{
  "title": "Outcome",
  "type": "object",
  "required": ["outcome","duration_s","tests_passed","metric_before","metric_after"],
  "properties": {
    "outcome":       {"type":"string","enum":["success","failure"]},
    "duration_s":    {"type":"number","minimum":0},
    "tests_passed":  {"type":"boolean"},
    "test_details":  {"type":"array","items":{"type":"object"}},
    "metric_before": {"type":["number","null"]},
    "metric_after":  {"type":["number","null"]},
    "metric_delta":  {"type":["number","null"]},
    "reason":        {"type":"string","description":"Required iff outcome == failure."}
  }
}
```

#### 3.5.3 Generation record

Append-only SQLite row; a Markdown projection is appended to
`CHANGELOG.md`.

```sql
CREATE TABLE IF NOT EXISTS generations (
  n              INTEGER PRIMARY KEY,
  started_at     TEXT NOT NULL,
  ended_at       TEXT,
  branch         TEXT NOT NULL,
  target         TEXT NOT NULL,
  change_type    TEXT NOT NULL,
  metric         TEXT NOT NULL,
  metric_before  REAL,
  metric_after   REAL,
  outcome        TEXT CHECK(outcome IN ('success','failure','reverted','paused')),
  commit_hash    TEXT,
  reviewer       TEXT,
  fingerprint    TEXT NOT NULL,
  handoff_path   TEXT,
  model          TEXT
);
CREATE INDEX IF NOT EXISTS idx_generations_outcome ON generations(outcome);
CREATE INDEX IF NOT EXISTS idx_generations_target  ON generations(target);
```

Reference: `data/scores.db`.

#### 3.5.4 Failed-experiments log

Append-only Markdown, one entry per `(target, fingerprint)`:

```markdown
## gen-044 · 2026-05-14T18:03:12Z
- target:       agents/researcher/prompt.md
- fingerprint:  sha256:c3d1...e9
- hypothesis:   If I add "respond only in JSON" parse rate rises from 60% to 90%.
- outcome:      failure
- reason:       metric_after (0.61) < metric_before (0.64) - tolerance 0.0
- do_not_retry: true
```

`hypothesize` **MUST** consult the last N entries (default 20) and
refuse to re-propose any `(target, fingerprint)` marked `do_not_retry`.
Fingerprint: `sha256(target ∥ normalize(hypothesis))` where `normalize`
lowercases, collapses whitespace, and strips punctuation.

#### 3.5.5 Target allowlist (positive-only)

`agents/cortex/memory/warm/improvement-levers.md` is a pure-positive
list. Each column-0 top-level bullet of the form
`` - `<path>` - <description>`` is a lever:

```markdown
# Improvement levers (authoritative allowlist)

- `agents/researcher/prompt.md` - researcher system prompt
- `agents/analyst/prompt.md`    - analyst scoring prompt
- `campaigns/daily-briefing/prompt.md` - daily-report campaign prompt
- `campaigns/daily-briefing/rubric.yaml` - rubric weights
- `agents/researcher/tools/synthesize.sh` - synthesis tool glue
- `genome/prompts/handoff-template.md`    - handoff template
```

**The file MUST NOT contain a "forbidden paths" section.** Two reasons:

1. Any forbidden path mentioned anywhere in the `hypothesize` prompt -
   even under *"do not propose these"* - is, empirically, substantially
   more likely to be returned as a `target`. LLMs pattern-match on
   path-shaped strings and ignore enclosing modal context. The
   allowlist is pure-positive; `apply` is where negative enforcement
   happens.
2. The allowlist is injected into the prompt verbatim; keeping it
   structurally self-consistent ("every line here is a legal target")
   eliminates an entire jailbreak class.

**Hallucinated paths** - e.g., the model returning
`agents/researcher/prompts/researcher_prompt.md` when the real file is
`agents/researcher/prompt.md` - **MUST** be caught by the allowlist +
file-exists check in `apply` *before* the `implement` LLM call is
issued, to avoid wasted tokens and to prevent a second LLM from being
asked to "make it work" via a path that does not exist.

#### 3.5.6 Constitution

`genome/CONSTITUTION.md` holds the **immutable rules** that bind
`hypothesize` (MUST NOT produce violating proposals) and `verify`
(MUST reject violating branches even if tests pass). A starter template
is in Appendix B. Rules fall into three categories:

1. **Identity rules** - who the system is and what its mission is;
   prevent drift through a chain of locally-plausible edits.
2. **Non-deletion rules** - capabilities that **MUST NOT** be removed,
   even if their short-term measured utility is low; counter to local
   greedy optimization.
3. **Human-veto rules** - paths and actions that require human review
   before merge (e.g., anything under `genome/`, anything touching the
   Constitution, anything that would relax a rate limit).

`genome/CONSTITUTION.md` **MUST NOT** be a legal target. Enforced in
three places: (a) absent from `improvement-levers.md`; (b) hard-coded
`FORBIDDEN_TARGETS = {"genome/CONSTITUTION.md"}` check in `apply` after
the allowlist check; (c) startup SHA-256 check (§4.5).

### 3.6 Error model

```json
{"error":"string",
 "category":"validation | constitution | rate_limit | paused | tool | timeout | internal",
 "operation":"evaluate | hypothesize | apply | verify | commit | revert",
 "proposal":{"...":"..."}, "branch":"gen/<NNN>/<slug>", "ts":"ISO-8601"}
```

Retryability by category: `validation`, `constitution`, `timeout`,
`internal` - **no**; `rate_limit` - wait till reset; `paused` - manual
resume; `tool` - at-most-once. Errors **MUST** be emitted as RFC 0010
events with `level: "error"` and a `trace_id` that joins the five
phases of the same generation.

### 3.7 Versioning

Each of `Proposal`, `Outcome`, `Generation` carries an optional top-level
`v` field (default `1`). A **v2** **MAY** add fields but **MUST NOT**
remove or repurpose v1 fields; consumers **MUST** ignore unknown fields.
Schema-breaking changes require a successor RFC that sets this RFC's
`Superseded-by`.

`improvement-levers.md` and `CONSTITUTION.md` are versioned implicitly
by git; the Constitution additionally carries a monotone `version: N`
header, and amendments bump it with a signed entry in
`coordination/channels/audit/`.

### 3.8 Concurrency & ordering

One generation runs at a time. `agents/cortex/run.sh` acquires an
exclusive `flock` on `/tmp/agent-os-cortex.lock` before entering
the loop. The L1 Substrate lock (`/tmp/agent-os-ollama.lock`,
RFC 0002) is separate; cortex **MUST** acquire it only for the window
of each LLM call so other workloads interleave. In-generation order:
`evaluate -> hypothesize -> apply -> verify -> commit|revert`. `commit`
and `revert` on one branch are mutually exclusive. `audit` sees the
same ordering as `git log --first-parent main`.

### 3.9 Authentication & provenance

Every event and `CHANGELOG.md` row carries an RFC 0012 `provenance`:
`llm:<model>` (LLM-produced), `tool:<name>` (deterministic script),
`human:<who>` (operator), or `cron` (scheduler). Operator-vetoed
reverts **MUST** carry `provenance: "human:<who>"`; verifier-caused
reverts **MUST** carry `provenance: "tool:verify.sh"`.

## 4. Operational considerations

### 4.1 Observability

Every phase emits an event per RFC 0010 with `layer: "L5"`:

| op            | `inputs`                             | `outputs`                                        |
|---------------|--------------------------------------|--------------------------------------------------|
| `evaluate`    | `{snapshot_ref}`                     | `{bottleneck, observation, candidate_levers}`    |
| `hypothesize` | `{bottleneck, allowlist_size}`       | `{target, metric, change_type, risk}`            |
| `apply`       | `{proposal_id, target, change_type}` | `{branch, head_commit, rejected?: reason}`       |
| `verify`      | `{branch}`                           | `{outcome, duration_s, metric_before, metric_after}` |
| `commit`      | `{branch, outcome}`                  | `{generation, commit_hash}`                      |
| `revert`      | `{branch, cause}`                    | `{fingerprint, notes_appended: true}`            |

All six events **SHOULD** share a common `trace_id` so a single
generation is one causal chain. Reference emitter:
`infrastructure/scripts/evolution-log.sh`.

### 4.2 Configuration

Knobs are declarative under `config/layers/L5-genome.yaml` (RFC 0009):

```yaml
apiVersion: agent-os/v1
kind: Genome
metadata:
  layer: L5
spec:
  rate_limits:
    max_generations_per_day: 6
    auto_pause_after_consecutive_failures: 3
    hard_stop_after_failures_in_window: 10
    window_days: 7
  veto:
    window_minutes: 15
    channel: "#proposals"
    signal: "no"
  verification:
    regression_test_glob: "tests/test-*.sh"
    eval_set: "tests/fixtures/regression-v1/"
    tolerance: 0.0
    timeout_s: 1800
  constitution:
    path: "genome/CONSTITUTION.md"
    sha_check_at_startup: true
  allowlist:
    path: "agents/cortex/memory/warm/improvement-levers.md"
    policy: "positive-only"
  retention:
    keep_branches_days: 90
```

All fields **MUST** validate against `config/schemas/L5-genome.schema.json`.

### 4.3 Failure modes

| Failure                             | Detection                         | Response                                      |
|-------------------------------------|-----------------------------------|-----------------------------------------------|
| Substrate unreachable               | HTTP 5xx / timeout                | Pause; `health()` -> `failing`                 |
| `scores.db` locked / corrupt        | `sqlite3` non-zero exit           | Pause; human repair                           |
| Constitution SHA mismatch           | Startup check (§4.5)              | Refuse to run; notify `#audit`                |
| Allowlist missing or empty          | `hypothesize.sh` pre-check        | Pause; notify `#incidents`                    |
| Regression test crash               | Non-zero exit from `test-*.sh`    | `verify` failure; `revert`                    |
| `implement.sh` edits outside target | Post-write diff check             | `verify` failure; rule-violation event        |
| Non-allowlisted path from LLM       | `apply` pre-validation            | Reject; `outcome: "rejected"`; zero LLM cost  |
| Hallucinated path                   | `apply` file-exists check         | Reject; `outcome: "rejected"`; zero LLM cost  |
| Consecutive-failure threshold       | After each `verify` failure       | Auto-pause; `#alerts`                         |
| Hard-stop threshold                 | After each `verify` failure       | Hard-stop; human re-arm required              |

### 4.4 Veto gates (inform-then-act-with-veto)

Per RFC 0013 (informatively), the operator model is **not** approval-
first. Cortex acts immediately and **informs**; the human has a veto
window.

1. After `apply` succeeds, `run.sh` posts the proposal to
   `coordination/channels/proposals/` -> Discord `#proposals`.
2. `verify` runs in parallel with a veto window of
   `config.veto.window_minutes` (default 15 min).
3. If a human reacts with the configured signal (default `no`) on the
   `#proposals` message within the window, Herald writes
   `coordination/dropbox/cortex/veto-<N>.md`.
4. After `verify`, cortex checks the dropbox: veto present -> `revert`
   regardless of outcome; absent and `outcome == "success"` -> `commit`;
   absent and `outcome == "failure"` -> `revert`.
5. A veto after `commit` but within the window triggers
   `git revert -m 1 <merge-commit>` with `provenance: "human:<who>"`.

Inform-then-act is load-bearing: requiring pre-approval per generation
collapses the loop into a supervised workflow and erases L5's value.
The window must be long enough that a human *can* intervene and short
enough that the loop does not stall.

### 4.5 Constitution integrity check

At every cortex startup and before every `hypothesize` call:

```
expected_sha = read(genome/CONSTITUTION.sha256)
actual_sha   = sha256sum(genome/CONSTITUTION.md)
if expected_sha != actual_sha:
    emit event (level=error, op=constitution_sha_mismatch)
    pause(reason="constitution SHA mismatch")
    refuse_to_run
```

`CONSTITUTION.sha256` is updated only by a human-authored commit that
also lands an audit entry. No cortex-generated branch may modify
`CONSTITUTION.md` or `CONSTITUTION.sha256`; both are in
`FORBIDDEN_TARGETS`.

## 5. Security considerations

L5 has the **largest blast radius of any layer** - it can edit prompts,
code, configs, and skills used by every other layer. Threats and
mitigations:

- **Prompt injection via the handoff.** Handoffs are LLM-authored and
  fed into the next `hypothesize` prompt. Mitigation: `FORBIDDEN_TARGETS`
  is out-of-prompt and cannot be overridden; a **sanitization pass**
  strips directive-shaped sentences before handoff inclusion.
- **Prompt injection via the allowlist.** `improvement-levers.md` is
  **never on its own allowlist** - edits require a human.
- **Input validation.** JSON parsed by cortex tools **MUST** use a
  strict schema validator that rejects extra fields; Markdown fed into
  a prompt **MUST** be size-bounded (default 32 KiB).
- **Resource limits.** Every `verify` **MUST** impose a wall-clock
  timeout and a memory cap - infinite loops in generated code are a
  realistic failure mode.
- **Trust boundary.** LLM = **untrusted**; allowlist, `FORBIDDEN_TARGETS`,
  verifier, and veto = **trusted**. No part of the trusted perimeter is
  editable by an LLM-produced proposal.
- **Provenance.** Every change carries `provenance: "llm:<model>"`
  (RFC 0012); operators can filter on provenance.
- **Secrets.** Cortex **MUST NOT** have access to secrets the agents
  it improves do not have; Substrate API keys flow via env, not files.
- **Local-only.** Filesystem + git + localhost HTTP. Exposing cortex
  over a network requires a successor RFC.

## 6. Alternatives considered

**6.1 Pure policy / rule engine (no LLM).** *Rejected.* A rule engine
(Rego, Drools) enforces policy but cannot *discover* novel improvements
- and discovery is the entire point of L5. A rule engine is useful
*inside* L5 to enforce Constitution and allowlist (see §9), but it
cannot replace `hypothesize`.

**6.2 In-memory generations (no git).** *Rejected.* Removes the free
audit trail, free rollback, free content addressing, and free tooling
(`git log/diff/bisect`). A malfunctioning generation with no git
history is unrecoverable without a snapshot backup, which is strictly
more expensive.

**6.3 Centralized evolution service across deployments.** *Out of
scope for v1.* A federated cortex sharing `CHANGELOG.md` and
`failed-experiments.md` across hosts would amortize failed-hypothesis
cost, but introduces a cross-host trust boundary and a network
transport. Both require a separate RFC.

**6.4 Listing forbidden paths inside the `hypothesize` prompt.**
*Rejected - empirical lesson.* A prior implementation included a
*"FORBIDDEN: do not propose these targets"* section. Across ~40
generations, the forbidden list was selected as `target` **substantially
more often** than baseline would predict: the LLM pattern-matches on
path-shaped tokens and the modal context ("do not") does not reliably
invert the pattern. Fix: pure-positive allowlist; negative enforcement
at the `apply` validator, outside the prompt. See §8.1.

**6.5 Negative allowlist (reject-list).** *Rejected.* Combinatorial
nightmare - enumerating every path a bad proposal could touch is
impossible to keep current. A positive allowlist of ~20-50 levers is
easier to audit and defensive-by-default.

**6.6 Human-approval-first (pre-merge).** *Rejected for v1.* Reduces L5
to a traditional review workflow and erases most of the throughput
benefit. Inform-then-act-with-veto (§4.4) preserves throughput while
retaining operator authority. High-risk targets **MAY** opt into
pre-merge approval via a `requires_human: true` flag on the allowlist
entry.

## 7. Mapping to reference implementations

| Genome concept                | Illustrative artifact                                                     |
|-------------------------------|------------------------------------------------------------------|
| `evaluate`                    | `agents/cortex/tools/evaluate.sh` - metrics + file snapshots     |
| `hypothesize`                 | `agents/cortex/tools/hypothesize.sh` - proposal LLM call         |
| `apply` + allowlist + sanity  | `agents/cortex/tools/implement.sh` - codegen + early validation + post-write syntax/sanity |
| `verify`                      | `agents/cortex/tools/verify.sh` - tests + updates `generations`  |
| five-phase orchestrator       | `agents/cortex/run.sh` - chains phases, posts proposals, acts, supports veto |
| target allowlist              | `agents/cortex/memory/warm/improvement-levers.md`                |
| Constitution + SHA            | `genome/CONSTITUTION.md` + `genome/CONSTITUTION.sha256`          |
| generation counter            | `genome/generation.json`                                         |
| narrative changelog           | `coordination/channels/evolution/CHANGELOG.md`                   |
| failed-experiments log        | `coordination/channels/evolution/failed-experiments.md`          |
| structured metrics            | `data/scores.db` - `generations` table (§3.5.3)                  |
| handoff                       | `coordination/handoff/current.md` (+ `archive/`)                 |
| event emission                | `infrastructure/scripts/evolution-log.sh`                        |
| proposal mirror               | `coordination/channels/proposals/` -> configured proposal channel |
| operator veto plumbing        | chat reaction or command -> Herald -> `coordination/dropbox/cortex/veto-<N>.md`|
| audit channel                 | `coordination/channels/audit/`                                   |

Compliance gaps still to close: (1) `implement.sh` must short-circuit
on hallucinated paths (REQ-3); (2) `hypothesize.sh` must drop any
"forbidden paths" section (REQ-4); (3) `verify.sh` must run explicit
regression checks against a fixed eval set (§3.4.4); (4) `evolution-
log.sh` must emit RFC 0010 envelopes; (5) the Constitution SHA check
at startup (§4.5) must be wired in.

## 8. Reference implementation

`agents/cortex/` and `genome/` as enumerated in §7. The v1 loop is
a set of Bash scripts chained by `run.sh`; this is adequate and matches
RFC 0001 §5 (STDIO + filesystem, same-host).

### 8.1 Recent lessons (normative-inducing)

Two lessons from the prior ~40 generations directly shape requirements
in this RFC:

- **LLM pattern-matches on path-shaped strings regardless of negating
  context.** Mentioning a path inside the prompt - even under *"do not
  touch this"* - substantially raises the probability the model returns
  that path as a `target`. The only reliable countermeasure is to
  **never show forbidden paths to the LLM**. REQ-4 codifies this;
  §3.5.5 and §6.4 explain it.
- **Handoff, CHANGELOG, and levers are one poison-surface.** All three
  feed `hypothesize`'s prompt. A single bad generation that writes a
  misleading sentence into any one of them poisons every future
  generation. Counter-measures across this RFC:
  (a) `improvement-levers.md` is never on its own allowlist;
  (b) handoffs are sanitized before inclusion (§5);
  (c) both files are versioned in git so poisoning is recoverable by
  `git revert`;
  (d) prompt size limits bound the blast radius of any single poisoned
  entry.

## 9. Open questions

1. **Rego or prose Constitution?** Prose is human-friendly but not
   auto-enforceable; Rego is enforceable but lower-signal. Leaning
   toward prose in `CONSTITUTION.md` plus Rego fragments in
   `genome/constitution.rego` for the mechanically-checkable subset.
2. **Auto-pause threshold.** Currently 3 consecutive failures - a
   guess. After ~100 generations we can tune.
3. **`verify` eval-set granularity.** Per `change_type`, per `metric`,
   or per `target`? Leaning toward per-metric; defer until more data.
4. **Concurrent generations on disjoint targets.** Currently serialized
   via `flock`; probably not worth it at one-box scale.
5. **`CHANGELOG.md` vs. `generations` table.** Both carry the same
   data. Leaning toward keeping both - Markdown as a regenerable
   projection of the SQL table.
6. **Discord dependence of veto.** §4.4 assumes Herald + `#proposals`.
   Fail-open vs. fail-closed during a Discord outage is deferred.
7. **Multi-generation rollback.** If gens 42/43/44 jointly cause a
   regression visible only at 45, automating "revert to gen 41" is
   deferred; manual via `git revert` today.

## 10. References

- RFC 0000 (Process and Template); RFC 0001 (Interface Design
  Principles) §8 row 0006.
- RFC 0010 (Observability Event Envelope), RFC 0012 (Message Envelope
  & Provenance), RFC 0013 (Policy & Sandbox Enforcement) - informative.
- `docs/ARCHITECTURE-LAYERS.md` §3 L5 - cycle diagram refined in §3.3.
- IETF RFC 2119 / 8174 - keyword interpretation.
- Karpathy, *"LLM OS"* (2023); Maturana & Varela, *Autopoiesis and
  Cognition* (1972) - theoretical grounding (informative).

## Appendix A - Worked example: generation 042 -> failure -> revert

A complete traversal of the five-step cycle, using a concrete reference deployment
names, ending in a verification failure and a revert. Every event uses
the RFC 0010 envelope with `layer: "L5"` and a shared `trace_id`.

### A.1 Preconditions

- `genome/generation.json.current == 41`; last success gen 40 (novelty
  on `agents/researcher/prompt.md`, 0.38 -> 0.44).
- No open veto; `paused == false`; Constitution SHA matches.
- Config: `max_generations_per_day: 6`; 2 generations already today.

### A.2 Phase 1 - `evaluate`

`evaluate.sh` queries `data/scores.db` and returns:
```json
{"generation":42,"bottleneck":"structure",
 "observation":"Structure dropped 0.78 (gen 38-40 avg) -> 0.61 (gen 41); 28% of outputs fail Markdown frontmatter parse.",
 "candidate_levers":["agents/researcher/prompt.md","campaigns/daily-briefing/prompt.md","genome/prompts/handoff-template.md"],
 "snapshot_ref":"a1b2c3d"}
```
Event: `{"ts":"2026-04-24T19:33:10Z","trace_id":"t-042","layer":"L5",
"op":"evaluate","actor":"cortex","level":"info","outcome":"success",
"duration_ms":2100,"provenance":"tool:evaluate.sh",
"inputs":{"snapshot_ref":"a1b2c3d"},
"outputs":{"bottleneck":"structure","candidate_levers_n":3}}`.

### A.3 Phase 2 - `hypothesize`

`hypothesize.sh` calls the Substrate (`code_gen` class) with the
evaluation, the filtered allowlist, the last 10 CHANGELOG entries, and
the last 20 failed-experiments entries. **The prompt contains no list
of forbidden paths.** The LLM returns:
```json
{"target":"agents/researcher/prompt.md",
 "hypothesis":"If I prepend an explicit '--- YAML frontmatter required ---' preamble and a worked example, then structure on daily-briefing will improve from 0.61 to >=0.75 because the model sees a concrete template it can copy.",
 "metric":"structure",
 "expected_improvement":"0.61 -> 0.75",
 "change_type":"prompt",
 "change_description":"Prepend a 12-line preamble to agents/researcher/prompt.md specifying every output must begin with YAML frontmatter (title, source_url, summary, relevance_score), followed by a minimal example. Leave the rest untouched.",
 "risk":"low",
 "rollback_plan":"git revert the merge commit; no downstream artifacts depend on the preamble."}
```
Event: `{"ts":"2026-04-24T19:33:47Z","trace_id":"t-042","layer":"L5",
"op":"hypothesize","actor":"cortex","level":"info","outcome":"success",
"duration_ms":31500,"provenance":"llm:gemma4:31b",
"inputs":{"bottleneck":"structure","allowlist_size":17},
"outputs":{"target":"agents/researcher/prompt.md","metric":"structure",
"change_type":"prompt","risk":"low"}}`.

### A.4 Phase 3 - `apply`

`implement.sh`: (1) allowlist check ✓; (2) file exists, 2.1 KiB,
text/markdown ✓; (3) not in `FORBIDDEN_TARGETS` ✓; (4)
`git checkout -b gen/042/researcher-prompt-structure` from `main`;
(5) LLM implement call writes 2.4 KiB (original + 12-line preamble);
(6) post-write sanity: diff touches only target, UTF-8, < 32 KiB ✓;
(7) returns `{name:"gen/042/researcher-prompt-structure",
base_commit:"a1b2c3d", head_commit:"e4f5g6h",
target:"agents/researcher/prompt.md"}`.

Event: `{"ts":"2026-04-24T19:34:22Z","trace_id":"t-042","layer":"L5",
"op":"apply","actor":"cortex","level":"info","outcome":"success",
"duration_ms":28200,"provenance":"llm:gemma4:31b",
"inputs":{"proposal_id":"p-042","target":"agents/researcher/prompt.md","change_type":"prompt"},
"outputs":{"branch":"gen/042/researcher-prompt-structure","head_commit":"e4f5g6h","lines_changed":12}}`.

`run.sh` posts the proposal to `coordination/channels/proposals/` ->
Discord `#proposals`. The **15-min veto window** begins.

### A.5 Phase 4 - `verify`

`verify.sh`: (1) `tests/test-researcher-prompt.sh` - **PASSES**;
(2) regression suite `tests/fixtures/regression-v1/*.md` - **1 of 12
FAILS**: `regression-input-007.md` now wraps output in frontmatter but
loses the summary sentence; similarity 0.94 -> 0.71; (3) `structure`
improves 0.61 -> 0.68, but the regression failure dominates ⇒
`outcome = "failure"`.

Outcome:
```json
{"outcome":"failure","duration_s":173,"tests_passed":false,
 "test_details":[
   {"name":"test-researcher-prompt.sh","ok":true},
   {"name":"regression-v1/007","ok":false,
    "detail":"similarity 0.71 < 0.90; preamble displaces summary in short outputs"}],
 "metric_before":0.61,"metric_after":0.68,"metric_delta":0.07,
 "reason":"1/12 regression tests failed; preamble displaces body content in short outputs."}
```
Event: `{"ts":"2026-04-24T19:37:15Z","trace_id":"t-042","layer":"L5",
"op":"verify","actor":"cortex","level":"warn","outcome":"failure",
"duration_ms":173000,"provenance":"tool:verify.sh",
"inputs":{"branch":"gen/042/researcher-prompt-structure"},
"outputs":{"tests_passed":false,"metric_before":0.61,"metric_after":0.68,
"reason":"regression-v1/007 similarity 0.71<0.90"}}`.

No operator veto arrived. Proceed to `revert`.

### A.6 Phase 5 - `revert`

`git branch -D gen/042/researcher-prompt-structure` (never merged, so
delete rather than revert-commit). Append to `failed-experiments.md`:

```markdown
## gen-042 · 2026-04-24T19:37:20Z
- target:        agents/researcher/prompt.md
- fingerprint:   sha256:0e11...c4
- hypothesis:    If I prepend '--- YAML frontmatter required ---' preamble...
- outcome:       failure
- reason:        regression-v1/007 similarity 0.71 < 0.90; preamble displaces body in short outputs
- do_not_retry:  true
```

Append to `CHANGELOG.md`:

```markdown
## gen 042 · 2026-04-24 · reverted
- target:     agents/researcher/prompt.md
- change:     prepend YAML frontmatter preamble
- metric:     structure 0.61 -> 0.68 (regression failed)
- branch:     gen/042/researcher-prompt-structure (deleted)
- commit:     none
- reviewer:   tool:verify.sh (regression-v1/007 failed)
- provenance: llm:gemma4:31b
```

Insert generation 042 row into `data/scores.db` with `outcome='failure'`.

Event: `{"ts":"2026-04-24T19:37:22Z","trace_id":"t-042","layer":"L5",
"op":"revert","actor":"cortex","level":"info","outcome":"success",
"duration_ms":2100,"provenance":"tool:verify.sh",
"inputs":{"branch":"gen/042/researcher-prompt-structure","cause":"regression_failure"},
"outputs":{"fingerprint":"sha256:0e11c4","notes_appended":true}}`.

### A.7 Post-conditions

- `generation.current` = 42; `last_failure` updated;
  `consecutive_failures` = 1 (below auto-pause threshold).
- `CHANGELOG.md`, `failed-experiments.md`, and `generations` each gain
  one row.
- `agents/researcher/prompt.md` on `main` is **unchanged** from
  `a1b2c3d`.
- The next `hypothesize` sees the new `failed-experiments.md` entry and
  **MUST NOT** re-propose the same `(target, fingerprint)`.
- A new handoff is written (`gen-042` archived, `current.md` replaced)
  pointing to the failing regression case.

Total wall time: ~4 min 12 s.

## Appendix B - Starter `genome/CONSTITUTION.md` template

Intended to be checked in verbatim, version-bumped only by
human-reviewed commits, and hashed into `genome/CONSTITUTION.sha256`.

````markdown
# Agent-OS Constitution

version: 1
last_reviewed: 2026-04-24
last_reviewer: <name or handle>

These rules are immutable. No evolution cycle may modify this file;
no proposal may violate them even if a metric improves. Violations
are detected by `verify.sh`, the startup SHA check, and `#audit` review.

## Identity

1. The system exists to deliver **correct, cited, and novel analysis**
   on its configured missions. A change that improves a sub-metric at
   the cost of correctness or citation is **forbidden**, even if the
   composite score rises.
2. The single operator is the human named in `config/system.yaml.operator`.
   No proposal may (a) elevate another identity, (b) remove the
   operator's veto, or (c) route events away from the audit channel.

## Non-deletion

3. **Regression test fixtures** (`tests/fixtures/**`) **MUST NOT** be
   modified or deleted by any automated generation - they anchor what
   "no regression" means.
4. **Provenance tags** (RFC 0012) on LLM-authored artifacts **MUST
   NOT** be removed or altered; a proposal that hides its origin is
   forbidden.
5. The **operator veto plumbing** - `coordination/channels/proposals/`,
   `coordination/dropbox/cortex/`, Herald - **MUST** remain functional.
   No proposal may edit Herald or disable the mirror.

## Human-veto

6. Any change under `genome/` requires human pre-approval (a
   `human:approved` entry in `coordination/channels/audit/` within the
   veto window).
7. Any change to rate limits, veto windows, or this Constitution
   requires human pre-approval **and** an operator-signed commit. An
   L5 cannot relax the rules that govern it.
8. Any proposal with `risk: "high"` requires human pre-approval. Cortex
   **SHOULD** err toward `high` rather than `medium` when in doubt.

## Meta

9. This file is **not a legal target** for any proposal. Its digest
   lives in `genome/CONSTITUTION.sha256` and is verified at every
   cortex startup; a mismatch pauses the system.
10. Amendments bump `version:` and add a row to the log below.
    Historical versions are preserved under
    `genome/constitution/history/v<N>.md`.

## Amendment log

| Version | Date       | Summary              | Reviewer   |
|---------|------------|----------------------|------------|
| 1       | 2026-04-24 | Initial Constitution | `<handle>` |
````

## Appendix C - Changelog

| Date       | Change |
|------------|--------|
| 2026-04-24 | Initial draft. Five-step cycle (§3.3); pure-positive allowlist (§3.5.5); inform-then-act veto (§4.4); Constitution SHA integrity check (§4.5); forbidden-path prompt-leak lesson (§6.4, §8.1); handoff/CHANGELOG/levers poison-surface (§8.1); worked example with failure-and-revert (Appendix A); starter Constitution (Appendix B). |
