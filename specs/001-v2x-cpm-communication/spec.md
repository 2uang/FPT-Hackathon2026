# Feature Specification: V2X ECU and Bench Scenario Player CPM Communication

**Feature Branch**: `001-v2x-cpm-communication`

**Created**: 2026-07-28

**Status**: Draft

**Input**: User description: "Phase 1: V2X ECU and Bench Scenario Player CPM communication"

## Clarifications

### Session 2026-07-28
- No critical ambiguities detected worth formal clarification. All functional scope, messaging contracts (R1, R2, R7), and latency/reliability requirements are strictly defined.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Benchmark CPM Message Ingestion & Decoding (Priority: P1)

As the V2X ECU in vehicle A (Ego vehicle), I want to receive standard ASN.1 UPER-encoded Collective Perception Messages (CPMs) sent by the bench Scenario Player over the simulated network, so that relayed perception data (vehicle B detecting vehicle C) is successfully ingested and validated.

**Why this priority**: Core comms functionality required to enable cooperative non-line-of-sight awareness. Without CPM reception and UPER decoding, downstream perception fusion cannot function.

**Independent Test**: Can be fully tested by running the Scenario Player to send sample golden-vector CPM frames over the simulated Ethernet bridge link to V2X ECU, verifying that V2X ECU receives, parses, and decodes CPM fields accurately.

**Acceptance Scenarios**:

1. **Given** V2X ECU is listening on the simulated network interface, **When** the Bench Scenario Player broadcasts an ASN.1 UPER-encoded CPM message containing perception data of Vehicle C, **Then** V2X ECU receives the message without socket/link errors and decodes the ASN.1 structure cleanly.
2. **Given** a corrupted or invalid CPM frame is transmitted by the test bench, **When** V2X ECU attempts decoding, **Then** V2X ECU rejects the invalid message gracefully, logs a decoding warning, and remains active without crashing.

---

### User Story 2 - Intra-Ego Perception Dispatch to ADA ECU (R2 Interface) (Priority: P2)

As the V2X ECU, I want to convert decoded CPM perceived objects into standardized intra-ego JSON object messages (R2 contract) and transmit them to the ADA ECU, so that the ADA ECU can store and fuse relayed track information.

**Why this priority**: Enables contract compliance for intra-ego communications (R2) between V2X ECU and ADA ECU.

**Independent Test**: Can be tested independently by mocking the network CPM input and verifying that the V2X ECU generates R2-compliant JSON streams delivered to the designated local IPC socket / endpoint.

**Acceptance Scenarios**:

1. **Given** a decoded CPM message with perceived object coordinates (distance, relative speed, station ID), **When** V2X ECU processes the object, **Then** it formats an R2 JSON message with fields (`object_id`, `distance`, `relative_velocity`, `confidence`, `source="v2x_relayed"`) and dispatches it to the ADA ECU interface.
2. **Given** high frequency CPM broadcasts (e.g. 10 Hz), **When** messages flow continuously from Scenario Player, **Then** V2X ECU maintains message throughput under 15ms latency without dropping frames or queuing indefinitely.

---

### User Story 3 - Ego Station CPM Transmission (Priority: P3)

As the V2X ECU, I want to periodically encode Ego vehicle state and perception into outgoing ASN.1 UPER CPM messages and transmit them onto the V2X network seam, allowing other connected nodes to receive Ego's awareness.

**Why this priority**: Completes bidirectional V2X capability, supporting future multi-vehicle mesh communication.

**Independent Test**: Can be tested by inspecting transmitted network packets from V2X ECU using golden-vector ASN.1 decoders to confirm strict compliance with ETSI/Vanetza UPER specs.

**Acceptance Scenarios**:

1. **Given** V2X ECU is active with local Ego sensor tracks, **When** the transmission timer triggers (1-10 Hz), **Then** V2X ECU constructs a valid CPM frame with Ego station ID, pose, and active tracks, encodes it to ASN.1 UPER, and sends it onto the simulated network.

---

### Edge Cases

- What happens when network latency spikes or packets are dropped over the simulated bridge? The V2X ECU must handle frame drops gracefully without losing socket state.
- How does the system handle unexpected CPM container types or unknown optional fields? V2X ECU decoder must safely ignore unsupported extensions while decoding mandatory containers.
- What happens if the R2 consumer (ADA ECU) is temporarily unreachable? V2X ECU must queue or drop un-sent R2 notifications without leaking memory or blocking incoming network packet handlers.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: V2X ECU MUST bind to the designated simulated network interface (Ethernet bridge / socket) and listen for incoming V2X broadcast traffic.
- **FR-002**: V2X ECU MUST parse and decode ASN.1 UPER-encoded Collective Perception Messages (CPMs) matching the ETSI EN 302 637-2 / Vanetza ITS2 profile (R1 contract).
- **FR-003**: V2X ECU MUST extract perceived objects from received CPMs, including distance, relative velocity, heading, and originating station ID.
- **FR-004**: V2X ECU MUST map decoded CPM perceived objects into the internal R2 JSON object schema format.
- **FR-005**: V2X ECU MUST forward formatted R2 JSON messages to the ADA ECU over the specified intra-ego IPC link.
- **FR-006**: V2X ECU MUST gracefully handle malformed packets, logging error metrics while remaining operational.
- **FR-007**: Bench Scenario Player MUST generate deterministic sequence of ASN.1 UPER CPM frames representing Vehicle B detecting Vehicle C for automated bench testing.

### Key Entities

- **Collective Perception Message (CPM)**: ETSI standard message containing Management Container (station ID, timestamp, reference position), Station Data Container, and Perceived Object Containers (object distance, speed, classification, confidence).
- **Relayed Perceived Object (R2 Object)**: Internal JSON payload delivered from V2X ECU to ADA ECU representing a vehicle (e.g., Vehicle C) detected by an external station (e.g., Vehicle B) and relayed over V2X.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of valid golden-vector CPM binary payloads from Scenario Player are decoded cleanly by V2X ECU with zero field corruption.
- **SC-002**: End-to-end processing latency within V2X ECU (from binary CPM socket reception to R2 JSON dispatch) is less than 15 milliseconds.
- **SC-003**: V2X ECU processes continuous 10 Hz CPM streams for at least 1 hour with zero crashes, zero memory leaks, and zero unhandled exceptions.
- **SC-004**: R2 JSON output strictly conforms to JSON schema validation criteria in 100% of test runs.

## Assumptions

- **Target Network Environment**: CarSky cloud platform Ethernet bridge or local Linux socket network interface simulating V2X IEEE 802.11p / C-V2X PHY/MAC.
- **ASN.1 Codec Library**: Vanetza ITS2 / asn1c or equivalent standard C++/Python ASN.1 UPER codec toolchain is used for encoding/decoding.
- **Security Envelope**: Milestone 1 operates with unsigned V2X messages (PKI / IEEE 1609.2 security envelopes are out of scope for M1 Phase 1).
- **IPC Protocol**: Intra-ego V2X ECU to ADA ECU messaging uses lightweight JSON over TCP/UDP sockets or IPC domain sockets (R2 contract).
