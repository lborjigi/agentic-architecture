# RFC 0011 - Memory Service API

| Field         | Value                                       |
|---------------|---------------------------------------------|
| Number        | 0011                                        |
| Title         | Memory Service API                          |
| Status        | Draft                                       |
| Type          | Standards Track                             |
| Layer / Plane | Cross-cutting                               |
| Author        | Agent-OS maintainers                        |
| Created       | 2026-04-24                                  |
| Updated       | 2026-04-24                                  |
| Supersedes    | -                                           |
| Superseded-by | -                                           |
| Requires      | RFC 0000, RFC 0001, RFC 0009, RFC 0010, RFC 0012 |
| Companion     | `../ARCHITECTURE-LAYERS.md` §4.3            |

## Abstract

This RFC specifies the Memory Service - a single library-level façade
that routes every `read` / `write` / `search` / `list` / `delete` /
`upsert` / `archive` issued by any L2-L7 caller to the appropriate
tier (hot, warm, cold, symbolic, vector). Callers name a **scope** in
a hierarchical path syntax
(`agent/researcher/warm/x-knowledge-base`, `global/kb/ai-agents`,
`system/events`); a declarative scope registry resolves it to
`(tier, backend, root)`. It replaces today's scattered pattern -
each agent cat-greps its own `memory/warm/`, shell-calls `kb-add.sh`
for cold, talks SQLite straight to `data/scores.db` - with one API
whose implementations stay pluggable.

## Status of this memo

Standards Track, `Draft`. First cross-cutting interface RFC (RFC 0001
§8 row 0011); will be cited by every agent-level RFC (0003, 0004)
that touches persistent state. Reviewers **SHOULD** focus on the
scope syntax (§3.4), tier-routing rules (§3.5), and the delete-policy
carve-out encoding the Constitution's "no memory deletion" clause
(§3.6, §5).

## 1. Introduction

### 1.1 Motivation

A reference deployment has **five memory tiers accessed five different ways**:
hot in shell vars (vanishes); warm in `agents/<name>/memory/warm/*.md`
poked with `cat`/`grep`/`sed`; cold in `llm-kb/` behind two shell
wrappers (`kb-query.sh`, `kb-add.sh`) with drifting signatures;
symbolic in `data/scores.db` via ad-hoc `sqlite3`; vector nonexistent
- cold search is grep over titles, losing everything embeddings earn.
Fine at one agent / one campaign, breaks the moment a second agent
wants to read another's warm file, the Genome asks "find X across
all tiers" (five dialects), or we swap OpenKB (two wrappers to fix).
One contract closes all of that.

### 1.2 Scope

Seven operations (§3.6); five tiers (§3.3); scope path syntax (§3.4)
and declarative registry (§3.5); in-process-first wire format with
same-host STDIO+JSON fallback; typed errors (§3.8); versioning
(§3.9); concurrency (§3.10); RFC 0012 provenance; per-tier retention
(§4.3); one RFC 0010 event per op; config schema under RFC 0009.

### 1.3 Non-goals

- **Embedding model selection** - RFC 0002.
- **KB article schema** - lives in the cold backend.
- **Full-text ranking** - backend-specific.
- **Working-set promotion** - an L3 concern.
- **Multi-writer distributed consistency** - single-node (RFC 0001
  §7); sharding reserved for RFC 0015+.
- **Policy authorship** - RFC 0009 authors; Memory enforces.

### 1.4 Terminology

Uses RFC 2119 keywords per RFC 0000 §1.3. **Tier** = one of `hot`,
`warm`, `cold`, `symbolic`, `vector` (§3.3). **Scope** = slash-
separated path resolving to exactly one tier. **Backend** = concrete
driver (`filesystem`, `openkb`, `sqlite`, `sqlite-vss` / `qdrant` /
`chroma` / `faiss`, `ephemeral`). **Scope registry** = declarative
YAML (§3.5) binding a (possibly globbed) path to `(tier, backend,
root)`. **Key** = identifier unique within a scope. **Value** =
opaque-to-API payload. **Receipt** = write-family response (scope,
key, hash, bytes, envelope). **Provenance** = the RFC 0012 envelope
carried on every write. **Constitution** = `genome/CONSTITUTION.md`;
its "no memory deletion" clause is encoded `allow_delete: false`.

## 2. Requirements

