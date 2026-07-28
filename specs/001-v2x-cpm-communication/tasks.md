# Tasks: Phase 1 V2X CPM Communication

**Feature**: Phase 1 V2X ECU and Bench Scenario Player CPM Communication  
**Plan**: [plan.md](plan.md)  
**Spec**: [spec.md](spec.md)

## Implementation Strategy

We will follow an incremental, contract-first implementation strategy starting with foundational ASN.1 UPER codec & R2 schema definitions, followed by User Story 1 (P1 MVP: receiving & decoding CPM messages from the bench Scenario Player), User Story 2 (P2: forwarding decoded object tracks to ADA ECU via R2 JSON interface), and User Story 3 (P3: Ego CPM transmission).

---

## Phase 1: Setup

- [ ] T001 Initialize V2X ECU source directory structure in `src/v2x_ecu/`
- [ ] T002 Configure project build and dependency manifests for ASN.1 UPER and JSON schemas in `src/v2x_ecu/__init__.py`

---

## Phase 2: Foundational

- [ ] T003 [P] Implement ASN.1 UPER CPM decoder and data structures in `src/v2x_ecu/codec/asn1_cpm_decoder.py`
- [ ] T004 [P] Implement R2 JSON payload builder and JSON schema validator in `src/v2x_ecu/handlers/r2_dispatcher.py`

---

## Phase 3: User Story 1 - Benchmark CPM Message Ingestion & Decoding (Priority: P1)

**Story Goal**: V2X ECU listens on simulated network interface, receives binary ASN.1 UPER CPM messages from Bench Scenario Player (Vehicle B relaying Vehicle C), and decodes them cleanly.  
**Independent Test**: Run Scenario Player sending golden-vector CPM frames to V2X ECU network port; verify 100% successful parsing with zero crashes.

- [ ] T005 [P] [US1] Create Bench Scenario Player generator script producing golden-vector CPM frames in `src/v2x_ecu/bench/scenario_player.py`
- [ ] T006 [P] [US1] Implement UDP network socket listener in `src/v2x_ecu/handlers/cpm_handler.py`
- [ ] T007 [US1] Connect ASN.1 decoder to socket listener with malformed packet error handling in `src/v2x_ecu/handlers/cpm_handler.py`
- [ ] T008 [US1] Create contract test suite verifying golden-vector CPM decoding in `tests/contract/test_r1_cpm_golden_vector.py`

---

## Phase 4: User Story 2 - Intra-Ego Perception Dispatch to ADA ECU (R2 Interface) (Priority: P2)

**Story Goal**: V2X ECU transforms decoded CPM perceived objects into R2 JSON object schema format and forwards them over IPC socket to ADA ECU.  
**Independent Test**: Connect test client to ADA IPC socket; verify receipt of valid R2 JSON objects matching active CPM streams.

- [ ] T009 [P] [US2] Implement IPC domain socket dispatcher client in `src/v2x_ecu/handlers/r2_dispatcher.py`
- [ ] T010 [US2] Wire CPM handler object outputs into R2 dispatcher in `src/v2x_ecu/main.py`
- [ ] T011 [US2] Create contract test suite for R2 JSON schema compliance in `tests/contract/test_r2_schema_validation.py`

---

## Phase 5: User Story 3 - Ego Station CPM Transmission (Priority: P3)

**Story Goal**: V2X ECU periodically packages local Ego perception into standard ASN.1 UPER CPM frames and broadcasts onto network seam.  
**Independent Test**: Capture transmitted network frames from V2X ECU and pass through ASN.1 validator to confirm ETSI compliance.

- [ ] T012 [P] [US3] Implement ASN.1 UPER encoder for outgoing CPM messages in `src/v2x_ecu/codec/asn1_cpm_encoder.py`
- [ ] T013 [US3] Add configurable 10 Hz broadcast timer loop in `src/v2x_ecu/main.py`

---

## Phase 6: Polish & Cross-Cutting Concerns

- [ ] T014 [P] Add latency (<15ms) and memory leak test suite under continuous 10 Hz traffic in `tests/unit/test_performance.py`
- [ ] T015 Verify quickstart guide end-to-end flow with Bench Scenario Player and V2X ECU in `specs/001-v2x-cpm-communication/quickstart.md`

---

## Dependencies & Parallel Execution

```mermaid
graph TD
    T001 --> T003
    T001 --> T004
    T003 --> T005
    T003 --> T006
    T005 & T006 --> T007
    T007 --> T008
    T004 & T007 --> T009
    T009 --> T010
    T010 --> T011
    T003 --> T012
    T012 --> T013
    T011 & T013 --> T014
    T014 --> T015
```

### Parallel Opportunities

- **Foundational**: T003 (CPM decoder) and T004 (R2 dispatcher) can be developed in parallel.
- **User Story 1**: T005 (Scenario Player generator) and T006 (Network listener) can be developed in parallel.
- **User Story 2 & 3**: T009 (IPC socket dispatcher) and T012 (CPM encoder) can be developed in parallel after Foundational tasks complete.
