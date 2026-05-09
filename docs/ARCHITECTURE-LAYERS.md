# Agent-OS: A Layered Architecture for Self-Evolving AI Systems

> A generic reference model for independent development and understanding
> of agentic AI systems. Inspired by the UNIX / POSIX /
> OSI layering philosophy - each layer exposes a small, stable, non-redundant
> contract that layers above can rely on without understanding what's below.

**Status:** Draft v1 - 2026-04-24
**Illustrative deployment:** a local-first stack using file-system
coordination, local model inference, and version-controlled evolution
(for example Git).

---

## 1. Design principles

1. **Non-redundant separation of capabilities.** Each layer does one thing. If
   two layers both "orchestrate" or both "evaluate," the abstraction is broken.
2. **Stable upward contracts.** Layer N+1 only depends on Layer N's API, never
   on its internals. You can swap Ollama for vLLM without touching campaigns.
3. **Downward ignorance.** Layer N has no idea a Layer N+1 exists. L1 doesn't
   know the word "agent." L4 doesn't know the word "campaign."
4. **Orthogonal cross-cutting services.** Concurrency, memory, telemetry,
   policy, and identity touch every layer but are not layers themselves.
5. **Declarative at the top, imperative at the bottom.** Campaigns declare
   *what*. Conductor decides *when*. Agents decide *how*. Substrate does *it*.

---

## 2. The layer stack

```
+------------------------------------------------------------------------+
|                     AGENT-OS LAYERED ARCHITECTURE                      |
|                  (example deployment -> generic reference)              |
+------------------------------------------------------------------------+
|                                                                        |
|  L7  INTERFACE     | Human <-> System surface                            |
|                    | Discord | Dashboard | CLI | Webhooks | Skills     |
|                    | API: channel.publish/subscribe, query, command    |
|   -----------------+------------------------------------------------   |
|  L6  MISSION       | Declarative goals (the "applications")            |
|                    | Campaign manifests (YAML): topic, schedule,       |
|                    | prompt, rubric, inbox, conclusions                |
|                    | API: campaign.create/activate/dispatch/results    |
|   -----------------+------------------------------------------------   |
|  L5  GENOME        | Meta-control: how the system improves itself      |
|                    | evaluate | hypothesize | implement | verify |     |
|                    | revert | audit | constitution                     |
|                    | API: evaluate, propose, apply, verify, rollback   |
|   -----------------+------------------------------------------------   |
|  L4  CONDUCTOR     | Workflow orchestration + concurrency control      |
|                    | scheduler | message bus | locks | gates |         |
|                    | pipes | fan-out/in                                |
|                    | API: dispatch, schedule, pipe, lock, barrier      |
|   -----------------+------------------------------------------------   |
|  L3  AGENT         | Cognitive units (role + prompt + tools + memory)  |
|                    | Researcher | Analyst | Cortex | Herald | Orchest. |
|                    | API: agent.create, agent.invoke, agent.state      |
|   -----------------+------------------------------------------------   |
|  L2  CAPABILITY    | Tools: external integrations (POSIX for AI)       |
|                    | search | kb | http | git | exec | file | post     |
|                    | API: tool.invoke(name, args) -> result             |
|   -----------------+------------------------------------------------   |
|  L1  SUBSTRATE     | Model inference runtime + model router            |
|                    | Ollama | vLLM | llama.cpp | OpenAI | Anthropic    |
|                    | API: infer, embed, tokenize, acquire/release      |
|   -----------------+------------------------------------------------   |
|  L0  COMPUTE       | Physical: GPU | CPU | RAM | disk | network        |
|                                                                        |
+------------------------------------------------------------------------+
|                                                                        |
|   CROSS-CUTTING (orthogonal services, touch every layer)              |
|                                                                        |
|      TELEMETRY     logs, traces, metrics, scores DB                   |
|      POLICY        constitution, sandboxing, veto, allowlists         |
|      MEMORY        hot (context) | warm (working files) | cold (KB)   |
|      CONCURRENCY   locks, batching, work-stealing, fan-out            |
|      IDENTITY      who/what can call whom; provenance                 |
|                                                                        |
+------------------------------------------------------------------------+
```

---

## 3. Layer-by-layer specification