- **REQ-1 (MUST):** Accept every op in §3.6 and route per the scope
  registry (§3.5).
- **REQ-2 (MUST):** Fail with `scope_not_found` when no registry row
  matches.
- **REQ-3 (MUST):** Expose the wire format as two equivalent renderings
  - in-process call and same-host STDIO+JSON lines - with identical
  request / response bodies.
- **REQ-4 (MUST):** Every `write` / `upsert` / `archive` **MUST**
  record the caller's RFC 0012 envelope; `read` / `search` / `list`
  **MUST** surface that envelope on results.
- **REQ-5 (MUST):** Emit exactly one RFC 0010 event per op. Events
  **MUST NOT** contain the full value - only hash, size, envelope.
- **REQ-6 (MUST):** Read-your-writes **MUST** hold within a process;
  across-process consistency **MUST** be documented per backend.
- **REQ-7 (MUST):** Same-scope writes **MUST** be serialised per
  backend; callers **MUST NOT** hold two scope locks simultaneously.
- **REQ-8 (MUST):** `delete` **MUST** consult `policy.check` (RFC
  0009) and return `permission_denied` on non-deletable scopes
  (encoded as `allow_delete: false`, per Constitution).
- **REQ-9 (MUST):** Size caps (§4.3) **MUST** be enforced with
  `validation_failed` on overflow; no silent truncation.
- **REQ-10 (SHOULD):** `archive` **SHOULD** support warm->cold
  continuity; implementations that cannot **MUST** return
  `unsupported_operation`.
- **REQ-11 (SHOULD):** `read` / `search` **SHOULD** accept a
  `provenance_filter` (e.g. "only human-authored").
- **REQ-12 (SHOULD):** `memory.health` **SHOULD** be exposed with one
  check per configured backend.
- **REQ-13 (MAY):** An HTTP/JSON surface **MAY** be added; bodies
  **MUST** match the STDIO rendering.
- **REQ-14 (MAY):** An in-process LRU read cache **MAY** be used;
  same-process writes **MUST** invalidate it.

## 3. Design

### 3.1 Transport

**In-process library call** when caller and service share a process
(shell scripts source `memory.sh`; Python callers `from memory
import *`). **Same-host STDIO + JSON lines** (MCP-style, one JSON
object per line) when they don't. Per RFC 0001 §8 row 0011: same-host,
1:1, bursty-low-rate, machine-authored, fully trusted -> no HTTP / no
auth in v1. A future HTTP façade is explicitly deferred (local-first
per RFC 0001 §7).

### 3.2 Encoding

**JSON** (RFC 8259) for every request / response. Storage encodings
are per-backend and opaque to the API: hot = caller-native (not
persisted); warm/cold = UTF-8 Markdown with optional YAML frontmatter
(cold is specifically OpenKB / Obsidian); symbolic = SQL rows per
backend; vector = vendor binary + JSON metadata sidecar.

### 3.3 Tiers

Formalises `ARCHITECTURE-LAYERS.md` §4.3. Every scope **MUST** resolve
to exactly one tier.

| Tier     | Scope / purpose                       | Latency | Durability | Default backend |
|----------|---------------------------------------|---------|------------|-----------------|
| hot      | Current context window; caller-held   | µs      | ephemeral  | in-memory (caller) |
| warm     | Working files (~days, per-agent)      | ms      | ~90 days   | filesystem (YAML/MD/JSON) |
| cold     | Shared knowledge base                 | s       | permanent  | OpenKB (Obsidian vault) |
| symbolic | Relational state (scores, events)     | ms      | permanent  | SQLite          |
| vector   | Embedding index (semantic search)     | ms      | permanent  | pluggable (Qdrant / Chroma / SQLite-VSS / FAISS) |

Callers **SHOULD** traverse tiers in increasing latency (hot -> warm ->
cold). The API does **NOT** traverse for the caller (that would couple
the service to a working-set policy); a "read-through" helper **MAY**
live in an L3 skill.

### 3.4 Scope syntax

Scopes are POSIX-style paths `<root>/<owner>/<tier-or-bucket>/…` with
`root ∈ {agent, global, campaign, system}` and segments matching
`[A-Za-z0-9_.-]+`. Callers **MUST** percent-encode out-of-grammar
characters. Canonical examples:

