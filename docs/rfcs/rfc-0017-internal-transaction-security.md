# RFC 0017 - Internal Transaction Security

| Field         | Value                                       |
|---------------|---------------------------------------------|
| Number        | 0017                                        |
| Title         | Internal Transaction Security               |
| Status        | Draft                                       |
| Type          | Standards Track                             |
| Layer / Plane | Cross-cutting                               |
| Author        | Agent-OS maintainers                        |
| Created       | 2026-04-25                                  |
| Updated       | 2026-04-25                                  |
| Supersedes    | -                                           |
| Superseded-by | -                                           |
| Requires      | RFC 0003, RFC 0004, RFC 0005, RFC 0006, RFC 0010, RFC 0011, RFC 0012, RFC 0013 |
| Companion     | RFC 0016                                    |

## Abstract

This RFC defines security rules for internal Agent-OS transactions: messages
between agents, tool invocations, memory operations, conductor dispatches,
genome changes, and derived artifacts. It standardizes provenance, identity,
replay protection, tamper evidence, idempotency, policy checks, and audit.
The goal is to prevent confused-deputy failures and LLM-originated privilege
escalation while preserving the file-system bus and local-first design.

## Status of this memo

Draft. This RFC tightens internal behavior without requiring a rewrite of
existing v0 coordination messages. It builds on RFC 0012 v0 compatibility.

## 1. Introduction

### 1.1 Motivation

External security controls are not enough for agentic systems. Once input is
inside the system, agents transform it, call tools, write memory, and trigger
other agents. A malicious or mistaken internal message can be as dangerous as
an external request. Internal transactions need explicit identity, provenance,
authority, replay handling, and audit.

### 1.2 Scope

In scope:

- Agent-to-agent messages and conductor dispatches
- Tool invocation requests and responses
- Memory service transactions
- Genome/self-evolution transactions
- Message signing, replay protection, idempotency, and tamper evidence
- Policy checks and audit events

### 1.3 Non-goals

Out of scope:

- Public ingress authentication. See RFC 0016.
- Detailed policy language. See RFC 0013.
- Model training data governance, except for provenance references.

### 1.4 Terminology

**Transaction** means one state-changing internal operation or one internal
message that may cause such an operation. **Root transaction** means a
transaction with no parent. **Derived transaction** means a transaction created
while processing another transaction.

## 2. Requirements

- **REQ-1 (MUST):** Every new internal transaction MUST carry or derive an
  RFC 0012 envelope.
- **REQ-2 (MUST):** Consumers MUST accept RFC 0012 v0 messages but MUST
  canonicalize them to v1 before policy checks and event emission.
- **REQ-3 (MUST):** State-changing transactions MUST have `msg_id`,
  `trace_id`, `from`, `to`, `type`, `provenance`, and `ts` after
  canonicalization.
- **REQ-4 (MUST):** Derived transactions MUST preserve `trace_id` and set
  `parent_msg` to the message that caused them.
- **REQ-5 (MUST):** Consumers MUST deduplicate state-changing transactions by
  `msg_id` or idempotency key.
- **REQ-6 (MUST):** Sensitive transactions MUST be signed or approved by a
  trusted actor before execution.
- **REQ-7 (MUST):** Missing provenance MUST canonicalize to `unknown` and
  policy MUST treat it as untrusted.
- **REQ-8 (MUST):** Tool calls, memory writes, file writes, git operations,
  lock breaking, and control-plane changes MUST call the RFC 0013 PEP.
- **REQ-9 (MUST):** LLM output MUST NOT be executed as code, shell, SQL, or
  policy without validation by a non-LLM parser or gate.
- **REQ-10 (MUST):** Tool outputs consumed by other tools MUST be validated
  against expected schema or treated as untrusted text.
- **REQ-11 (MUST):** Memory reads MUST enforce scope; memory writes MUST
  record actor, provenance, trace id, and source message.
- **REQ-12 (MUST):** Agents MUST NOT read another agent's private memory
  unless policy grants that exact scope.
- **REQ-13 (MUST):** Genome writes and merges MUST require human provenance,
  an approved signed envelope, or a policy rule explicitly allowing
  LLM-provenance proposals followed by verification.
- **REQ-14 (MUST):** Internal transaction failures, policy denials, replay
  rejects, signature failures, and sandbox violations MUST emit RFC 0010
  events.
- **REQ-15 (SHOULD):** Internal signatures SHOULD use HMAC-SHA-256 for
  single-host deployments and asymmetric signatures or workload identity for
  multi-host deployments.
- **REQ-16 (SHOULD):** Build, model, prompt, and tool artifacts SHOULD carry
  supply-chain provenance for promotion into trusted runtime use.
- **REQ-17 (MAY):** Existing file-drop deployments MAY keep Markdown bodies,
  provided the frontmatter canonicalizes to an RFC 0012 envelope.
- **REQ-18 (MUST):** File-drop producers MUST write via temporary file,
  fsync where available, and atomic rename.
- **REQ-19 (MUST):** Each dropbox MUST have an explicit writer allowlist.
  Missing writer allowlist means only the Conductor may write.
- **REQ-20 (MUST):** Invalid, unauthorized, replayed, or unparseable
  messages MUST move to `.deadletter/` with an error envelope. They MUST NOT
  be deleted silently.
- **REQ-21 (MUST):** Tools MUST declare one or more risk categories from
  `retrieval`, `memory`, `io`, `communication`, and `code`.
- **REQ-22 (MUST):** Network egress is denied unless declared by descriptor
  and allowed by policy.

## 3. Design

