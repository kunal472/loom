# Loom Protocol Buffers

The `metrics.proto` file is the **Single Source of Truth** for the gRPC communication between the Loom Agent and the Loom Gateway.

## 📡 Protocol Overview

- **Service**: `LoomIngestion`
- **Method**: `PushMetrics`
- **Type**: Bidirectional Streaming
- **Payload**: `MetricBatch` (includes CPU, Memory, Disk, and Network types)

## 🗺️ Schema Design

The schema uses a `oneof` polymorphic container for efficiency, allowing different metric types to be packed into a single message batch to reduce total network packets.

### `MetricBatch`
- `host_id`: Unique identifier for the agent.
- `timestamp`: Collection time (UTC).
- `metrics`: Array of `SystemMetric`.

## 🛠️ Code Generation

### Rust (Agent)
Handled by `tonic-prost-build` in `agent/build.rs`.
```rust
tonic_prost_build::configure()
    .build_server(false)
    .compile_protos(&["../proto/metrics.proto"], &["../proto"])?;
```

### Python (Gateway)
Handled by `betterproto` v2.
```bash
python -m betterproto.plugin.python --out loom/v1 ../proto/metrics.proto
```

## 📐 Extension Guide
To add new metrics (e.g., GPU or Process-level stats):
1.  Add the new message type at the bottom of `metrics.proto`.
2.  Update the `oneof data` block in `SystemMetric`.
3.  Re-generate both codebases.