| Scope                                      | Tier     | Meaning                       |
|--------------------------------------------|----------|-------------------------------|
| `agent/researcher/warm/x-knowledge-base`   | warm     | Researcher's X digest notes   |
| `agent/cortex/hot`                         | hot      | Cortex's turn scratchpad      |
| `agent/cortex/warm/hypotheses`             | warm     | Cortex's hypothesis workspace |
| `global/kb/ai-agents`                      | cold     | Shared KB article set         |
| `campaign/daily-briefing/context`         | warm     | Campaign-local context        |
| `system/events`                            | symbolic | Observability event log       |
| `system/scores`                            | symbolic | Score rows (RFC 0006)         |
| `system/vectors/kb`                        | vector   | Embeddings of `global/kb/*`   |

### 3.5 Scope registry

Declarative YAML at `config/layers/memory.yaml` (RFC 0009). One row per
scope prefix; first-match (longest-prefix-wins on ties); wildcards
match one segment.

```yaml
# config/layers/memory.yaml
apiVersion: agent-os/v1
kind: Memory
spec:
  scopes:
    - { path: agent/*/warm/*, tier: warm, backend: filesystem,
        root: agents/{agent}/memory/warm/, retention_days: 90,
        max_value_bytes: 1048576 }
    - { path: agent/*/hot,     tier: hot,  backend: ephemeral, retention_days: 0 }
    - { path: global/kb/*,     tier: cold, backend: openkb,
        root: llm-kb/, retention_days: null, allow_delete: false }  # Constitution
    - { path: campaign/*/context,     tier: warm, backend: filesystem,
        root: campaigns/{campaign}/context/ }
    - { path: campaign/*/conclusions, tier: warm, backend: filesystem,
        root: campaigns/{campaign}/conclusions/, retention_days: 365 }
    - { path: system/scores,   tier: symbolic, backend: sqlite,
        db: data/scores.db, table: scores, allow_delete: false }
    - { path: system/events,   tier: symbolic, backend: sqlite,
        db: data/events.db, table: events, allow_delete: false }
    - { path: system/vectors/kb, tier: vector, backend: sqlite-vss,
        db: data/vectors.db, collection: kb, dimension: 768,
        prune_below_score: 0.1 }
```

Resolution: expand `{agent}` / `{campaign}` from the caller's scope,
iterate rows in declaration order, pick the first whose glob matches;
no match -> `scope_not_found`. Schema in Appendix B.

### 3.6 Operations

All seven ops share one wire envelope:

```json
{ "op": "...", "scope": "...", "key": "...", "value": "...",
  "metadata": { "envelope": { "...RFC 0012..." }, "...": "..." } }
```

Responses carry `outcome` (`success` | `error`), resolved `tier` and
`backend`, plus `receipt` on write-family ops.

**`memory.write(scope, key, value, metadata?) -> Receipt`** -
unconditional write; `key_conflict` on append-only backends or
`metadata.if_absent: true`. The RFC 0012 envelope **MUST** be in
`metadata.envelope`; the service attaches it to row metadata, YAML
frontmatter, or vector-point payload per backend. Size caps (§4.3)
are checked pre-backend.

**`memory.read(scope, key, provenance_filter?) -> Value | None`** -
value shape per tier (file+envelope for warm/cold, row+envelope for
symbolic, text+metadata for vector). `provenance_filter` (OPTIONAL)
e.g. `{ "provenance": ["human","llm"], "actor_prefix": "agents/" }`;
non-matching records **MUST** be treated as absent. This is how RFC
0009 policy ("this agent sees only human prompts") is realised.

**`memory.search(scope, query, k=10, filter?) -> SearchResult[]`** -
per-tier semantics:

| Tier     | Search semantics                                   |
|----------|----------------------------------------------------|
| hot      | substring / structured match on caller state       |
| warm     | substring across file contents + metadata          |
| cold     | `embed(query)` -> vector similarity; backlink-expand optional |
| symbolic | structured predicates: `{where:{campaign:"x", score_gte:0.7}, order:"ts desc", limit:100}`. Raw SQL is **NOT** allowed. |
| vector   | cosine / inner-product top-k with optional metadata filter |

Each `SearchResult` is `{scope, key, score, snippet, envelope}`.
`score` is real-valued, higher=better, but backend-defined; callers
**MUST NOT** compare scores across backends.

