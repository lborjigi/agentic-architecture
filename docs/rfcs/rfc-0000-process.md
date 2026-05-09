# RFC 0000 - RFC Process and Template

| Field       | Value                                    |
|-------------|------------------------------------------|
| Number      | 0000                                     |
| Title       | RFC Process and Template                 |
| Status      | Draft                                    |
| Type        | Process                                  |
| Author      | Agent-OS maintainers                     |
| Created     | 2026-04-24                               |
| Updated     | 2026-05-09                               |
| Supersedes  | -                                        |
| Superseded-by | -                                      |
| Requires    | -                                        |
| Companion   | `../ARCHITECTURE-LAYERS.md`              |

## Abstract

This RFC defines how interface specifications are authored, reviewed, and
retired in the Agent-OS project. It establishes the numbering scheme, the
required template, the status lifecycle, the use of RFC 2119 requirement
keywords, and documentation conventions for examples and placeholders
(?1.5). All subsequent RFCs MUST follow the template and conventions
defined here.

## Status of this memo

This is a **Process** RFC. Process RFCs do not specify interfaces - they
specify how interfaces are specified. They are rarely amended once accepted.

## 1. Introduction

### 1.1 Motivation

The architecture document (`docs/ARCHITECTURE-LAYERS.md`) defines what the
layers are. Without matching interface specifications, two developers
implementing "the same layer" will produce incompatible components. The goal
of the RFC corpus is to make the layering **mechanical rather than
aspirational** - any conforming implementation of L3 can plug into any
conforming L4, because both ends follow the same RFC.

### 1.2 Scope

This RFC governs:

- How RFC documents are structured
- How they are numbered
- How their lifecycle state is tracked
- How requirement language is expressed
- How deprecation and supersession work
- Documentation conventions for examples and placeholders (?1.5)

This RFC does NOT govern:

- The content of interface RFCs (that is RFC 0001's job)
- Implementation choices (deliberately out of scope for any RFC)
- Code style in reference implementations

### 1.3 Terminology

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**,
**SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in
this and every subsequent RFC are to be interpreted as described in
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174), and appear in **bold**
uppercase when - and only when - they carry that normative meaning. Lower-
case instances of these words have their ordinary English meaning.

### 1.4 Document conventions

- **File format:** GitHub Flavored Markdown (GFM). No HTML, no custom JS.
- **Line length:** 80 characters SHOULD be respected for prose; code blocks
  MAY exceed.
- **Diagrams:** ASCII art (preferred) or Mermaid (acceptable). No binary
  image formats.
- **Code examples:** Fenced with the language hint. Pseudocode labelled as
  such.
- **Tables:** GFM pipe tables.
- **References:** Inline markdown links or a closing **References** section
  (Section 10 in the template below).

### 1.5 Documentation conventions

Examples in this corpus are **illustrative**, not prescriptions for one
vendor, machine, or repository layout.

- **Paths and ports.** Prefer angle-bracket placeholders (`<ide-config>/?`,
  `<dashboard-port>`) or environment-backed paths (`${AGENT_OS_STATE_DIR}/?`)
  over hard-coded home directories, product-specific config trees, or
  memorable high ports. Loopback and a non-privileged port (for example
  `127.0.0.1:8080`) are acceptable stand-ins when a numeric example helps.
- **Identities and slugs.** Use clearly fictitious operator and mission names
  (for example `operator-alice`, `daily-briefing`) rather than real handles
  or production campaign identifiers.
- **Third-party tools.** When an interface is tied to an external product
  (chat provider, IDE, inference daemon), name the **class** of integration
  in normative text and keep vendor-specific paths or filenames in
  non-normative "mapping" sections unless the RFC defines a required
  wire shape.
- **Secrets.** Never embed live tokens, keys, or private hostnames in
  examples; use obvious placeholders (`<caller-token>`, `api.example.com`)
  and cite RFC 0016 / RFC 0017 for security boundaries where relevant.

## 2. RFC lifecycle

### 2.1 States

```
           +-------------+
  write -->|    Draft    |-- abandon --> (deleted)
           +------+------+
                  | author invites review
                  v
           +-------------+
           |  Proposed   |-- rejected --> Rejected (preserved)
           +------+------+
                  | consensus + last-call
                  v
           +-------------+
           |  Accepted   |-- never implemented -+
           +------+------+                      |
                  | reference impl lands        |
                  v                             v
           +-------------+               +---------------+
           | Implemented |               |   Abandoned   |
           +------+------+               +---------------+
                  | replaced by a newer RFC
                  v
           +-------------+
           | Superseded  |
           +-------------+
```

### 2.2 Transitions

