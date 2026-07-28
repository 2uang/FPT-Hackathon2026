# Data Model & Schemas: Phase 1 V2X CPM Communication

**Feature**: Phase 1 V2X ECU and Bench Scenario Player CPM Communication  
**Spec**: [spec.md](spec.md)

## Data Entities

### 1. CPM Frame (R1 Contract - ASN.1 UPER)

Represents incoming/outgoing Collective Perception Message payload.

| Field | Type | Unit / Format | Description |
|---|---|---|---|
| `header.protocolVersion` | Integer | - | Protocol version (default: 2) |
| `header.messageID` | Integer | - | CPM Message ID (14) |
| `header.stationID` | Unsigned Int32 | - | Originating station (Vehicle B = 1002, Vehicle A = 1001) |
| `cpm.generationDeltaTime` | Unsigned Int16 | ms (mod 65536) | Generation time relative to reference epoch |
| `cpm.managementContainer` | Container | - | Reference position (Lat, Long, Elevation, Confidence) |
| `cpm.perceivedObjectContainer` | List<PerceivedObject> | - | Array of objects detected by station |

### 2. Perceived Object (CPM Container Element)

Object detected by originating station (e.g. Vehicle B perceiving Vehicle C).

| Field | Type | Unit | Description |
|---|---|---|---|
| `objectID` | Integer (0-255) | - | Local tracking ID assigned by sender |
| `timeDistance` | Integer | ms | Measurement age relative to generation time |
| `xDistance` | Float/Int | dm (decimeters) | Relative X offset (longitudinal distance) |
| `yDistance` | Float/Int | dm (decimeters) | Relative Y offset (lateral distance) |
| `xSpeed` | Float/Int | cm/s | Relative X velocity |
| `ySpeed` | Float/Int | cm/s | Relative Y velocity |
| `classification` | Enum | - | Object class (1 = passengerCar, 2 = truck, etc.) |

### 3. Relayed Perceived Object (R2 Contract - JSON Schema)

Standardized internal payload sent over IPC from V2X ECU to ADA ECU.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "R2_RelayedPerceivedObject",
  "type": "object",
  "required": [
    "timestamp_ms",
    "station_id",
    "object_id",
    "distance_m",
    "relative_velocity_ms",
    "source"
  ],
  "properties": {
    "timestamp_ms": {
      "type": "integer",
      "description": "Timestamp in Unix epoch milliseconds"
    },
    "station_id": {
      "type": "integer",
      "description": "Station ID of relay sender (Vehicle B)"
    },
    "object_id": {
      "type": "integer",
      "description": "Track ID of perceived object"
    },
    "distance_m": {
      "type": "number",
      "description": "Relative distance d_BC or composed distance in meters"
    },
    "relative_velocity_ms": {
      "type": "number",
      "description": "Relative speed in m/s"
    },
    "heading_deg": {
      "type": "number",
      "description": "Relative heading in degrees"
    },
    "confidence": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 1.0,
      "description": "Detection confidence score"
    },
    "source": {
      "type": "string",
      "enum": ["v2x_relayed"],
      "description": "Perception source classification tag"
    }
  }
}
```
