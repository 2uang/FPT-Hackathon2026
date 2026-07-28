# Quickstart Guide: Phase 1 V2X CPM Communication

**Feature**: Phase 1 V2X ECU and Bench Scenario Player CPM Communication  
**Spec**: [spec.md](spec.md)

## Overview

This guide explains how to build, run, and test the Phase 1 V2X ECU node with the bench Scenario Player simulator.

## Prerequisites

- Linux build environment with GCC/G++, Rust 1.75+, or Python 3.11+
- `vanetza` / `asn1c` or Python `asn1tools` dependency (for golden vector test suite)
- `pytest` for running contract and integration tests

## Running Integration Test Suite

### 1. Build / Prepare V2X ECU Node & Simulator

```bash
# Verify environment dependencies
./.specify/scripts/bash/check-prerequisites.sh
```

### 2. Run Bench Scenario Player Generator

```bash
# Launch bench scenario player sending golden-vector CPM frames
python3 -m v2x_ecu.bench_scenario_player --scenario convoy_nlos_relay --port 5001 --rate 10
```

### 3. Run V2X ECU Ingestion Node

```bash
# Run V2X ECU node receiving CPM over UDP port 5001 and outputting R2 JSON to ADA ECU socket
python3 -m v2x_ecu.main --in-port 5001 --ada-socket /tmp/ada_r2.sock
```

### 4. Verify R2 JSON Stream

```bash
# Listen on R2 IPC socket to verify live JSON objects
nc -U /tmp/ada_r2.sock | jq .
```
