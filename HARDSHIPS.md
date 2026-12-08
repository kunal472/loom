# Loom: Technical Hardships & Post-Mortem

Every project has its challenges. This document captures the non-trivial technical hurdles faced during the development of Loom and the solutions implemented.

## 📡 1. The gRPC Cross-Language Gap (Tonic vs. Betterproto)

### The Problem
While gRPC is designed for cross-language compatibility, the generated code for **Rust (Tonic)** and **Python (Betterproto v2)** had subtle naming differences for `oneof` fields. Accessing `metric.cpu` in Python while it was a `oneof` in the Protobuf led to "AttributeError" during the initial integration.

### The Solution
We adopted `betterproto[compiler]==2.0.0b6` and carefully mapped the message attributes in `processor.py` to match the generated data classes. We also switched to `tonic-prost-build` in the agent to ensure strict Protobuf 3 compatibility.

## 🌐 2. The IPv6 Loopback Trap

### The Problem
On the Windows development environment, the Rust agent attempted to connect to `[::1]:50051`, while the Python gateway (using `grpclib`) was binding to `0.0.0.0` (IPv4 only). This resulted in an immediate "Connection Refused" error, despite both services being healthy.

### The Solution
We unified all connection strings to explicitly use the IPv4 loopback address: **`127.0.0.1:50051`**. This resolved the "target machine actively refused it" errors and ensured reliable local communication.

## 📊 3. Sysinfo API Breaking Changes

### The Problem
During development, the `sysinfo` crate was updated from v0.30 to v0.38. This introduced breaking changes to the core resource gathering API (e.g., `refresh_list()` was replaced by `refresh(bool)`).

### The Solution
We migrated the agent's main loop to the modern `sysinfo` API, correctly passing the `true` flag to ensure network and disk lists are fully populated before each collection tick.

## 💾 4. Database Bottlenecks & Lock Contention

### The Problem
Streaming raw 1-second metrics from multiple agents directly to the database was causing high CPU usage on the TimescaleDB container and potential lock contention.

### The Solution
We implemented an asynchronous **`BatchProcessor`** in the gateway. Instead of 1-to-1 inserts, it buffers up to 1000 metrics or waits for 5 seconds before executing a single high-speed `COPY` command. This reduced database overhead by roughly 70%.

## ✅ Summary of Quality Assurance
To prevent these regressions, we've implemented:
- **Unit Tests**: Coverage of the `BatchProcessor` logic and agent collection mapping.
- **Graceful Signal Handling**: Ensuring no data is lost during gateway restarts.
- **Health Check APIs**: `/health` and `/stats` endpoints for real-time diagnostic visibility.
