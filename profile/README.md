# Adaptive Interfaces

Archived December 2026. No longer maintained.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Adaptive Interfaces is an open framework
for designing how intelligent systems
interact with complex environments.

This work focuses on the interface layer,
the boundary where knowledge, capability, and
intent are exchanged between:

- humans and AI systems
- AI systems and codebases
- AI systems and tools (APIs, CLIs, services)
- AI systems and other AI systems

The research question is:

><mark>If you give an agent the right onboarding artifacts,
>can it produce a complex codebase that a real team can read, extend, and maintain,
>rather than a 2000-line dump that only the agent understands?</mark>

## Manifest Schema

All Adaptive Interfaces repositories include a `MANIFEST.toml` describing the repo contents.

| Repository | Purpose |
| ---------- | ------- |
| [adaptive-manifest-schema](https://github.com/adaptive-interfaces/adaptive-manifest-schema) | Canonical `MANIFEST.toml` schema; no upstream dependencies, consumed by all repos |

## Start Here

**-> [adaptive-guide](https://github.com/adaptive-interfaces/adaptive-guide)**

When agent output is technically correct
but wrong for your team,
the guide explains why and what to do about it.

It is not a tutorial.
It is an engineering discipline guide:
how to write the necessary priors,
how to write the context agents need,
and how to evaluate whether it is working.

## Then Apply It

**-> [adaptive-playbook](https://github.com/adaptive-interfaces/adaptive-playbook)**

For example: [SCAFFOLD NEW REPO](https://github.com/adaptive-interfaces/adaptive-playbook/blob/main/patterns/scaffold-new-repo.md)

The playbook defines the **execution process**:

- how to set up priors
- how to load context layers (ACS, ATD, AO, domain)
- how to run tasks with agents
- how to evaluate and iterate

The guide defines the discipline;
the playbook defines how to apply it.

## Core Idea

Intelligent systems act within environments that have:

- existing structure
- implicit conventions
- explicit constraints
- domain-specific expectations

Correct behavior is a function of
alignment with the environment
through which capability is applied.

Adaptive Interfaces focuses on how systems:

- infer the structure of an environment
- adapt to its constraints and patterns
- act in ways consistent with local expectations

## Repositories

### Foundation

| Repository | Kind | Description |
| ---------- | ---- | ----------- |
| [adaptive-guide](https://github.com/adaptive-interfaces/adaptive-guide) | Guide | How to structure agent context for team-conforming output |
| [adaptive-playbook](https://github.com/adaptive-interfaces/adaptive-playbook) | Playbook | Execution protocol for configuring agents to produce team-conforming output |

### Skills

| Repository | Kind | Description |
| ---------- | ---- | ----------- |
| [adaptive-conformance-specification](https://github.com/adaptive-interfaces/adaptive-conformance-specification) | Foundational skill | Behavioral protocol for agents working in unfamiliar codebases or tool surfaces |
| [adaptive-tool-discovery](https://github.com/adaptive-interfaces/adaptive-tool-discovery) | Domain skill | Learn and map the capabilities of an external tool set |
| [adaptive-onboarding](https://github.com/adaptive-interfaces/adaptive-onboarding) | Domain skill | Build team-member-level context for a specific codebase or project |

### Domain Simulation

Repos scaffolded using
[PLAYBOOK/patterns/scaffold-new-repo.md](https://github.com/adaptive-interfaces/adaptive-playbook/blob/main/patterns/scaffold-new-repo.md).

| Repository | Kind | Description |
| ---------- | ---- | ----------- |
| [ptat-sim](https://github.com/adaptive-interfaces/ptat-sim) | Simulation | Deterministic PTAT sensor engine and stable typed interface for agent task assignment |
| [ptat-monitor](https://github.com/adaptive-interfaces/ptat-monitor) | Simulation | Configurable PTAT monitoring service and MCP interface; downstream consumer of ptat-sim and target system for agent test assignment |

### Examples and Labs

| Repository | Kind | Description |
| ---------- | ---- | ----------- |
| [adaptive-sensor-testing](https://github.com/adaptive-interfaces/adaptive-sensor-testing) | Worked example | Sensor data testing and monitoring using all three priors; downstream consumer of ptat-sim |
| [adaptive-skill-lab](https://github.com/adaptive-interfaces/adaptive-skill-lab) | Lab | Incubator for developing, testing, and refining skills |

## Reading Order

```text
adaptive-guide                      # discipline (what and why)
adaptive-playbook                   # execution (how)

adaptive-conformance-specification  # foundational behavior (ACS)
adaptive-tool-discovery             # map available tools (ATD)
adaptive-onboarding                 # capture team conventions (AO)

ptat-sim                            # domain simulation and interface contract
adaptive-sensor-testing             # worked example
adaptive-skill-lab                  # build and refine skills
```

## Scope

This project focuses on intelligent systems
interacting with existing systems.

Key areas include:

### Environment Inference

- Codebase capability inference
- Engineering pattern inference
- Interface surface modeling

### Behavior Specification

- Skills and task definitions
- Constraints and boundaries
- Decision discipline

### Adaptation

- Entering and aligning to new environments
- Pattern alignment and constraint adherence
- Handling ambiguity and conflicting signals

### Evaluation

- Measuring behavioral correctness
- Assessing alignment with local engineering practices
- Reproducibility and accountability

## The Key Distinction

A prompt template tells an agent what to say.
A skill specification tells an agent how to think
and what evidence to require before acting.

A guide explains the discipline.
A playbook defines execution.

Engineers who implement both
produce agents that are reliable across **novel situations**,
not just situations the template anticipated.

## Non-Goals

This project is:

- Not prompt engineering
- Not tied to a specific model or vendor
- Not a wrapper around existing APIs
- Not limited to any specific class of AI system

While current work focuses on modern AI systems
including LLM-based agents,
the framework is model-agnostic and durable.

## Direction

Adaptive Interfaces establishes:

- structured methods for environment-aware AI behavior
- reusable specifications for agent interaction
- evaluation frameworks for behavioral correctness
- a shared foundation for adaptive systems engineering

## Status

Early-stage, specification-first.
Skills are MIT licensed and designed to be forked and tuned
for specific needs.

Playbooks are expected to evolve with practice and usage.

Examples and all repos are still under active development.
