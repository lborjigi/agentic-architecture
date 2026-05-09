# Agent-OS RFCs

> Standardized interface specifications for the Agent-OS layered architecture
> defined in [`../ARCHITECTURE-LAYERS.md`](../ARCHITECTURE-LAYERS.md).
>
> Style: IETF-inspired markdown. RFC 2119 keywords (MUST/SHOULD/MAY) are used
> throughout. See [`rfc-0000-process.md`](rfc-0000-process.md) for the template
> and contribution rules.

## Why RFCs?

The architecture document defines **what** the layers are. The RFCs define
**how layers talk to each other** - the precise wire formats, invocation
models, error semantics, and versioning rules that make the layering
mechanical rather than aspirational.

Each RFC answers one interface question in one document, so an implementer
can open exactly one file and build a conforming component.

## Status lifecycle

```
Draft --> Proposed --> Accepted --> Implemented -+-> Superseded-by-N
                                                 +-> Deprecated
            |
            +-----> Rejected  (dead-ends are preserved, not deleted)
```

Transitions are recorded in the RFC header and in this index.

## Index

### Meta

| #    | Title                                | Status | Defines |
|------|--------------------------------------|--------|---------|
| 0000 | RFC Process and Template             | Draft  | How RFCs are written, numbered, reviewed, and superseded |
| 0001 | Interface Design Principles          | Draft  | Decision framework: transport x encoding x RPC shape; default choices per interface |

### Operational plane (horizontal layers)

| #    | Title                                                                | Layer | Status |
|------|----------------------------------------------------------------------|-------|--------|
| 0002 | [Substrate Inference API](rfc-0002-substrate-inference-api.md)       | L1    | Draft  |
| 0003 | [Capability (Tool) Registry and Invocation](rfc-0003-capability-tool-registry.md) | L2    | Draft  |
| 0004 | [Agent Runtime Contract](rfc-0004-agent-runtime-contract.md)         | L3    | Draft  |
| 0005 | [Conductor Orchestration Primitives](rfc-0005-conductor-orchestration.md) | L4    | Draft  |
| 0006 | [Genome Self-Evolution Protocol](rfc-0006-genome-self-evolution.md)  | L5    | Draft  |
| 0007 | [Mission Manifest Schema](rfc-0007-mission-manifest.md)              | L6    | Draft  |
| 0008 | [Human Interface Surfaces](rfc-0008-human-interface-surfaces.md)     | L7    | Draft  |

### Cross-cutting planes

| #    | Title                                                                | Plane | Status |
|------|----------------------------------------------------------------------|-------|--------|
| 0009 | [Control Plane & `agentctl`](rfc-0009-control-plane.md)              | Control | Draft |
| 0010 | [Observability Event Envelope](rfc-0010-observability-event-envelope.md) | Observability | Draft |
| 0011 | [Memory Service API](rfc-0011-memory-service.md)                     | Cross-cutting | Draft |
| 0012 | [Message Envelope & Provenance](rfc-0012-message-envelope.md)        | Cross-cutting | Draft |
| 0013 | [Policy and Sandbox Enforcement](rfc-0013-policy-sandbox-enforcement.md) | Cross-cutting | Draft |

### Security supplements

| #    | Title                                                                | Scope | Status |
|------|----------------------------------------------------------------------|-------|--------|
| 0016 | [External Access Security](rfc-0016-external-access-security.md)     | External ingress | Draft |
| 0017 | [Internal Transaction Security](rfc-0017-internal-transaction-security.md) | Internal transactions | Draft |

### Reserved / future

| #    | Title                                | Notes |
|------|--------------------------------------|-------|
| 0014 | Versioning & Deprecation Policy      | Reserved |
| 0015 | Conformance Test Suite               | Reserved |

## How to read these RFCs

- **Implementers** should read RFC 0001 first (the design framework),
  then the RFC for their layer. Everything else is context.
- **Reviewers** should start with RFC 0000 to understand expectations,
  then the RFC in question, with the architecture document open alongside.
- **New contributors** adding an RFC: copy the template in RFC 0000 §3,
  fill in every section (use "N/A" only with justification), submit.
- **Examples and placeholders** (paths, ports, fictitious names, secrets):
  follow RFC 0000 §1.5 so the corpus stays vendor-neutral and safe to copy.

## How to add an RFC

1. Pick the lowest unused number (`printf '%04d\n' $N`).
2. Copy `rfc-0000-process.md` §3 template into
   `rfc-NNNN-short-slug.md`.
3. Fill the header; set status to `Draft`.
4. Write.
5. Update this README's index table with the new entry.
6. Open a change with commit message `docs(rfc): NNNN <title>`.

## Reference material

- [IETF RFC 2119 - Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119)
- [IETF RFC 8174 - Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174)
- Rust RFC template: <https://github.com/rust-lang/rfcs>
- Kubernetes Enhancement Proposals (KEPs): <https://github.com/kubernetes/enhancements>
- Python PEPs: <https://peps.python.org>

The Agent-OS RFC style is closest to KEPs: pragmatic, scoped per-feature,
owned by a single author, reviewed in-repo rather than through a formal
standards body.

---

*Companion: [`../ARCHITECTURE-LAYERS.md`](../ARCHITECTURE-LAYERS.md) - the
architectural model these RFCs specify interfaces for.*