### L0 - Compute

**Role:** Physical resources. Not software.

**Resources:** GPU (VRAM), CPU, RAM, disk, network.

**Example:** `a single local GPU workstation`.

**Why it matters:** Determines which L1 is viable. 16 GB VRAM caps you at
~31B-parameter Q4 models. If you had an H100 (80 GB), you could run a 70B
model at higher precision and L1's model-router decisions change entirely.

---

### L1 - Substrate (Inference Runtime)

**Role:** Turn prompts into completions. Nothing else.

**Does NOT know about:** tools, agents, campaigns, Discord, evolution.

**API:**
```python
infer(model: str, prompt: str, params: dict) -> Completion
embed(model: str, text: str) -> Vector
tokenize(model: str, text: str) -> list[int]
acquire(resource: str) -> None   # concurrency control
release(resource: str) -> None
list_models() -> list[ModelMetadata]
```

**Implementations:** Ollama, vLLM, llama.cpp, TGI, OpenAI API, Anthropic API,
Bedrock, Azure.

**Sub-layer - Model Router (often missing in early deployments):** L1 should route
`infer(task_class, prompt)` to the right model based on a routing table:
```yaml
scoring:     { model: gemma4:8b,    temp: 0.1 }
synthesis:   { model: gemma4:31b,   temp: 0.7, top_p: 0.9 }
embedding:   { model: nomic-embed-text }
code_gen:    { model: qwen2.5-coder:14b, temp: 0.2 }
```
This makes L1 multi-model without L2+ knowing or caring.

**Illustrative setup:** a loopback inference daemon (for example Ollama on
`127.0.0.1` at its default listen port), often with a single pinned model
such as `gemma4:31b`. A task-class routing table may be *not yet implemented*
(common architectural debt).

---

### L2 - Capability (Tools)

**Role:** POSIX for AI. External integrations exposed as callable tools.

**Does NOT know about:** which agent is calling, what the task is for, what
will be done with the result. Stateless, idempotent where possible.

**API:**
```python
invoke(tool: str, args: dict) -> Result
register(tool: str, schema: JSONSchema, handler: Callable) -> None
list_tools() -> list[ToolDescriptor]
```

**Canonical tool taxonomy:**
| Category | Examples |
|----------|----------|
| Information retrieval | web search, KB query, vector search |
| I/O | file read/write, http_get, http_post |
| Communication | Discord post, email, Slack, webhook |
| Code / system | shell exec, git ops, sandbox run |
| Memory | kv_read, kv_write, vector_upsert |

**Illustrative layout:** per-role tool scripts under `agents/<role>/tools/`
(for example search, knowledge-base query, synthesis) and shared adapters
under `infrastructure/scripts/`; a project-local knowledge base directory
such as `kb/`.

**Gap:** a unified tool registry with schema enforcement. Ad-hoc scripts
often lack machine-readable descriptors a planner agent could introspect.

---

### L3 - Agent (Cognitive Unit)

**Role:** Turn input into output via a role, prompt, set of tools, and memory.

**Does NOT know about:** cron, dispatch, evolution, campaigns. An agent is a
pure function of `(input, state) -> (output, new_state)`.

**API:**
```python
create(role: str, prompt: str, tools: list[str], memory_scope: str) -> AgentId
invoke(agent: AgentId, input: str) -> Output
read_state(agent: AgentId) -> Memory
write_state(agent: AgentId, delta: dict) -> None
```

**Canonical agent archetypes:**
| Archetype | Purpose | Example |
|-----------|---------|---------|
| Producer | Generate content | Researcher |
| Critic / Judge | Score content | Analyst |
| Planner / Architect | Propose changes | Cortex |
| Messenger / Bridge | Move data across boundaries | Herald |
| Scheduler / Dispatcher | Decide what runs | Orchestrator |

Any sufficiently complex agent system will have all five.

**Illustrative layout:** `agents/{researcher, analyst, cortex, herald,
orchestrator}/` (names are examples) with `run.sh`, `prompt.md`, `tools/`,
`memory/`.

---

### L4 - Conductor (Orchestration + Concurrency)

**Role:** Decide *when* and *where* work happens. Route messages. Enforce
synchronization. Does not decide *what* the work is or *how* to do it.

