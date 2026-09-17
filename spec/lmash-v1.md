# LMash payload v1

## Scope

This document defines the v1 application payload independently of Wi-Fi, LTE, LoRa and MQTT framing. All multi-byte fields use little-endian byte order. The payload length is exactly 54 bytes.

## Header and identity

| Offset | Size | Field | Encoding |
|---:|---:|---|---|
| 0 | 1 | `version` | unsigned 8-bit; v1 is `1` |
| 1 | 1 | `messageType` | `0` TELEMETRY, `1` COMMAND |
| 2 | 1 | `commandType` | `0` NONE, `1` CHECK_IN, `2` HOLD, `3` RETURN |
| 3 | 1 | `flags` | unsigned 8-bit; reserved in v1 |
| 4 | 1 | `ttl` | unsigned 8-bit forwarding limit |
| 5 | 4 | `sequence` | unsigned 32-bit |
| 9 | 4 | `timestamp` | unsigned 32-bit Unix time in seconds |
| 13 | 8 | `deviceSerial` | unsigned 64-bit device serial |
| 21 | 8 | `userId` | unsigned 64-bit user identifier |
| 29 | 8 | `destinationId` | unsigned 64-bit receiver identifier |

The duplicate key is the pair `(deviceSerial, sequence)`. A receiver must process a repeated logical payload once, even if it arrives by more than one transport.

## Telemetry fields

| Offset | Size | Field | Encoding |
|---:|---:|---|---|
| 37 | 2 | `temperatureX100` | signed 16-bit Celsius × 100 |
| 39 | 2 | `pulseBpm` | unsigned 16-bit beats per minute |
| 41 | 1 | `pressureSys` | unsigned 8-bit systolic pressure |
| 42 | 1 | `pressureDia` | unsigned 8-bit diastolic pressure |
| 43 | 4 | `latitudeE7` | signed 32-bit degrees × 10⁷ |
| 47 | 4 | `longitudeE7` | signed 32-bit degrees × 10⁷ |
| 51 | 2 | `headingCdeg` | unsigned 16-bit degrees × 100 |
| 53 | 1 | `positionQuality` | unsigned 8-bit: 0 unavailable, 1 low, 2 limited, 3 good |

For a `COMMAND` payload, telemetry fields are set to zero and are not interpreted.

## MQTT topics

Topics are generated rather than hard-coded on an edge device:

```text
<network_root>/<hierarchy_path>/<message_type>/to/<destination_id>/from/<source_id>
```

`message_type` is `telemetry` or `command`. MQTT uses QoS 0 for telemetry and QoS 1 for commands. MQTT delivery guarantees do not replace duplicate suppression by `(deviceSerial, sequence)`.

## Compatibility rules

Unknown payload versions and invalid payload lengths are rejected. A change to field order, width, unit, message type, command type or topic grammar requires a new specification version and matching conformance vectors. Additive behavior that leaves every v1 byte and topic unchanged may remain within v1.
