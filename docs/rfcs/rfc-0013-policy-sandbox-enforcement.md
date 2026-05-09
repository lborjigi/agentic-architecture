# RFC 0013 - Policy and Sandbox Enforcement

| Field         | Value                                       |
|---------------|---------------------------------------------|
| Number        | 0013                                        |
| Title         | Policy and Sandbox Enforcement              |
| Status        | Draft                                       |
| Type          | Standards Track                             |
| Layer / Plane | Cross-cutting                               |
| Author        | Agent-OS maintainers                        |
| Created       | 2026-04-25                                  |
| Updated       | 2026-04-25                                  |
| Supersedes    | -                                           |
| Superseded-by | -                                           |
| Requires      | RFC 0003, RFC 0004, RFC 0009, RFC 0010, RFC 0011, RFC 0012 |
| Companion     | RFC 0016, RFC 0017                          |

## Abstract

This RFC defines the common policy decision and sandbox enforcement contract
for Agent-OS. It separates policy decisions from enforcement points, uses
default-deny authorization, defines sandbox profiles for agents and tools,
and standardizes audit events. It intentionally reuses deployed mechanisms:
policy-as-code, capability allowlists, workload identity, process/container
sandboxing, least privilege, and append-only audit.

## Status of this memo

Draft. This RFC is the foundation for the security supplements. It does not
replace per-interface security rules; it defines the shared enforcement
vocabulary they use.

## 1. Introduction

### 1.1 Motivation

Agent-OS has multiple execution surfaces: HTTP ingress, Discord and webhooks,
file-drop messages, tool invocations, memory reads and writes, self-modifying
genome operations, and control-plane changes. Without a shared policy contract,
each layer must invent its own checks. That creates gaps: an agent may be
blocked at the CLI but allowed through a file-drop, a tool may bypass memory
rules, or an LLM-generated action may run with the same authority as a human.

The security model must be simple enough for shell-based deployments and
strong enough for multi-tenant or internet-facing deployments.

### 1.2 Scope

In scope:

- Policy decision request and response shape
- Enforcement point obligations
- Sandbox profiles for tools, agents, and model adapters
- Capability allowlists and path confinement
- Human approval gates for high-risk operations
- Audit event requirements
- Compatibility levels for local-first deployments

### 1.3 Non-goals

Out of scope:

- Public ingress authentication details. See RFC 0016.
- Message signing and transaction integrity details. See RFC 0017.
- Model alignment, content moderation, or safety taxonomy.
- A mandate to use one policy engine implementation.

### 1.4 Terminology

**PEP** means Policy Enforcement Point: code that blocks or permits an action.
**PDP** means Policy Decision Point: code that evaluates policy and returns a
decision. **Capability** means a named operation an actor may invoke.
**Sandbox** means OS, container, VM, or process restrictions around execution.

## 2. Requirements

- **REQ-1 (MUST):** Every security-sensitive operation MUST pass through a
  PEP before execution.
- **REQ-2 (MUST):** PEPs MUST fail closed when the PDP is unavailable unless
  the operation is explicitly marked `break_glass: true` by a human operator.
- **REQ-3 (MUST):** Decisions MUST be default-deny. Missing policy, missing
  actor identity, missing resource identity, or missing provenance MUST deny.
- **REQ-4 (MUST):** Policy decisions MUST include `allow`, `reason`,
  `policy_id`, `policy_version`, and `decision_id`.
- **REQ-5 (MUST):** Every denied operation and every high-risk allowed
  operation MUST emit an RFC 0010 event.
- **REQ-6 (MUST):** Tool and agent descriptors MUST declare required
  capabilities, filesystem roots, network egress, secret scopes, and sandbox
  profile.
- **REQ-7 (MUST):** A tool or agent MUST NOT use a capability absent from its
  descriptor, even if the underlying OS would permit it.
- **REQ-8 (MUST):** Filesystem access MUST be path-confined to declared roots
  after symlink resolution and normalization.
- **REQ-9 (MUST):** Secrets MUST NOT be passed through prompts, tool args,
  message bodies, events, or logs. PEPs MUST redact detected secret-shaped
  values before audit emission.
- **REQ-10 (MUST):** Write access to policy files, schemas, the Constitution,
  identity files, and security RFCs MUST require human provenance or an
  explicit approved change envelope.
- **REQ-11 (MUST):** LLM-provenance operations MUST be treated as untrusted
  input to the PEP. The LLM may propose; the PEP decides.
- **REQ-12 (SHOULD):** Conforming implementations SHOULD use a policy-as-code
  engine such as Open Policy Agent or an equivalent local evaluator.
- **REQ-13 (SHOULD):** Containerized deployments SHOULD map sandbox profiles
  to Kubernetes Pod Security `baseline` or `restricted` style controls.
- **REQ-14 (SHOULD):** Multi-host deployments SHOULD use workload identity
  such as SPIFFE/SPIRE or mutual TLS instead of shared static tokens between
  services.