**Does NOT know about:** campaign semantics, evolution, model choice.
Just moves typed envelopes between endpoints on a schedule.

**API:**
```python
dispatch(task: Message, target: AgentId) -> TaskId
schedule(workflow: Workflow, cron: str) -> JobId
pipe(producer: AgentId, consumer: AgentId) -> PipeId  # chained agents
lock(resource: str, owner: str, timeout_s: int) -> Lease
barrier(events: list[Event]) -> None                  # wait for all
gate(condition: Predicate, a: Branch, b: Branch) -> Branch
fan_out(task: Message, targets: list[AgentId]) -> list[TaskId]
fan_in(task_ids: list[TaskId]) -> list[Result]
```

**Patterns this layer implements:**
- Cron-based dispatch (scheduled work)
- Event-driven dispatch (reactive work)
- Message queues / dropboxes (asynchrony)
- Channels / topics (pub/sub)
- Locks and barriers (synchronization)
- Circuit breakers (graceful degradation)

**Illustrative layout:** `infrastructure/scripts/{tick.sh, dispatch.sh,
post.sh, mirror.sh}`, `coordination/{dropbox, channels}/`, and an
operator-chosen lock file (for example under `state/locks/`). Cron may
drive `tick.sh` on a fixed interval.

**Leakiness to avoid:** one script that both routes work (L4) *and* triggers
evolution (L5). Prefer separation: the tick dispatches work; evolution
scheduling remains a Genome concern.

---

### L5 - Genome (Self-Evolution)

**Role:** The meta-control loop that modifies the system itself. This is the
layer that distinguishes a self-improving system from a static one. **This
layer is the architectural differentiator** - almost no other open-source
agent framework (CrewAI, AutoGen, LangGraph) has an L5.

**Does NOT know about:** Discord, campaigns, or specific agents. It just
measures -> hypothesizes -> applies -> verifies whatever system it's given.

**API:**
```python
evaluate(state: SystemState) -> Evaluation
hypothesize(eval: Evaluation, history: list[Change]) -> Proposal
apply(proposal: Proposal) -> Branch         # git-style
verify(branch: Branch) -> Outcome           # tests pass?
commit(branch: Branch) -> Generation        # merge
revert(branch: Branch) -> None              # rollback
audit() -> list[Generation]                 # changelog
```

**The five-step evolution cycle (canonical):**
```
  +----------+     +--------------+     +----------+
  | Evaluate | --> | Hypothesize  | --> | Implement|
  +----------+     +--------------+     +-----+----+
       ^                                      |
       |                                      v
  +----+------+                         +---------+
  | Audit/Log | <-- commit <-- Verify < | Branch  |
  +-----------+        |                +---------+
                       +-- revert (on failure)
```

**Governance primitives also live here:**
- **Constitution** - immutable rules the evolution loop must respect
- **Failed experiments log** - don't repeat what already failed
- **Rate limits** - max N generations/day, auto-pause after K failures
- **Veto gates** - humans can override without approving

**Illustrative layout:** genome tools under `agents/cortex/tools/` and
`agents/analyst/tools/`, plus `genome/{generation.json, CONSTITUTION.md}` and
an append-only evolution log under `coordination/channels/evolution/`.

---

### L6 - Mission (Applications)

**Role:** Declarative domain-specific goals. Each mission is an "app" that
bundles a topic, a schedule, a prompt, a scoring rubric, and data inputs.

**Does NOT know about:** which model, which agent, how orchestration works.
Mission authors describe *what they want*, not *how to get it*.

**API:**
```python
create(manifest: CampaignManifest) -> CampaignId
activate(id: CampaignId) -> None
deactivate(id: CampaignId) -> None
dispatch(id: CampaignId) -> TaskId          # manually trigger
results(id: CampaignId) -> list[Conclusion]
status(id: CampaignId) -> CampaignStatus
```

**Mission manifest schema (generic):**
```yaml
name: <slug>
description: <one-line>
schedule: <cron>                      # when to dispatch
prompt: <how to think about the task>
rubric:                               # how to score
  relevance: { weight: 0.25, ... }
  accuracy: { weight: 0.2, ... }
  novelty: { weight: 0.2, ... }
  ...
min_score: 0.7                        # publish threshold
inputs:
  inbox: <path>                       # user-provided materials
  context: <path>                     # static reference
outputs:
  conclusions: <path>
  metrics: <path>
```

