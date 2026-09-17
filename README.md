# Mobile Embedded System Protocol

Versioned contract shared by the Android application and embedded implementation of the distributed telemetry system.

The repository contains the wire-format specification, MQTT topic rules and conformance vectors. It deliberately does not contain a Java- or C-specific client library: each platform keeps its native implementation and proves compatibility against the same vectors.

## Version 1

- Binary payload: 54 bytes, little-endian.
- Message types: `TELEMETRY` and `COMMAND`.
- MQTT transport: QoS 0 for telemetry and QoS 1 for commands.
- Duplicate identity: `deviceSerial + sequence`.

Read [the v1 specification](spec/lmash-v1.md) before changing a serializer, parser or MQTT topic builder. Every protocol change must add or update a vector in `vectors/` and be adopted by both Android and embedded implementations before it is used in an integration release.

## Consumers

The main embedded repository and the Android repository each add this repository as a `protocol/` Git submodule. They pin a known protocol commit; production compatibility is established by updating both pointers only after their conformance checks pass.
