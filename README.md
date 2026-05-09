# Agentic Architecture

This repository is a draft reference model for layered agentic systems:
systems where model inference, tools, agents, orchestration, missions,
self-improvement, and human interfaces are separated by explicit contracts.

The central article is
[`docs/ARCHITECTURE-LAYERS.md`](docs/ARCHITECTURE-LAYERS.md). It defines an
L0-L7 stack:

| Layer | Name | Responsibility |
|-------|------|----------------|
| L0 | Compute | Physical resources: GPU, CPU, RAM, disk, network |
| L1 | Substrate | Model inference runtime and model routing |
| L2 | Capability | Tool registry and tool invocation |
| L3 | Agent | Cognitive units: role, prompt, tools, memory, state |
| L4 | Conductor | Scheduling, message flow, locks, gates, fan-out/fan-in |
| L5 | Genome | Self-evaluation, proposal, implementation, verification, rollback |
| L6 | Mission | Declarative applications and campaign manifests |
| L7 | Interface | Human, CLI, dashboard, webhook, and skills surfaces |

Cross-cutting services - control, observability, memory, policy,
concurrency, and identity - are specified as planes that touch every layer
rather than as separate layers in the stack.

## RFC Corpus

The RFCs in [`docs/rfcs/`](docs/rfcs/) turn the architecture into concrete
interfaces:

- RFC 0000-0001 define the RFC process and interface design principles.
- RFC 0002-0008 define the operational layers from substrate inference
  through human interface surfaces.
- RFC 0009-0013 define the control plane, observability, memory, message
  envelope, and policy/sandbox enforcement.
- RFC 0016-0017 cover external access security and internal transaction
  security.

Start with the architecture article, then read
[`docs/rfcs/README.md`](docs/rfcs/README.md) for the RFC index.

## Status

Draft v1. These documents are intended as design articles and interface
specifications for discussion, implementation, and iteration.
