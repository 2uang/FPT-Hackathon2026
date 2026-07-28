<!--
Sync Impact Report:
- Version change: 0.1.0-draft -> 1.0.0
- Principles defined:
  - I. Contract-First (Freeze R1-R6 contracts before dependent work)
  - II. Mock-Then-Real Behind Seams (Decouple components behind abstraction seams)
  - III. Scope Discipline (Strict adherence to R1-R19 report specifications)
  - IV. Atomic, Traceable Work (Task ID X.Y.Z.W, single objective, one atomic commit)
  - V. No Hardcoded Tunables (Externalize all gate constants, thresholds, cadences)
- Added sections: Document Authority & Governance, Development Roles & Workflow
- Templates requiring updates:
  - .specify/templates/plan-template.md (✅ aligned)
  - .specify/templates/spec-template.md (✅ aligned)
  - .specify/templates/tasks-template.md (✅ aligned)
- Deferred items: None
-->

# Cooperative Vehicle Awareness (V2X) Constitution

## Core Principles

### I. Contract-First

Every inter-component interface and message contract MUST be defined, versioned, and frozen before dependent implementation begins. The authoritative contracts for Milestone 1 are R1 (CPM profile), R2 (V2X→ADA object message), R3 (TrackedObject schema), R4 (ADA→IVI warning message), R5 (CarSky node deployment), and R6 (Ethernet-bridge network). Never alter a frozen contract without explicit re-freezing across all consuming nodes.

### II. Mock-Then-Real Behind Seams

Tracks MUST couple strictly to frozen contracts and standardized interface seams (R7 adapter, R14 risk abstraction, R17 view interface), never to another track's internal implementation. The bench Scenario Player is sanctioned test equipment that provides mock perception until real components are integrated.

### III. Scope Discipline

The authoritative scope boundary is defined strictly by §1 of `requirements/m1-cooperative-awareness.md` and its §4 decision record. The primary objective is delivering Milestone 1 (R19 non-line-of-sight hazard relay demo). Additive feature requests or deferred backlog items MUST NOT gate or block core Milestone 1 delivery.

### IV. Atomic, Traceable Work

Every task and subtask MUST map to an explicit requirement ID (`X.Y.Z.W`), serve a single objective, and produce exactly one atomic commit. Code modifications MUST pass all build and unit tests prior to being marked as complete.

### V. No Hardcoded Tunables

Gate constants, proximity thresholds, update cadences, and scenario parameters MUST be externalized in configuration files and MUST NOT exist as hardcoded literals in source code. Continuous integration quality gates MUST enforce linting for hardcoded magic numbers.

## Document Authority & Governance

Document precedence MUST be strictly maintained in the following order:

1. `requirements/m1-cooperative-awareness.md` — Authoritative baseline for requirements R1–R19.
2. `presentation/m1-proposal-deck.md` — Secondary authority for phase timelines.
3. `requirements/development-platform-doc/` — Reference technical platform documentation.

On any conflict between documentation sources, the higher authority document wins.

## Development Roles & Workflow

Project execution MUST follow non-overlapping agent roles:

1. **project-researcher**: Owns requirements research, feasibility analysis, and technology stack selection.
2. **project-architecture**: Owns high-level design (HLD), project directory layout, dependency management, and toolchain configurations.
3. **project-planner**: Owns task decomposition (`X.Y.Z.W` task IDs), subagent coordination, and phase execution tracking.

## Governance Rules

This constitution supersedes all informal team practices. Amendments require:

1. Formal proposal documenting rationale and impacted requirements.
2. Verification that existing specs and templates remain aligned.
3. Semantic versioning of this constitution document:
   - **MAJOR**: Removal or redefinition of core governing principles.
   - **MINOR**: Addition of new principles or material workflow sections.
   - **PATCH**: Clarifications, formatting fixes, or non-semantic updates.

**Version**: 1.0.0 | **Ratified**: 2026-07-09 | **Last Amended**: 2026-07-28