| From -> To               | Who decides        | What MUST happen                                            |
|-------------------------|--------------------|-------------------------------------------------------------|
| *none* -> Draft          | Author             | New file committed                                          |
| Draft -> Proposed        | Author             | Open a review; announce on the project proposals channel    |
| Proposed -> Accepted     | Maintainer + lazy consensus over 7 days | Header updated; README index updated      |
| Proposed -> Rejected     | Maintainer         | Rationale recorded in header; RFC kept in repo              |
| Accepted -> Implemented  | Author             | Reference implementation merged; status updated             |
| Implemented -> Superseded| New RFC author     | New RFC references old; old RFC's `Superseded-by` set       |
| Any -> Abandoned         | Author or Maintainer | `Abandoned-at` date recorded; README index updated        |

### 2.3 Abandonment

Rejected and abandoned RFCs **MUST NOT** be deleted. Dead ends carry
information: the same idea will occur to a future contributor, and the
record of *why* it was rejected is more valuable than reconstructing the
argument from scratch.

## 3. RFC template

Every interface RFC **MUST** use the following template. Sections marked
with an asterisk (`*`) are REQUIRED; others are RECOMMENDED but **MAY** be
omitted with a one-line justification (e.g. `*N/A - no state is exchanged.*`).

````markdown
# RFC NNNN - <Short Title>

| Field         | Value                                       |
|---------------|---------------------------------------------|
| Number        | NNNN                                        |
| Title         | <Short Title>                               |
| Status        | Draft | Proposed | Accepted | Implemented | Superseded | Rejected | Abandoned |
| Type          | Standards Track | Process | Informational |
| Layer / Plane | L0-L7 | Control | Observability | Cross-cutting |
| Author        | <name or handle>                            |
| Created       | YYYY-MM-DD                                  |
| Updated       | YYYY-MM-DD                                  |
| Supersedes    | <RFC # or ->                                |
| Superseded-by | <RFC # or ->                                |
| Requires      | <comma-separated RFC numbers or ->          |
| Companion     | <related docs>                              |

## Abstract *

One paragraph, <=150 words. What this RFC specifies and why it matters.

## Status of this memo *

One paragraph. Draft? Proposed? What review has happened?

## 1. Introduction *

### 1.1 Motivation *
Why this interface needs to exist. What breaks today without it.

### 1.2 Scope *
What is in scope.

### 1.3 Non-goals *
What is deliberately out of scope.

### 1.4 Terminology
Terms specific to this RFC. Link to RFC 0000 §1.3 for RFC 2119 keywords.

## 2. Requirements *

Numbered MUST / SHOULD / MAY requirements. Example:

- **REQ-1 (MUST):** Conforming servers MUST accept requests encoded as
  `application/json`.
- **REQ-2 (SHOULD):** Conforming servers SHOULD return `application/json`
  unless the client explicitly requests a different content-type.
- **REQ-3 (MAY):** Servers MAY support additional content-types.

## 3. Design *

### 3.1 Transport *
STDIO, HTTP, file-based, etc. Cite RFC 0001 §5 if using a standard choice.

### 3.2 Encoding *
JSON, YAML, NDJSON, Protobuf, Markdown, etc.

### 3.3 RPC shape / interaction model *
REST? JSON-RPC? Pub/sub? File-drop? Cite RFC 0001 §6 if standard.

### 3.4 Operations *
Enumerate every operation with: name, inputs, outputs, errors, semantics.

### 3.5 Data model *
Schemas (JSON Schema, YAML, or typed pseudocode).

### 3.6 Error model *
How errors are represented and categorized.

### 3.7 Versioning *
How this interface will evolve without breaking existing callers.

### 3.8 Concurrency & ordering
If relevant: ordering guarantees, idempotency, retry semantics.

### 3.9 Authentication & authorization
If relevant. Cite RFC 0012 (message envelope) if using standard provenance.

## 4. Operational considerations

### 4.1 Observability
What events this interface emits. Cite RFC 0010 for envelope.

### 4.2 Configuration
What config knobs exist. Cite RFC 0009 for control-plane schema.

### 4.3 Failure modes
What happens when: peer down, encoding error, timeout, resource exhaustion.

## 5. Security considerations *

At minimum address: input validation, resource limits, trust boundaries,
provenance tagging.

## 6. Alternatives considered *

For each major design choice, list alternatives and why they were rejected.
This section prevents the same debate recurring in 6 months.

## 7. Mapping to existing implementations

How current or reference code maps to this RFC. What needs to change. What
is already compliant.

## 8. Reference implementation
Pointer(s) into the repo. "None yet" is an acceptable answer.

## 9. Open questions

Numbered. These MUST be resolved before the RFC can leave `Proposed`.