### 3.1 Transaction classes

| Class | Examples | Required controls |
|-------|----------|-------------------|
| `read` | memory read, status query | envelope, scope check, event optional |
| `write` | memory write, campaign output | envelope, policy check, audit |
| `invoke` | tool call, model call | descriptor allowlist, policy, timeout |
| `dispatch` | conductor file-drop | dedup, parent trace, policy |
| `privileged` | config apply, genome merge | signature or human approval |
| `derived` | summary, score, route | parent message, provenance chain |

### 3.2 Canonicalization

Consumers processing file-drop messages MUST run:

```text
read frontmatter
if envelope_version missing:
  canonicalize as RFC 0012 v0
validate canonical envelope
check replay/idempotency
call policy
process body
emit event
```

Canonicalization MUST NOT silently upgrade trust. A v0 message with missing
provenance remains `unknown`.

### 3.3 Signing and tamper evidence

Sensitive transactions include:

- `control.config.apply`
- `control.rollback`
- `genome.write`
- `genome.merge`
- `policy.write`
- `secret.rotate`
- `tool.register`
- `memory.delete` or `memory.archive`

Sensitive transaction envelopes SHOULD include:

```yaml
signature:
  alg: hmac-sha256
  key_id: local-agent-os-2026-04
  created: 2026-04-25T00:00:00Z
  value: base64url(...)
```

The signature covers canonical envelope fields plus a body digest:

```yaml
body_digest:
  alg: sha256
  value: base64url(...)
```

Unsigned sensitive transactions MUST be denied unless policy permits a
human-approved exception.

### 3.4 Replay protection and idempotency

Consumers MUST maintain a replay cache for state-changing transactions. For
file-based systems, the cache MAY be a SQLite table, append-only JSONL file,
or durable directory of processed IDs.

Replay keys:

- Primary: `msg_id`
- Secondary: `idempotency_key` when present
- Fallback for v0: synthesized `msg_id` from RFC 0012 canonicalization

Replays of idempotent transactions MUST return the prior result or skip
without side effects. Replays of non-idempotent transactions MUST deny.

### 3.5 Provenance chain

Allowed provenance values are inherited from RFC 0012. When a transaction
combines inputs, the resulting envelope MUST preserve upstream message IDs in
`refs.derived_from` or `correlates_with`.

Trust order for mixed provenance is:

```text
human > system > tool > webhook > llm > unknown
```

Policy decisions MUST use the least-trusted provenance present in the chain
unless a specific rule says otherwise.

### 3.6 Tool invocation security

Tool invocations MUST:

1. Resolve the tool descriptor.
2. Validate args against the descriptor schema.
3. Check the caller's descriptor allowlist.
4. Call the RFC 0013 PEP.
5. Run inside the declared sandbox profile.
6. Enforce timeout and output size.
7. Validate structured output when declared.
8. Emit an event with outcome and refs.

Tools MUST NOT read secrets from args. Tools needing secrets receive them
through the secret provider or environment scoped by policy.

Risk categories drive minimum sandbox requirements:

| Category | Examples | Minimum sandbox |
|----------|----------|-----------------|
| `retrieval` | web search, URL fetch | network allowlist, output limit |
| `memory` | KB read/write | memory scope check |
| `io` | file transforms | declared filesystem roots |
| `communication` | Discord post, email | endpoint allowlist, rate limit |
| `code` | shell, test runner, patcher | out-of-process, workspace confinement |

Tools in `code`, `io`, or `communication` categories MUST NOT run
`in_process: true` unless a human-reviewed policy exception exists.

### 3.7 Memory transaction security

Memory operations use scope paths:

```text
agent/researcher/warm/*
global/kb/*
system/scores
campaign/daily-briefing/*
```

Each scope declares:

- allowed actors
- allowed operations: read, write, search, archive
- allowed provenance
- retention
- whether delete is allowed

Deletes SHOULD be tombstones or archives. Direct deletion MUST require
privileged policy.

### 3.8 Genome transaction security

Genome operations MUST satisfy:

- Constitution hash verified before start.
- Target path allowed by policy.
- Change happens on a branch, not directly on main.
- Verification command result recorded.
- Proposal and outcome linked by `trace_id`.
- Merge or revert emits an event.
- Human veto path remains available when configured.

LLM-provenance genome transactions are proposals until verified and approved
by policy.

## 4. Observability

Required event ops:

| op | When |
|----|------|
| `transaction_accept` | canonicalized and accepted |
| `transaction_replay` | replay detected |
| `transaction_signature_fail` | signature invalid |
| `transaction_policy_deny` | policy denied |
| `tool_invoke_start` | tool begins |
| `tool_invoke_end` | tool ends |
| `memory_write` | memory changed |
| `genome_proposal` | L5 proposes change |
| `genome_commit` | L5 commits change |
| `sandbox_violation` | sandbox blocks operation |

Events MUST include `trace_id`, `msg_id`, actor, action, resource, and
outcome. Events MUST NOT include secrets, raw prompts, or full tool outputs.

## 5. Compatibility

Existing v0 messages remain valid inputs. The compatibility requirement is on
readers: they canonicalize before enforcement. New producers SHOULD emit v1.
This lets current file-drop systems migrate without a flag day.

## 6. References

- [RFC 9421, HTTP Message Signatures](https://www.ietf.org/rfc/rfc9421)
- [RFC 8725, JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [NIST SP 800-218, Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final)
- [SLSA specification](https://slsa.dev/spec/)
- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [OWASP Prompt Injection](https://owasp.org/www-community/attacks/PromptInjection)