**`memory.list(scope, filter?) -> Key[]`** - keys in a scope.
Pagination is backend-dependent; callers **SHOULD** pass
`{limit, cursor}` on large (cold) scopes.

**`memory.delete(scope, key)`** - policy-gated. If `allow_delete:
false` or `policy.check` denies -> `permission_denied`, no backend
mutation. Soft-delete on non-deletable scopes **MUST** use `archive`.

**`memory.upsert(scope, key, value, metadata?) -> Receipt`** -
idempotent write; preserves `envelope.created_ts`, **SHOULD** update
`envelope.updated_ts`. The verb agent loops **SHOULD** use for notes.

**`memory.archive(scope, key) -> Receipt`** - moves value from its
source scope (typically warm) to an archival scope (default
`global/kb/archive/<origin-agent>/<key>`). The source is replaced by
a tombstone (`envelope.archived_at` + cold pointer); the source row
is **NOT** deleted, so the Constitution is preserved while warm
declutters. `archive` is how retention is honoured without "deletion."

### 3.7 Data model

**Envelope** (every write, per RFC 0012): `{from, to, ts, trace_id,
parent_id, provenance: "llm|tool|human|cron", actor, capability,
signature}`. **Receipt** = `{scope, key, bytes, hash: "sha256:…",
location (debug), envelope, tier, backend}`; callers needing
write-proof (Genome commits) **SHOULD** persist it. **Search result**
= `{scope, key, score, snippet, envelope}`.

### 3.8 Error model

Typed envelope (no HTTP status codes):

```json
{ "outcome": "error",
  "error": { "type": "scope_not_found", "retryable": false,
             "message": "No registry entry matches 'agents/nonesuch/warm/foo'.",
             "details": { "scope": "agents/nonesuch/warm/foo",
                          "suggested": ["agent/*/warm/*"] } } }
```

Closed set (adding a type requires a new RFC):

| Type                    | Retryable | Meaning                                        |
|-------------------------|-----------|------------------------------------------------|
| `scope_not_found`       | no        | No registry row matches                        |
| `key_not_found`         | no        | Scope resolved; key absent (read/delete)       |
| `permission_denied`     | no        | Policy or registry flag refused                |
| `backend_unavailable`   | yes       | Storage down, disk full, OpenKB tree missing   |
| `key_conflict`          | no        | `if_absent: true` on existing key; append-only |
| `validation_failed`     | no        | Size cap, non-UTF-8, malformed envelope        |
| `unsupported_operation` | no        | Backend can't do this op (e.g. `archive` on vector) |
| `internal_error`        | maybe     | Unclassified; **SHOULD** be exceptional        |

`retryable: true` is a hint; implementations **MUST NOT** retry on the
caller's behalf.

### 3.9 Versioning

API pinned at `v1`. Additive changes (new optional params, new
`details` keys, new result fields, new tiers) are non-breaking.
Renames / required-field / error-type redefinitions bump to `v2` with
parallel support for one release cycle. Registry schema carries its
own `apiVersion:`; backends are pinned in the registry
(`backend: openkb@1`).

### 3.10 Concurrency, ordering, consistency