## 10. References

- External specs (IETF RFCs, W3C, POSIX).
- Prior art in the field.
- Related Agent-OS RFCs.

## Appendix A - Worked example
Full concrete example exercising every operation in §3.4.

## Appendix B - Glossary
Term definitions (if §1.4 is not sufficient).

## Appendix C - Changelog
| Date       | Change                                     |
|------------|--------------------------------------------|
| YYYY-MM-DD | Initial draft                              |
````

## 4. Numbering

- RFCs are numbered with four digits: `0000`-`9999`.
- Numbers MUST be assigned monotonically. No gaps reserved for "future use"
  beyond what is listed under "Reserved / future" in `README.md`.
- A number, once assigned, **MUST NOT** be reused, even if the RFC is
  abandoned.
- A filename MUST match the pattern `rfc-NNNN-short-slug.md` where
  `short-slug` is kebab-case ASCII, <= 40 characters, and summarizes the
  title.

## 5. Review and consensus

- A Draft becomes Proposed when the author announces it (for example via
  the repository's proposals coordination channel or pull request).
- A Proposed RFC enters **last-call** for 7 days.
- A Proposed RFC with **no sustained objections** during last-call is
  **Accepted** by lazy consensus.
- A maintainer MAY shorten last-call for trivial RFCs (< 100 lines) to 3 days.
- A maintainer MAY extend last-call for RFCs touching the evolution loop
  (L5 Genome) or the Constitution to 14 days.

## 6. Requirements on the content of interface RFCs

Every Standards Track RFC MUST answer, somewhere in the document:

1. **What is the transport?** (RFC 0001 §5)
2. **What is the encoding?** (RFC 0001 §6)
3. **What is the RPC shape?** (RFC 0001 §7)
4. **What are the exact operations?** (name, input, output, errors)
5. **What is the schema?** (JSON Schema, Protobuf, or typed pseudocode)
6. **How does it version?** (strict schema? semantic versioning? capability
   negotiation?)
7. **What does a failed call look like?** (error envelope, retry rules)
8. **What events does it emit?** (RFC 0010)
9. **How is it observed as healthy?** (health probe, `health()` return shape)

If any of these cannot be answered, the RFC is not ready to leave `Draft`.

## 7. Security considerations

Process RFCs have no direct attack surface, but a lax process can
accumulate contradictory requirements across RFCs. The review workflow in §5
exists to prevent that. The Appendix C changelog on every RFC exists to
make drift detectable after the fact.

## 8. Alternatives considered

### 8.1 Freeform design docs

Rejected. Without a template, every document reinvents its own structure,
making the corpus hostile to newcomers.

### 8.2 A full IETF-style process with editors and working groups

Rejected as overkill for a single-repo project. This RFC borrows the
template and the RFC 2119 discipline, but not the procedural overhead.

### 8.3 Protobuf `.proto` files as the canonical interface definition

Rejected as **premature specialization**. Most Agent-OS interfaces today
are file-based or STDIO - Protobuf would be the wrong abstraction. When an
individual RFC decides gRPC is the right transport, it can embed `.proto`
in Appendix A.

### 8.4 OpenAPI specs instead of RFCs

Rejected as insufficient. OpenAPI describes HTTP/REST surfaces but says
nothing about file-based or STDIO interfaces, which are the majority here.
Individual HTTP-based RFCs (e.g., RFC 0009 Control Plane) MAY embed an
OpenAPI fragment in Appendix A.

## 9. References

- [RFC 2119 - Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119)
- [RFC 8174 - Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174)
- [IETF RFC 7322 - RFC Style Guide](https://www.rfc-editor.org/rfc/rfc7322) (for tone and structure)
- [Rust RFCs repo](https://github.com/rust-lang/rfcs)
- [Kubernetes Enhancement Proposals](https://github.com/kubernetes/enhancements)

## Appendix A - Filled-out template stub

See the template in §3. Real examples: RFC 0001 (a Process-adjacent RFC
that uses the template) and any Standards Track RFC >= 0002.

## Appendix B - Glossary

- **Interface** - a contract between two components. What goes in, what
  comes out, what guarantees hold.
- **Layer** - one of L0-L7 in the operational plane.
- **Plane** - the Control Plane or the Observability Plane.
- **Cross-cutting service** - a capability (memory, identity) that is
  referenced from multiple layers without being a layer itself.
- **Normative** - prescriptive language; binding on conforming
  implementations.
- **Informative** - descriptive language; explanatory, not binding.

## Appendix C - Changelog

| Date       | Change                                     |
|------------|--------------------------------------------|
| 2026-04-24 | Initial draft                              |
| 2026-05-09 | Added Section 1.5 Documentation conventions |
