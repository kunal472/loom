# Loom: High-Performance Monitoring Engine

Loom is a self-hosted, modular monitoring system designed for real-time system observability. It features a lightweight Rust agent, a high-throughput gRPC ingestion gateway, and a modern, interactive visualization dashboard.

## 🚀 Key Features

- **Binary Stream Optimization**: Uses Protobuf to reduce network overhead by up to 80% compared to JSON.
- **Micro-Aggregations**: TimescaleDB-backed continuous aggregates for efficient long-term storage and downsampling.
- **Smart Alerting**: Redis-integrated alerting engine with state deduplication and Discord notification support.
- **Visx-Powered Dashboard**: High-resolution time-series visualizations with Next.js 15 and D3 primitives.

## 🏗️ Architecture

```mermaid
graph TD
    Agent[Rust Agent] -- gRPC Stream --> Gateway[FastAPI Gateway]
    Gateway -- Batch Insert --> DB[(TimescaleDB)]
    Gateway -- Set State --> Redis[(Redis)]
    Gateway -- Notify --> Discord[Discord Webhook]
    UI[Next.js Dashboard] -- REST API --> Gateway
```

## 📂 Project Structure

- **`/agent`**: Rust metrics collector utilizing `sysinfo` and `tonic`.
- **`/gateway`**: FastAPI server handling ingestion, database persistence, and alerting.
- **`/frontend`**: Next.js 15 dashboard with Visx/Tailwind 4.0.
- **`/proto`**: Single source of truth for the gRPC metrics schema.

## 🛠️ Quick Start

### 1. Start Infrastructure
Ensure Docker is running, then launch the database and cache:
```bash
docker-compose up -d
```

### 2. Start Gateway
```bash
cd gateway
uv run python -m app.main
```

### 3. Start Agent
```bash
cd agent
cargo run
```

### 4. Start Frontend
```bash
cd frontend
npm install
npm run dev
```

## 📈 Documentation Links
- [Detailed Architecture](./ARCHITECTURE.md)
- [Technical Hardships & Post-Mortem](./HARDSHIPS.md)
- [Gateway API Reference](./gateway/README.md)
- [Testing & Coverage Report](./HARDSHIPS.md#Quality-Assurance)
