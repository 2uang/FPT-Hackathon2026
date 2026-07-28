# Implementation Plan: Phase 1 V2X CPM Communication

**Branch**: `001-v2x-cpm-communication` | **Date**: 2026-07-28 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-v2x-cpm-communication/spec.md`

## Summary

Implement Phase 1 V2X ECU node communication with the bench Scenario Player. V2X ECU ingests standard ASN.1 UPER encoded Collective Perception Messages (CPMs) sent by the bench Scenario Player (representing Vehicle B relaying perception of Vehicle C), decodes the messages using standard ASN.1 UPER codecs, converts perceived objects into internal R2 JSON object schema format, and forwards them to the ADA ECU over local IPC.

## Technical Context

**Language/Version**: C++20 / Rust 1.75+ / Python 3.11+

**Primary Dependencies**: Vanetza ITS2 stack / `asn1c` (ASN.1 UPER codec), `serde`/`tokio` (Rust), nlohmann-json (C++) / `json` (Python)

**Storage**: In-memory message ring buffer & track cache

**Testing**: Pytest / `cargo test` / GoogleTest for unit and contract verification; golden-vector binary CPM frame suite

**Target Platform**: Linux container on CarSky cloud development platform

**Project Type**: Autonomous vehicle V2X ECU service / CLI daemon

**Performance Goals**: End-to-end V2X ECU message ingestion and R2 dispatch latency < 15 ms; 10 Hz continuous message handling

**Constraints**: Memory footprint < 50MB; zero packet drop under normal socket conditions; 100% R2 JSON schema validity

**Scale/Scope**: Single ego vehicle blueprint; 3 convoy vehicles (A, B, C) simulated

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- **Contract-first**: PASSED. R1 (CPM profile), R2 (V2X->ADA JSON object message), and R7 (network seam) contracts strictly defined and frozen in `contracts/` and `data-model.md`.
- **Mock-then-real behind seams**: PASSED. V2X ECU connects to bench Scenario Player over R7 network seam; ADA ECU receives R2 interface notifications.
- **Scope discipline**: PASSED. Limited strictly to Phase 1 V2X ECU CPM ingestion and R2 dispatch.
- **Atomic, traceable work**: PASSED. Tasks defined with discrete single-objective subtasks.
- **No hardcoded tunables**: PASSED. Network ports, IP endpoints, socket paths, and timers externalized into runtime config.

## Project Structure

### Documentation (this feature)

```text
specs/001-v2x-cpm-communication/
├── spec.md              # Feature specification
├── plan.md              # Implementation plan
├── research.md          # Technical research & decisions
├── data-model.md        # Entities & schema definitions
├── quickstart.md        # Quickstart & integration test guide
├── contracts/           # API and payload contracts
│   └── r2-object-schema.json
└── checklists/
    └── requirements.md  # Requirements quality checklist
```

### Source Code (repository root)

```text
src/v2x_ecu/
├── codec/
│   ├── asn1_cpm_decoder.hpp / .py
│   └── asn1_cpm_encoder.hpp / .py
├── handlers/
│   ├── cpm_handler.hpp / .py
│   └── r2_dispatcher.hpp / .py
├── bench/
│   └── scenario_player.py
└── main.cpp / main.py

tests/
├── unit/
│   └── test_cpm_decoder.py
└── contract/
    ├── test_r1_cpm_golden_vector.py
    └── test_r2_schema_validation.py
```

**Structure Decision**: Single modular project layout (`src/v2x_ecu/` and `tests/`) preserving clean process boundary for V2X ECU and Bench Scenario Player.

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| None | N/A | Fully compliant with project constitution |
