# Loom: System Architecture

Loom is a high-throughput monitoring engine designed to minimize the cost of real-time data ingestion while providing rich, granular insights. This document details the technical design of its components.

## 📡 The Data Journey

### 1. Extraction (Agent/Rust)
The Rust agent is a compiled binary designed for low resource consumption.
- **Collector**: Uses the `sysinfo` crate to extract CPU, Memory, Disk, and Network metrics every 1 second.
- **Transport**: Maintains a long-lived bidirectional gRPC stream to the gateway. Metrics are buffered into a `MetricBatch` message to reduce syscall overhead.

### 2. Ingestion & Orchestration (Gateway/Python)
The FastAPI gateway acts as the central coordinator.
- **gRPC Server**: Managed by `grpclib`. It receives binary streams, deserializes them using `betterproto`, and routes them to a `BatchProcessor`.
- **BatchProcessor**: An async buffer that accumulates metrics and executes high-speed `COPY` commands into TimescaleDB using `asyncpg` to prevent database lock contention.
- **Alerting Engine**: A background worker that evaluates threshold logic (e.g., CPU > 90% for 2 minutes) every 20 seconds. It stores active alert states in **Redis** for deduplication.

### 3. Persistence (TimescaleDB)
- **Hypertables**: All raw metrics are stored in partitioned hypertables for efficient time-range filtering.
- **Continuous Aggregates**: Loom automatically calculates 1-minute and 1-hour rollups. Dashboard queries are served from these materialized views, accelerating time-series rendering by 50x-100x.
- **Retention**: Raw data is dropped after 7 days, maintaining disk efficiency.

### 4. Visualization (Frontend/Next.js)
- **Framework**: Next.js 15 with App Router.
- **Visuals**: Charts are built with **Visx**, providing low-level SVG/D3 primitives for high frame-rate rendering.
- **Styling**: Tailwind CSS 4.0 for a bespoke, glassmorphic dark-mode interface.

## 🛠️ Data Flow Diagram

```mermaid
sequenceDiagram
    participant A as Rust Agent
    participant G as FastAPI Gateway
    participant R as Redis (State)
    participant D as TimescaleDB (TSDB)
    participant F as Next.js Dashboard

    A->>G: gRPC Stream (MetricBatch)
    G->>D: Batch Insert (AsyncPG)
    G->>R: Update Alert State
    G->>G: Evaluate Thresholds
    G-->>Discord: Alert Firing (Webhook)
    F->>G: REST Request (/history)
    G->>D: Query (Continuous Aggregates)
    D-->>F: Aggregated JSON
```

## 🔐 Security & Reliability
- **Connection Handling**: The agent and gateway handle IPv4 loopback mismatches through unified `127.0.0.1` binding.
- **Graceful Shutdown**: All components use signal handling (SIGINT/SIGTERM) to flush buffers and close connections before exiting.
- **Retry Logic**: The gateway features an async reconnection loop for the database to handle Docker startup delays.