1. **Read-your-writes (per process).** A `write(s,k,v)` then
   `read(s,k)` in the same process **MUST** return `v` (or a version
   whose envelope `updated_ts` >= the write's). Any LRU cache **MUST**
   invalidate on same-process writes.
2. **Per-scope serialisation.** Same-scope writes **MUST** be
   serialised per backend: filesystem -> per-scope `flock`; SQLite ->
   WAL+tx; vector -> native single-writer. Cross-scope writes **MAY**
   run in parallel.
3. **Cross-process consistency.** Filesystem is eventual
   (mtime-ordered); OpenKB single-writer (external editors are
   operator's problem, git-hook recommended); SQLite is read-committed
   via WAL; vector single-writer per collection.
4. **Deadlock avoidance.** A caller **MUST NOT** hold two scope locks
   simultaneously. `archive` releases source before acquiring target
   and runs under one operation id so mid-move crashes are recoverable.

## 4. Operational considerations

### 4.1 Observability

Per REQ-5, every call emits one RFC 0010 event on completion (shape
in Appendix A.1). Payload: `scope`, `key`, `bytes`, `hash`, `tier`,
`backend`, `duration_ms`, `outcome`, `provenance`, envelope summary.
**Raw values MUST NOT appear in events** - the bus records what
happened, not what was said. Values live in the backend and **MAY**
be fetched by `hash` when long-term retention is enabled.

### 4.2 Configuration

All runtime config lives in `config/layers/memory.yaml` (RFC 0009),
validated against `config/schemas/memory.schema.json` (Appendix B) on
every `agentctl apply -f`. New rows and changed retention hot-reload;
changing a scope's tier or backend at runtime is **NOT** supported -
drain in-flight writes and bounce.

### 4.3 Size limits, retention, failure modes

Defaults below; registry overrides per-scope. Overflow **MUST** return
`validation_failed` - no silent truncation.

| Tier     | `max_value_bytes`   | Default retention         | Sweep                          |
|----------|---------------------|---------------------------|--------------------------------|
| hot      | caller-defined      | 0 (ephemeral)             | n/a                            |
| warm     | 1 MiB               | 90 days                   | sweeper -> `archive_aged`       |
| cold     | 8 MiB               | permanent                 | none; append-only              |
| symbolic | 64 KiB / row        | permanent                 | vacuum / compact               |
| vector   | 8 KiB pre-embedding | permanent; optional prune | `prune_below_score` on compact |

The service exposes `memory.archive_aged(scope, days)`; scheduling
belongs to the Conductor (RFC 0005). Failure mapping: backend down /
disk full / embedding model down -> `backend_unavailable` (retryable);
non-UTF-8 / size overflow / malformed envelope -> `validation_failed`;
`delete` on non-deletable scope -> `permission_denied`; unmatched
scope -> `scope_not_found`.

## 5. Security considerations

- **Input validation.** Scope strings **MUST** match the §3.4 grammar;
  keys **MUST NOT** contain `..` segments or NUL bytes.
- **Path confinement.** Filesystem backends **MUST** resolve
  `{root}/{key}` and reject escapes *after* symlink resolution.
- **Value validation.** Warm/cold values **MUST** be UTF-8; symbolic
  values **MUST** be JSON-serialisable. SQL injection is precluded by
  the structured-predicate rule (§3.6).
- **Policy enforcement.** `delete` and sensitive reads route through
  `policy.check(op, actor, scope)` (RFC 0009); reject ->
  `permission_denied`.
- **Provenance integrity.** Envelope is caller-attached; Memory does
  **NOT** sign in v1 (same-host trust). Signing is a future RFC 0012
  concern.
- **Constitution compliance.** "No memory deletion" is encoded by
  `allow_delete: false` on KB and audit-bearing symbolic scopes.
  Flipping the flag **MUST** go through the Genome
  evaluate->verify->commit cycle (RFC 0006).
- **Secret redaction.** Events **MUST NOT** contain raw values;
  implementations **SHOULD** apply a `secret_patterns: [<regex>]`
  redactor before emission.
- **Cross-scope leakage.** `search` over `global/kb/*` **MUST NOT**
  return hits from `agent/*/warm/*` even if both share a vector
  collection; enforced at query-plan level.

## 6. Alternatives considered

- **One giant vector DB for everything.** Embed *everything* and make
  similarity search the only query surface. Loses tier distinction (a
  768-dim embedding of a scratchpad is absurd), loses exact-match
  ergonomics, couples every op to embedding availability, violates
  the cache hierarchy. **Rejected.** Vector is *a* tier, not *the* tier.
- **Per-agent DuckDB.** One DuckDB per agent with `warm_files` / `kb`
  / `vectors` tables - reasonable and analytical-friendly, but loses
  the "warm is a Markdown file you can `cat`" affordance (RFC 0001
  §2) and Obsidian compatibility, and forces a shared DuckDB for cold.
  **Rejected** as default; kept as a legal registry backend.
- **HTTP / REST from day 1.** `POST /v1/memory/...` on a localhost
  daemon adds a socket hop, daemon, health probe, and moving parts;
  violates RFC 0001 §7 (local-first). **Rejected** as default; a
  later RFC **MAY** add HTTP for multi-host deployments.
- **Langchain-style memory abstractions.** `BaseChatMemory` et al. are
  Python-coupled, drag in Langchain's dep tree, and conflate memory
  with chat history. **Rejected.** A Python adapter that *implements*
  this API over Langchain is fine; the API itself is not Langchain.
- **File-drop convention only (no service).** Document the layout,
  let agents `cat` / `echo` - what we have today and what this RFC
  exists to replace. No place to enforce provenance, policy, size
  caps, or events; no seam for semantic search. **Rejected.** The
  file conventions persist, just accessed through the service.

## 7. Mapping to reference implementations

| Concern   | Today                                                   | Gap                                     |
|-----------|---------------------------------------------------------|-----------------------------------------|
| Warm      | `agents/*/memory/warm/*.md`, `agents/cortex/memory/hot.md` | `cat`/`echo`; no envelope, no event   |
| Cold KB   | `llm-kb/` (OpenKB)                                      | `kb-add.sh` / `kb-query.sh` drift       |
| Symbolic  | `data/scores.db` (SQLite)                               | raw `sqlite3` in scripts                |
| Vector    | -                                                       | **net-new refactor work**               |
| Hot       | shell vars / prompt (implicit)                          | still declared for policy               |
| Provenance| none                                                    | attach RFC 0012 envelope on every write |
| Policy    | `genome/CONSTITUTION.md` (prose)                        | encode as `allow_delete: false`         |
| Events    | scattered `/tmp/*.log`                                  | emit per RFC 0010                       |
| Config    | - (no `config/layers/memory.yaml`)                      | create per §3.5 / Appendix B            |

Concrete replacements: `kb-add.sh` -> `memory.write(scope=
"global/kb/ai-agents", ...)`; `kb-query.sh` -> `memory.search(scope=
"global/kb/ai-agents", ...)`; `cat agents/.../warm/*.md` ->
`memory.read(scope="agent/<id>/warm/<file>", ...)`; `echo … >> .md` ->
`memory.upsert(...)`; `sqlite3 data/scores.db "SELECT …"` ->
`memory.search(scope="system/scores", filter=…)`.

Vector is net-new: add `data/vectors.db` (SQLite-VSS), a backend
driver, a sweeper that embeds every new cold write. No existing
caller needs to know.

## 8. Reference implementation

**None yet.** A minimal in-process library + STDIO shim lands after
`Accepted`: `infrastructure/memory/{memory.sh, resolver.sh,
backends/{filesystem,openkb,sqlite,sqlite_vss,ephemeral}.sh,
schemas/{request,response,receipt,event}.schema.json, events.sh}`.
CLI mirrors the API 1:1
(`memory {read|write|search|list|upsert|archive|delete|health}`).
Callers migrate incrementally - swap one invocation at a time.

## 9. Open questions

1. **Sync vs async vector writes** - embed on hot path is fine at 10k
   articles, may bite at 100k; v1 stays sync for predictable failures.
2. **Cross-tier joined search** ("symbolic rows linked to top-3 cold
   articles") - needs a query planner; future RFC.
3. **Schema-enforced symbolic tables** - tempting, painful retroactively.
4. **Sweeper ownership** - §4.3 leaves scheduling to RFC 0005; is a
   built-in sweeper simpler?
5. **External `llm-kb/` edits** (Obsidian) - fs-watch invalidation, budget-capped.
6. **Vector filter grammar** - backend filters differ; §3.6 uses the intersection.
7. **Envelope signing** - once RFC 0012 signs, Memory should verify on read.
8. **Capacity feedback** - should `list`/`search` surface "more"? Probably; trivial.
9. **Health deep probe** - test-write vs reachability. Today: reachability.

## 10. References

### 10.1 RFC 0000 §6 - nine questions answered

| # | Question                           | Answered in                                          |
|---|------------------------------------|------------------------------------------------------|
| 1 | Transport?                         | §3.1 (in-process or STDIO+JSON lines)                |
| 2 | Encoding?                          | §3.2 (JSON API; opaque per-backend storage)          |
| 3 | RPC shape?                         | §3.1 / §3.6 (request/response, 1:1 unary)            |
| 4 | Exact operations?                  | §3.6 (`write`/`read`/`search`/`list`/`delete`/`upsert`/`archive` + `health`) |
| 5 | Schema?                            | §3.7 data model + Appendix B JSON Schema             |
| 6 | How does it version?               | §3.9 (additive within `v1`; parallel majors otherwise) |
| 7 | Failed call shape?                 | §3.8 (typed envelope, closed error-type set)         |
| 8 | Events emitted?                    | §4.1 (one RFC 0010 event per op; summary-only)       |
| 9 | Health probe?                      | §4.2 / REQ-12 (`memory.health` per-backend checks)   |

### 10.2 External and sibling references

- RFC 0000 (Process), RFC 0001 (§8 row 0011), RFC 0002 (`embed`),
  RFC 0005 (Conductor schedules `archive_aged`), RFC 0006 (writes
  `system/scores`), RFC 0009 (`memory.yaml`, `policy.check`),
  RFC 0010 (event), RFC 0012 (envelope).
- `docs/ARCHITECTURE-LAYERS.md` §4.3 (tier table), §3 L3 (why),
  §7 (the gap this RFC closes).
- [JSON RFC 8259](https://www.rfc-editor.org/rfc/rfc8259),
  [JSON Schema](https://json-schema.org),
  [MCP](https://modelcontextprotocol.io),
  [Obsidian vaults](https://help.obsidian.md/file-formats),
  [SQLite WAL](https://www.sqlite.org/wal.html),
  [SQLite-VSS](https://github.com/asg017/sqlite-vss),
  [Qdrant](https://qdrant.tech), [Chroma](https://www.trychroma.com),
  [FAISS](https://faiss.ai).

## Appendix A - Worked examples

One example per tier (`write`/`read`/`search`) plus one policy-gated
failure and one archive. Event shape shown once in §A.1 and elided
thereafter; every op emits one.

### A.1 Warm - `write` a researcher digest, then `read` it back

Request (JSON line over STDIO):

```json
{ "op": "write",
  "scope": "agent/researcher/warm/x-knowledge-base",
  "key":   "2026-04-24-digest.md",
  "value": "---\nprovenance: llm\n---\n# 2026-04-24 - X digest …",
  "metadata": { "envelope": {
    "from": "agents/researcher", "ts": "2026-04-24T20:00:00Z",
    "trace_id": "01HX...", "provenance": "llm",
    "actor": "agents/researcher", "capability": "write" } } }
```

Registry row `agent/*/warm/*` resolves to `(warm, filesystem,
agents/researcher/memory/warm/x-knowledge-base/)`; service `flock`s,
writes the file with envelope as YAML frontmatter, emits one event,
returns `{ outcome: success, tier: warm, backend: filesystem, receipt:
{ key, bytes, hash: "sha256:...", envelope: {...} } }`. Event (per
RFC 0010):

```json
{ "ts": "...", "trace_id": "01HX...", "layer": "cross-cutting",
  "op": "memory.write", "actor": "agents/researcher",
  "outcome": "success", "duration_ms": 12, "provenance": "llm",
  "inputs":  { "scope": "...", "key": "...", "bytes": 4321 },
  "outputs": { "hash": "sha256:c0ffee...", "tier": "warm" },
  "tags":    { "backend": "filesystem" } }
```

Immediate read returns `{ outcome: success, tier: warm, value:
{ content, envelope, mtime } }`.

### A.2 Cold - semantic `search`, then `upsert` a new article

```json
{ "op": "search", "scope": "global/kb/ai-agents",
  "query": "How do self-evolving agents avoid failed experiments?", "k": 3 }
```

Service resolves to `(cold, openkb, llm-kb/)`, calls
`substrate.embed(input=query)` (RFC 0002), top-k on the vector index,
backlink-expands. Response (abridged):

```json
{ "outcome": "success", "tier": "cold",
  "results": [
    { "key": "failed-experiments-log.md", "score": 0.87,
      "snippet": "An append-only log…",
      "envelope": { "provenance": "human", "actor": "user" } },
    { "key": "constitution-and-veto-gates.md", "score": 0.74 },
    { "key": "evaluation-rubric.md",          "score": 0.62 } ] }
```

A subsequent `upsert` of `memory-service-rfc.md` follows the warm
write pattern and additionally enqueues a vector-index upsert on
`system/vectors/kb`.

### A.3 Symbolic - `search` scores and `write` a row

```json
{ "op": "search", "scope": "system/scores",
  "filter": { "where": { "campaign": "daily-briefing", "score_gte": 0.7 },
              "order": "ts desc", "limit": 20 } }
```

Backend runs the equivalent
`SELECT * FROM scores WHERE campaign=? AND score>=? ORDER BY ts DESC LIMIT 20`
(prepared - never string-spliced), returning up to 20 envelope-tagged
rows. A `write` with `key: null` yields a backend-generated rowid:

```json
{ "op": "write", "scope": "system/scores", "key": null,
  "value": { "campaign": "daily-briefing", "gen": 28, "score": 0.82 },
  "metadata": { "envelope": { "provenance": "llm", "actor": "agents/analyst" } } }
```

### A.4 Vector - top-k after A.2's upsert

```json
{ "op": "search", "scope": "system/vectors/kb",
  "query": "façade over five memory tiers", "k": 1 }
```

Top hit is A.2's `memory-service-rfc.md`, similarity >= 0.9.

### A.5 Hot - registry-declared, caller-held

Cortex keeps scratch state in-process. `memory.write(scope=
"agent/cortex/hot", ...)` returns `unsupported_operation` because
`backend: ephemeral` refuses persistence. The row exists so
`policy.check` can rule on "may Cortex observe
`agent/researcher/hot`?" - the answer is no; hot is caller-local.

### A.6 Archive - warm -> cold, Constitution-safe

```json
{ "op": "archive", "scope": "agent/researcher/warm/x-knowledge-base",
  "key": "2025-12-01-digest.md" }
```

Service reads value + envelope from warm, `upsert`s into
`global/kb/archive/researcher/2025-12-01-digest.md` (with
`envelope.archived_at` / `archived_from`), replaces the warm file with
a tombstone pointing at the cold key. Warm row **NOT** deleted
(Constitution). One `op: "memory.archive"` event emitted.

### A.7 Failure - `delete` on a non-deletable scope

```json
{ "op": "delete", "scope": "global/kb/ai-agents",
  "key": "constitution-and-veto-gates.md" }
```
```json
{ "outcome": "error",
  "error": { "type": "permission_denied",
             "message": "Scope 'global/kb/ai-agents' is non-deletable.",
             "retryable": false,
             "details": { "rule": "CONSTITUTION: no memory deletion",
                          "suggested": "use memory.archive(...)" } } }
```

## Appendix B - Scope registry JSON Schema

Location: `config/schemas/memory.schema.json`. Every
`config/layers/memory.yaml` **MUST** validate at `agentctl apply -f`.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id":     "https://agent-os.example/schemas/memory.schema.json",
  "title":   "Memory Service Scope Registry",
  "type":    "object",
  "required": ["apiVersion", "kind", "spec"],
  "properties": {
    "apiVersion": { "const": "agent-os/v1" },
    "kind":       { "const": "Memory" },
    "metadata":   { "type": "object" },
    "spec": {
      "type": "object", "required": ["scopes"],
      "properties": {
        "scopes": { "type": "array", "minItems": 1,
                    "items": { "$ref": "#/$defs/scope" } } } }
  },
  "$defs": {
    "scope": {
      "type": "object", "required": ["path", "tier", "backend"],
      "properties": {
        "path":    { "type": "string",
                     "pattern": "^(agent|global|campaign|system)(/[A-Za-z0-9_.*-]+)+$" },
        "tier":    { "enum": ["hot","warm","cold","symbolic","vector"] },
        "backend": { "enum": ["ephemeral","filesystem","openkb","sqlite",
                              "sqlite-vss","qdrant","chroma","faiss"] },
        "root":              { "type": "string" },
        "db":                { "type": "string" },
        "table":             { "type": "string" },
        "collection":        { "type": "string" },
        "dimension":         { "type": "integer", "minimum": 1 },
        "retention_days":    { "type": ["integer","null"], "minimum": 0 },
        "allow_delete":      { "type": "boolean", "default": true },
        "max_value_bytes":   { "type": "integer", "minimum": 0 },
        "prune_below_score": { "type": "number" }
      },
      "allOf": [
        { "if":   { "properties": { "backend": { "const": "filesystem" } } },
          "then": { "required": ["root"] } },
        { "if":   { "properties": { "backend": { "const": "sqlite" } } },
          "then": { "required": ["db","table"] } },
        { "if":   { "properties": { "tier": { "const": "vector" } } },
          "then": { "required": ["db","collection","dimension"] } }
      ]
    }
  }
}
```

## Appendix C - Changelog

| Date       | Change                                     |
|------------|--------------------------------------------|
| 2026-04-24 | Initial draft                              |