**Illustrative layout:** `campaigns/*/campaign.yaml` with `inbox/`,
`context/`, `conclusions/`, `metrics/`, `workspace/` subdirectories. Example
mission slugs: `daily-briefing`, `bookmark-digest`.

---

### L7 - Interface (Human <-> System)

**Role:** Everything humans see or touch. Nothing below L7 should reference
a specific channel or UI.

**Does NOT know about:** evolution mechanics, model choice, agent internals.
Just publishes structured events and exposes queries/commands.

**API:**
```python
publish(channel: str, msg: Message) -> None
subscribe(channel: str, handler: Callable) -> Subscription
query(view: str, params: dict) -> StateSnapshot
command(action: str, args: dict) -> Result
notify(user: str, level: str, msg: str) -> None
```

**Canonical interface surfaces:**
| Surface | Use case |
|---------|----------|
| Chat (Discord/Slack) | Real-time conversation, notifications |
| Dashboard (web) | Structured visualization, trends |
| CLI | Operator commands, debugging |
| Webhooks / API | External integrations |
| Skills (agentic IDE) | IDE-style interactive workflows |

**Illustrative surfaces:** team chat (for example Discord) mirrored by
automation, a loopback-only operator dashboard bound to a non-privileged
port, IDE-integrated skills, and a configurable task-handoff directory for
human–agent bridging (path is deployment-specific, not normative).

---

## 3a. The three planes (layers x verticals)

The L0-L7 stack is the **operational plane** (the data plane, in Kubernetes
terms). Parallel to it, two orthogonal **vertical planes** provide central
management and uniform monitoring:

```
+---------------------------------------------------------------------------+
|                    AGENT-OS - 3D ARCHITECTURE                             |
|           (Operational layers x Control/Observability verticals)          |
+---------------------------------------------------------------------------+
|                                                                           |
|       +---------------+   +---------------------+   +-----------------+   |
|       | CONTROL PLANE |   |  OPERATION (L0-L7)  |   | OBSERVABILITY   |   |
|       |  (config in)  |   |    (data plane)     |   | PLANE (signals  |   |
|       |               |   |                     |   |       out)      |   |
|       +---------------+   +---------------------+   +-----------------+   |
|       |               |   |                     |   |                 |   |
|       |  config/      |-->|  L7  Interface      |-->|  events.jsonl   |   |
|       |  schemas/     |   |  L6  Mission        |   |  metrics DB     |   |
|       |  policies/    |-->|  L5  Genome         |-->|  traces         |   |
|       |  agentctl CLI |   |  L4  Conductor      |   |  health probes  |   |
|       |  ctrl daemon    |-->|  L3  Agent          |-->|  alerts         |   |
|       |               |   |  L2  Capability     |   |  dashboards     |   |
|       |  apply/diff   |-->|  L1  Substrate      |-->|  handlers/*     |   |
|       |  reload/scale |   |  L0  Compute        |   |                 |   |
|       |               |   |                     |   |                 |   |
|       +-------+-------+   +----------+----------+   +--------+--------+   |
|               |                      |                       |            |
|               +----------+-----------+-----------+-----------+            |
|                          |                       |                        |
|                          v                       v                        |
|                   +-------------+         +--------------+                |
|                   | agentctl    |         | dashboard /  |                |
|                   | (operator)  |         | Discord/CLI  |                |
|                   +-------------+         +--------------+                |
|                                                                           |
+---------------------------------------------------------------------------+
```

Every L0-L7 layer has **two orthogonal ports**:
- **Config-in** from Control Plane - "what should I be doing?"
- **Events-out** to Observability Plane - "what am I actually doing?"

That uniformity is what makes "centrally managed, uniformly monitored"
achievable. Without it, each layer invents its own config format and its own
logging convention - which is exactly the state of most AI agent systems today.

### 3a.1 Control Plane

**Role:** Single source of truth for *what the system should be doing*.
Declarative. Versioned. Hot-reloadable where safe.