- **REQ-15 (MAY):** Single-user local deployments MAY implement the PDP as a
  shell script, provided it preserves the request/response shape and default
  deny semantics.

## 3. Design

### 3.1 Policy decision API

The PDP accepts one JSON object:

```json
{
  "actor": {
    "kind": "agent",
    "id": "researcher",
    "generation": 29
  },
  "provenance": "llm",
  "action": "tool.invoke",
  "resource": {
    "kind": "tool",
    "id": "search",
    "path": "agents/researcher/tools/search.sh"
  },
  "capabilities": ["network.egress.web", "fs.read.campaign"],
  "context": {
    "trace_id": "01J...",
    "msg_id": "01J...",
    "campaign": "daily-briefing"
  }
}
```

The PDP returns:

```json
{
  "allow": false,
  "decision_id": "01J...",
  "policy_id": "agent-os/default-deny",
  "policy_version": "1.0.0",
  "reason": "capability network.egress.web is not declared",
  "obligations": [
    {"type": "emit_event", "severity": "warn"},
    {"type": "redact", "fields": ["context.prompt"]}
  ]
}
```

### 3.2 Enforcement points

At minimum, PEPs exist at:

- L1 inference adapter before model calls with external providers.
- L2 tool registry before handler spawn.
- L3 agent runtime before processing an inbound envelope.
- L4 conductor before dispatch, fan-out, lock breaking, and dead-letter moves.
- L5 genome before file writes, branch operations, merges, and reverts.
- L6 mission dispatcher before reading mission paths.
- L7 ingress before commands enter the coordination bus.
- RFC 0011 memory service before read, write, search, and delete/archive.
- RFC 0009 control plane before config set, apply, rollback, pause, resume.

### 3.3 Sandbox profiles

Profiles are cumulative.

| Profile      | Intended use              | Required restrictions |
|--------------|---------------------------|-----------------------|
| `none`       | Human local debugging     | MUST require human provenance and audit |
| `read_only`  | Critics, summarizers      | No writes except temp and events |
| `workspace`  | Researchers, builders     | Writes only to declared workspace roots |
| `networked`  | Search and webhook tools  | Egress only to declared hosts/classes |
| `privileged` | Control plane, genome     | Human approval or signed policy envelope |

Implementations MAY use OS users, `chroot`, `bubblewrap`, containers,
seccomp, AppArmor, SELinux, systemd sandboxing, or Kubernetes admission.
The interface contract is the profile and enforcement behavior, not the
specific mechanism.

### 3.4 Capability names

Capability names use dotted strings:

```text
fs.read.campaign
fs.write.workspace
fs.write.genome
network.egress.web
network.egress.discord
tool.invoke.search
memory.read.agent.warm
memory.write.global.kb
git.branch
git.merge
control.config.apply
```

Unknown capabilities MUST deny.

### 3.5 Configuration

Policy lives under:

```text
config/policy/
  policy.yaml
  capabilities.yaml
  sandbox-profiles.yaml
  exceptions.yaml
```

All files MUST be schema-validated by RFC 0009 before use.

### 3.6 Errors

PEPs return typed errors:

| Type | Meaning |
|------|---------|
| `policy_denied` | PDP denied the request |
| `policy_unavailable` | PDP unavailable and no break-glass exception |
| `sandbox_violation` | Runtime attempted an undeclared operation |
| `capability_missing` | Descriptor lacks requested capability |
| `path_escape` | Resolved path escapes declared root |
| `secret_exposure_blocked` | Secret detected in an unsafe channel |

### 3.7 Observability

Every decision event MUST include:

- `decision_id`
- `policy_id`
- `policy_version`
- actor
- action
- resource
- outcome: `allow`, `deny`, or `break_glass`
- refs to `trace_id` and `msg_id` when present

Events MUST NOT include raw prompts, secrets, credentials, or full file
contents.

## 4. Compatibility levels

| Level | Name | Requirement |
|-------|------|-------------|
| 0 | Advisory | Log policy decisions but do not block |
| 1 | Local enforce | Default-deny for tools, memory, and genome writes |
| 2 | Ingress enforce | Level 1 plus RFC 0016 ingress controls |
| 3 | Transaction enforce | Level 2 plus RFC 0017 signatures/replay controls |

New applications SHOULD target Level 1 immediately. Internet-facing systems
MUST target Level 2 before exposure.

## 5. Security considerations

Policy engines are part of the trusted computing base. Policy files MUST be
protected from LLM-provenance writes. Policy evaluation MUST be deterministic
for the same input and policy version. Policy bypasses are security incidents
and MUST emit high-severity events.

## 6. References

- [NIST SP 800-207, Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [Open Policy Agent documentation](https://www.openpolicyagent.org/docs/latest)
- [CNCF Open Policy Agent project](https://www.cncf.io/projects/open-policy-agent-opa/)
- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [SPIFFE project](https://www.cncf.io/projects/spiffe/)
- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
