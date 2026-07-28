# Research & Technical Decisions: Phase 1 V2X CPM Communication

**Feature**: Phase 1 V2X ECU and Bench Scenario Player CPM Communication  
**Spec**: [spec.md](spec.md)

## Decision 1: ASN.1 UPER Codec Selection for ETSI CPM (R1 Contract)

- **Decision**: Use `Vanetza` / `asn1c` generated C++ ASN.1 Unaligned Packed Encoding Rules (UPER) codecs for CPM parsing and encoding.
- **Rationale**: 
  - ETSI EN 302 637-2 and TS 103 324 mandate ASN.1 UPER encoding over V2X PHY/MAC.
  - `Vanetza` is the standard open-source C++ V2X protocol stack providing compliant ETSI ITS stack implementations and bindings.
  - Zero external runtime overhead; high-throughput decoding (<1 ms per message).
- **Alternatives Considered**:
  - Python `asn1tools`: Evaluated for quick prototyping, but rejected for production V2X ECU build due to higher runtime latency (>10 ms) violating SC-002.
  - Custom bitstream parser: Rejected due to standard compliance risk and high maintenance cost.

## Decision 2: Intra-Ego V2X ECU to ADA ECU IPC Transport (R2 Contract)

- **Decision**: Use lightweight JSON over local Unix Domain Sockets / TCP localhost for forwarding decoded CPM objects (R2 schema) from V2X ECU to ADA ECU.
- **Rationale**:
  - Loose coupling between nodes under CarSky single-blueprint multi-container environment.
  - Easy inspection and debuggability using standard JSON tooling (`jq`, packet sniffers).
  - R2 payload size is tiny (<500 bytes per 10 Hz frame), resulting in negligible socket overhead (<0.5 ms latency).
- **Alternatives Considered**:
  - Shared memory ring buffer: Extremely fast, but rejected for Phase 1 to prioritize debuggability, clean process boundaries, and contract simplicity (R2 JSON).
  - Protocol Buffers / FlatBuffers: Deferred; JSON satisfies all Phase 1 throughput/latency requirements (SC-002 <15 ms total).

## Decision 3: Scenario Player Bench Simulation Seam (R7 Contract)

- **Decision**: Bench Scenario Player runs as a standalone process publishing pre-recorded or synthetic ASN.1 UPER CPM frames over UDP socket/Ethernet bridge representing Vehicle B relaying perception of Vehicle C.
- **Rationale**:
  - Sanctioned test equipment node on CarSky.
  - Allows reproducible automated integration testing without hardware modems.