**Config hierarchy** (Kubernetes ConfigMap style):

```
config/
+-- system.yaml                   # global defaults
+-- layers/
|   +-- L1-substrate.yaml         # model router, worker pools
|   +-- L2-capability.yaml        # tool timeouts, retries
|   +-- L3-agents/
|   |   +-- researcher.yaml
|   |   +-- analyst.yaml
|   |   +-- cortex.yaml
|   +-- L4-conductor.yaml         # cron schedule, locks, channels
|   +-- L5-genome.yaml            # rubric, rate limits, pause thresholds
|   +-- L6-missions/
|   |   +-- daily-briefing.yaml
|   |   +-- bookmark-digest.yaml
|   +-- L7-interface.yaml         # Discord channels, dashboard port
+-- policy/                       # enforced, not just declared
|   +-- constitution.md
|   +-- tool-allowlist.yaml
|   +-- rate-limits.yaml
+-- schemas/                      # JSON Schema per layer
    +-- *.schema.json
```

**Merge order:** `system.yaml` -> `layers/*.yaml` -> env vars -> CLI overrides.

**Example config that fixes today's hardcoded-model debt:**

```yaml
# config/layers/L1-substrate.yaml
apiVersion: agent-os/v1
kind: Substrate
metadata:
  layer: L1
spec:
  router:
    scoring:   { model: gemma4:8b,   temperature: 0.1, max_tokens: 1024 }
    synthesis: { model: gemma4:31b,  temperature: 0.7, top_p: 0.9,
                 max_tokens: 4096 }
    code_gen:  { model: qwen2.5-coder:14b, temperature: 0.2 }
    embedding: { model: nomic-embed-text }
  workers:
    count: 1                # 1 GPU -> 1 worker; raise with vLLM batching
    timeout_s: 600
  lock:
    path: ${AGENT_OS_STATE_DIR}/locks/substrate.lock
    type: exclusive
```

**Control Plane API:**
```
config.get(path)                  # read current (effective, merged)
config.set(path, value)           # write to source; validated vs schema
config.diff(file)                 # preview impact before apply
config.apply(file | tree)         # commit + reload affected layers
config.watch(path, handler)       # subscribe to live changes
config.validate(file)             # dry-run against schemas

layer.status(L)                   # current state
layer.reload(L)                   # hot reload
layer.restart(L)                  # cold restart
layer.scale(L, n)                 # horizontal scale

policy.check(op, actor, target)   # enforce allowlists -> bool + reason
```

**Operator CLI (`agentctl`):**
```bash
agentctl config get L1.router.synthesis.model       # gemma4:31b
agentctl config set L1.router.scoring.model gemma4:8b
agentctl apply -f config/layers/L5-genome.yaml      # hot reload
agentctl diff -f new-config/                        # preview
agentctl status                                     # health of all layers
agentctl tail --layer=L5 --follow                   # stream L5 events
agentctl trace <trace_id>                           # causal chain
agentctl scale L1 --workers=4
agentctl pause L5                                   # suspend evolution
```

### 3a.2 Observability Plane

**Role:** Single append-only view of *what the system is actually doing*.
All dashboards, scores DBs, and alerts are derived views over this one stream.

**The one event envelope** - logs, metrics, traces all fit this shape:

```json
{
  "ts": "2026-04-24T20:00:00Z",
  "trace_id": "abc123",
  "parent_trace": "abc122",
  "layer": "L5",
  "op": "verify",
  "actor": "cortex",
  "level": "info",
  "outcome": "success",
  "duration_ms": 142000,
  "provenance": "llm",
  "inputs":  { "branch": "gen/028/..." },
  "outputs": { "tests_passed": true, "generation": 28 },
  "tags":    { "campaign": "daily-briefing", "model": "gemma4:31b" }
}
```

- **Logs** = filter on `level`, pretty-print.
- **Metrics** = aggregate over `(op, outcome)` time windows.
- **Traces** = follow `trace_id` across layers.

