# 🚀 Observability Stack (Docker Compose)

[![Docker](https://img.shields.io/badge/docker-ready-blue)]()
[![Observability](https://img.shields.io/badge/observability-stack-green)]()
[![License](https://img.shields.io/badge/license-MIT-lightgrey)]()

> Production-like observability stack for **local environments with limited resources**

---

## 📖 Overview

This project provides a **modern observability stack** using:

- **Metrics** → Prometheus
- **Logs** → Loki + Alloy
- **Traces** → Tempo + OpenTelemetry Collector
- **Visualization** → Grafana

Designed to be:
- ✅ Lightweight
- ✅ Reproducible
- ✅ Production-inspired
- ✅ Easy to run locally

---

## 🧱 Architecture

```mermaid
graph TD
    App[Applications] --> OTel[OTel Collector]
    OTel --> Tempo["Tempo (Traces)"]
    OTel --> Prom["Prometheus (Metrics)"]

    Docker["Docker Containers"] --> Alloy[Alloy]
    Alloy --> Loki["Loki (Logs)"]

    Prom --> Grafana
    Loki --> Grafana
    Tempo --> Grafana
```

---

## 🔄 Data Flow

### Metrics Flow
```mermaid
graph LR
    NodeExporter --> Prometheus --> Grafana
    cAdvisor --> Prometheus
```

### Logs Flow
```mermaid
graph LR
    Docker --> Alloy --> Loki --> Grafana
```

### Traces Flow
```mermaid
sequenceDiagram
    participant App
    participant OTel
    participant Tempo
    participant Grafana

    App->>OTel: OTLP traces
    OTel->>Tempo: export
    Grafana->>Tempo: query traces
```

---

## 🧰 Stack Components

| Component | Purpose |
|----------|--------|
| Prometheus | Metrics collection |
| Grafana | Visualization |
| Loki | Log storage |
| Tempo | Distributed tracing |
| OTel Collector | Telemetry gateway |
| Alloy | Log collector |
| Node Exporter | Host metrics |
| cAdvisor | Container metrics |

---

## 📁 Project Structure

```text
.
├── docker-compose.yml
├── prometheus/
├── loki/
├── tempo/
├── otel/
├── alloy/
└── grafana/
```

---

## ⚙️ Requirements

- Docker
- Docker Compose
- ~2GB RAM minimum

---

## ▶️ Quick Start

```bash
git clone https://github.com/zeimerx-sw/testlab-observability.git
cd testlab-observability
docker compose up -d
```

Reset:

```bash
docker compose down -v
docker compose up -d
```

---

## 🌐 Access

| Service | URL |
|--------|-----|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Loki | http://localhost:3100 |
| Tempo | http://localhost:3200 |

---

## 🔐 Grafana Login

```
user: admin
password: admin
```

---

## 🧪 Validation

```bash
docker compose ps
```

```bash
curl http://localhost:9090/-/healthy
curl http://localhost:3100/ready
curl http://localhost:3200/ready
```

---

## 📊 Features

- Centralized observability
- OTLP support (gRPC + HTTP)
- Auto-provisioned Grafana datasources
- Persistent storage
- Docker-native setup

---

## ⚖️ Trade-offs

### Pros
- Lightweight
- Easy setup
- Production-like architecture

### Cons
- No HA
- Local storage only
- No autoscaling

---

## 🚀 Next Steps

- Add application instrumentation (OpenTelemetry)
- Create dashboards
- Add alerting (Alertmanager)
- Move to Kubernetes for production

---

## 📄 License

MIT License

---

## 💡 Notes

This project is intended for:
- Learning observability
- Local development
- Testing instrumentation

Not intended for direct production use.