**Observability Plane API:**
```
event.emit(layer, op, data)                # every layer calls this
event.query(filter, since, limit)          # SQL-ish over the bus

metric.incr(name, tags)                    # counter
metric.gauge(name, value, tags)            # gauge
metric.observe(name, value, tags)          # histogram

trace.start(name) -> trace_id              # new root span
trace.child(parent) -> trace_id            # child span
trace.end(trace_id, outcome)               # close

health(L) -> HealthStatus                  # per-layer probe
alert.register(rule, handler)              # threshold/anomaly
```

**Pluggable handlers** (Kubernetes-style):

```yaml
# config/layers/observability.yaml
observability:
  handlers:
    - type: stdout
      level: info
    - type: jsonl
      path: /var/log/agent-os/events.jsonl
      rotate: daily
    - type: sqlite
      path: data/events.db
      batch_size: 100
    - type: discord
      channel: "#system-alerts"
      min_level: error
      throttle: 5m
    - type: dashboard
      endpoint: /api/events
    - type: prometheus
      port: 9090
      metric_filter: "latency_ms|error_rate|qps"
```

Adding a new sink = one YAML entry, zero code changes.

**Per-layer health contract** - every L0-L7 component implements:

```
health() -> {
  status:  "ready" | "degraded" | "failing" | "paused",
  message: "<one line>",
  checks: [
    { name: "ollama_reachable", ok: true,  detail: "200 OK in 12ms" },
    { name: "disk_space",       ok: true,  detail: "45 GB free" },
    { name: "gpu_vram",         ok: false, detail: "15.2/16 GB - tight" }
  ],
  last_ok:   "2026-04-24T19:50:00Z",
  last_fail: null
}
```

`agentctl status` aggregates them into one screen. Discord `#incidents`
fires if any layer flips to `failing`.

### 3a.3 Why this directly buys what the operator needs

| Operator need | Plane that delivers | How |
|---------------|---------------------|-----|
| Central management | Control | `agentctl apply -f config/` |
| Individual monitoring | Observability | `event.query(layer=L3)` |
| Uniform monitoring | Observability | one envelope -> one dashboard view |
| Scaling | Control | `agentctl scale L1 --workers=4` |
| Correctness | both | Control enforces schemas; Observability exposes drift |
| Tuning | Control | `config.set -> reload`; Observability shows impact |
| Health monitoring | Observability | per-layer `health()` + alerts |

### 3a.4 Where typical deployments stand (consolidation, not invention)

Everything needed often already exists in rough form—as several formats,
multiple query surfaces, and limited uniformity. The work ahead is
*consolidation*.

| Plane | What often exists | Where (illustrative) | Gap |
|-------|-------------------|----------------------|-----|
| Control | flat env files, per-mission YAML, generation state, hardware profiles, vendor IDE config | scattered | unified schema, `agentctl`, hot-reload, diff/apply |
| Operation | L0-L7 | `agents/`, `infrastructure/`, `campaigns/`, `genome/` | Model Router, memory service |
| Observability | SQLite scores, ephemeral log files, dashboard, chat channels, evolution changelog | scattered | one event bus, standard envelope, health registry, pluggable handlers |

---

## 4. Cross-cutting services

These are not layers - they are properties that must be designed-in across
multiple layers. Think: logging, transactions, security in classical systems.

### 4.1 Telemetry

Structured events emitted by every layer to a single bus:
```json
{"layer": "L5", "op": "verify", "agent": "cortex", "gen": 28,
 "outcome": "success", "duration_s": 142, "ts": "..."}
```

This gives you **causal traceability** across layers. When a mission scores
0.6, you can trace back: L6 campaign -> L4 dispatch -> L3 researcher.invoke ->
L1 infer(gemma4:31b) -> see the prompt, the completion, the score.

**Typical gap:** a scores database and ad hoc log files, informal and not
yet a single event bus.

### 4.2 Policy

Rules enforced at multiple layers:
- **L2** - tool allowlist per agent
- **L3** - which agents can invoke which tools
- **L4** - rate limits, budgets, circuit breakers
- **L5** - constitution (immutable), validation gates on code changes
- **L7** - human veto

**Typical:** `genome/CONSTITUTION.md`, target-file allowlists in genome
implement tooling, consecutive-failure auto-pause in verification scripts.

### 4.3 Memory

Hierarchical, like CPU caches:
| Tier | Scope | Latency | Durability |
|------|-------|---------|------------|
| Hot | Current context window | µs | Ephemeral |
| Warm | Working files (`memory/warm/*.md`) | ms | Days |
| Cold | Knowledge base (OpenKB) | s | Permanent |
| Symbolic | Relational DB (SQLite) | ms | Permanent |
| Vector | Embedding index | ms | Permanent |

API: `memory.write(scope, key, value)`, `memory.read(scope, key)`,
`memory.search(scope, query, k)`.

**Typical:** scattered per-agent warm memory (`agents/*/memory/warm/`), a
project-local knowledge base directory, and SQLite for scores. No unified
memory API yet.

### 4.4 Concurrency

Not a single layer - a property designed at L1 (inference workers) and L4
(dispatch parallelism).

**Typical:** serialized via a single-writer inference lock (correct for one
GPU). To scale:
- L1: vLLM with continuous batching, or N workers on N GPUs
- L4: `fan_out` / `fan_in` primitives, work-stealing queue
- L6: independent missions run concurrently (already supported
      declaratively, serialized in practice by the GPU lock)

### 4.5 Identity & Provenance

Every message carries `from`, `to`, `ts`, and ideally:
- `provenance`: LLM, tool, human, cron
- `auth`: which agent is authorized to perform this op
- `trace_id`: link across layers

**Typical:** `from:` and `to:` headers in coordination messages; provenance
tags and trace IDs may be missing.

---

## 5. Reusability matrix

What you write for a new AI system depends on what's different from existing
systems. The layered architecture makes reuse explicit:

| To build | You write | You reuse (unchanged) |
|----------|-----------|----------------------|
| A CrewAI-style multi-agent app | L6 + L7 | L1-L5 |
| A new self-improving system | L5 + L6 + L7 | L1-L4 |
| A new model serving stack | L1 | L0 |
| A new tool / integration | L2 | L1 |
| A new agent framework (replacing a given IDE skill runtime) | L3 + L4 | L1-L2 |
| A new UI / dashboard | L7 | L1-L6 |
| A new evaluation rubric | Part of L5 | L1-L4, L6 |
| Port to a cloud LLM (OpenAI/Anthropic) | L1 adapter | L2-L7 |

**The moat of any self-evolving agent system is L5 (Genome).** L1-L4 are
well-solved commodity infrastructure. L6-L7 are product concerns. L5 is
where novel IP lives.

---

## 6. Mapping: example stack -> this reference

| Layer | Generic concept | Illustrative artefacts |
|-------|-----------------|------------------------|
| L0 | Compute | local GPU workstation |
| L1 | Substrate | Ollama + `gemma4:31b` (single model, no router) |
| L2 | Capability | tool scripts (search, KB, post, mirror), knowledge base, git |
| L3 | Agent | `agents/{researcher, analyst, cortex, herald, orchestrator}/` |
| L4 | Conductor | `tick.sh`, `dispatch.sh`, `coordination/{dropbox, channels}/`, substrate lock helper |
| L5 | Genome | evaluate / hypothesize / implement / verify tooling, `genome/{generation.json, CONSTITUTION.md}`, evolution changelog |
| L6 | Mission | `campaigns/*/campaign.yaml`, `inbox/`, `context/`, `conclusions/` |
| L7 | Interface | chat channels, operator dashboard, IDE skills, configurable task-handoff directory |
| vertical Telemetry | - | scores database, dashboard, log files under operator-chosen paths |
| vertical Policy | - | `genome/CONSTITUTION.md`, validation gates in genome tooling, auto-pause in verification |
| vertical Memory | - | `agents/*/memory/{warm, cold}/`, project KB directory, SQLite scores store |
| vertical Concurrency | - | exclusive lock on shared inference resource (path is deployment-specific) |
| vertical Identity | - | `from:`/`to:` headers in messages; provenance may be partial |

**A common informal three-layer view maps to this as:**
- **Skill runtime (bottom)** ~ L1 + L2 + part of L3 (agent runtime / tool registry)
- **Middle (orchestration + evolution)** ~ L3 + L4 + L5
- **Campaigns (top)** ~ L6 + L7

The "middle layer" name should be **Conductor** if you want one word;
**Conductor + Genome** if you want honesty about the two distinct concerns
that live there (orchestration vs. self-modification).

---

## 7. Honest assessment: where example stacks honor the layers, and where they cheat

### Honors the layering well

- **L1 isolation** - swapping one model family for another should require
  only substrate configuration changes. Agents and campaigns should not change.
- **L2 tool separation** - tools are individual scripts with clear inputs
  and outputs.
- **L6 declarative missions** - new campaigns are YAML-only.
- **L5 git-based evolution** - branches per generation, verifiable
  rollback, permanent audit trail.
- **L4 filesystem-as-bus** - simple, debuggable, survives restarts.

### Cheats / leaks

- **L1 has no router.** A single hardcoded model string across scripts means
  scoring, classification, synthesis, and code generation cannot be tuned
  independently.
- **L4<->L5 bleed.** `tick.sh` does both workflow dispatch (L4) and
  evolution scheduling (L5). Should be separated.
- **L3 owns memory.** Each agent has its own `memory/warm/`. A shared
  memory service would be cleaner.
- **No unified event bus.** Telemetry is scattered across SQLite,
  logs, and coordination files.
- **Tools have no machine-readable schema.** A planner agent can't
  introspect them.
- warning **No provenance tagging.** We can't automatically distinguish
  LLM-generated content from human-edited content downstream.

---

## 8. Refactor backlog (honoring the layers, in priority order)

### Operational plane

1. **Extract a Model Router in L1.** Config-driven routing table. Small win,
   large downstream benefit (speed + novelty).
2. **Separate L4 cron from L5 evolution scheduling.** `tick.sh` should only
   dispatch; an independent scheduler decides when Cortex runs.
3. **Unified tool registry with JSON schemas.** Let a future planner agent
   discover and compose tools.
4. **Shared memory service.** Replace `agents/*/memory/` with a
   `memory.read/write/search(scope, key, ...)` API backed by KV + vector.
5. **Provenance tagging.** Every output carries `source: llm|tool|human`
   and the causal `trace_id`.

### Control plane

6. **Consolidate all config under `config/` with per-layer YAML and JSON
   Schemas.** Replace ad hoc env files + scattered `.json`/`.yaml` files with
   one hierarchical tree.
7. **`agentctl` operator CLI.** Single entry point for
   `get/set/diff/apply/status/tail/trace/scale`. Thin shell over the config
   tree and event bus.
8. **Lightweight controller daemon.** Watches `config/` for changes,
   validates against schemas, invokes `reload`/`restart` per layer.
   Cron-triggered is fine; no need for a separate daemon initially.
9. **Config schema registry.** JSON Schemas for every layer's config so
   `config.validate` is mechanical and self-documenting.

### Observability plane

10. **Unified event envelope + JSONL bus.** Replace scattered logs with
    one append-only `events.jsonl`. Every layer emits; handlers subscribe.
    Derive `scores.db`, dashboard, Discord mirroring from this one stream.
11. **Per-layer `health()` contract.** Each layer's `run.sh` gets a
    `--health` flag returning the standard status JSON. Aggregate in
    dashboard + Discord `#incidents`.
12. **Pluggable handlers with throttling/rate-limits.** Declarative YAML
    list of sinks (stdout, JSONL, SQLite, Discord, Prometheus). Add a new
    sink = one entry, no code change.

---

## 9. Further reading / intellectual lineage

- **Karpathy - "LLM OS":** the LLM-as-CPU analogy (context window = RAM,
  tools = I/O, filesystem, network card).
- **UNIX philosophy:** each program does one thing well; programs are
  filters on streams. Directly inspires L2 (tools) and L4 (pipes).
- **OSI seven-layer model:** the discipline of non-redundant layer
  responsibilities. Directly inspires the test in §1.
- **Autopoiesis (Maturana & Varela):** the biological notion of a system
  that produces and maintains itself. The theoretical grounding for L5.
- **Evolutionary computation / genetic programming:** the specific
  pattern in L5 (mutate -> evaluate -> select -> commit).
- **POSIX:** the canonical example of a stable, non-redundant systems
  API that survived decades of implementation churn underneath it. The
  goal for L1-L7 here.

---

*Last updated: 2026-04-24.*
