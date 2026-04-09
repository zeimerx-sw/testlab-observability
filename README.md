# Observability Stack (Docker Compose)

Este projeto fornece uma infraestrutura de observabilidade **production-like** para ambientes locais com recursos limitados, utilizando Docker Compose.

A stack cobre os três pilares fundamentais de observabilidade:

- **Métricas** → Prometheus
- **Logs** → Loki + Alloy
- **Traces** → Tempo + OpenTelemetry Collector
- **Visualização** → Grafana

---

# 🧱 Arquitetura

                ┌──────────────┐
                │  Applications │
                └──────┬───────┘
                       │ OTLP
                       ▼
              ┌────────────────────┐
              │ OTel Collector     │
              └──────┬─────────────┘
                     │
        ┌────────────┼───────────────┐
        ▼            ▼               ▼
    Prometheus     Tempo           Loki
     (metrics)    (traces)        (logs)
        │                             ▲
        │                             │
        ▼                             │
     Grafana ◄────────────────── Alloy
   (dashboards)             (log collector)

---

# 🚀 Serviços utilizados

## Prometheus
- Coleta métricas da stack e do host
- Scrape de:
  - node-exporter
  - cadvisor
  - otel-collector

## Grafana
- Visualização centralizada
- Datasources provisionados automaticamente:
  - Prometheus
  - Loki
  - Tempo

## Loki
- Armazenamento de logs
- Recebe logs via Alloy

## Tempo
- Armazenamento de traces distribuídos
- Recebe dados do OTel Collector

## OpenTelemetry Collector
- Gateway de telemetria
- Recebe OTLP (gRPC/HTTP)
- Exporta para Tempo

## Alloy
- Coleta logs de containers Docker
- Envia para Loki

## Node Exporter
- Métricas do host

## cAdvisor
- Métricas de containers

---

# 📁 Estrutura do projeto

.
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml
├── otel/
│   └── config.yaml
├── tempo/
│   └── tempo.yaml
├── loki/
│   └── loki-config.yaml
├── alloy/
│   └── config.alloy
└── grafana/
    └── provisioning/
        └── datasources/
            └── datasources.yml

---

# ⚙️ Pré-requisitos

- Docker
- Docker Compose
- ~2GB a 4GB de memória disponível

---

# ▶️ Subida da stack

docker compose up -d

Para recriar completamente:

docker compose down -v
docker compose up -d

---

# 🌐 Endpoints

| Serviço | URL |
|--------|-----|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Loki | http://localhost:3100 |
| Tempo | http://localhost:3200 |
| Node Exporter | http://localhost:9100 |
| cAdvisor | http://localhost:8081 |
| OTel Collector (metrics) | http://localhost:8889 |
| OTel Collector (health) | http://localhost:13133 |

---

# 🔐 Credenciais Grafana

user: admin  
password: admin

---

# 📊 Configuração do Prometheus

Arquivo: `prometheus/prometheus.yml`

Scrape configurado para:

- prometheus
- node-exporter
- cadvisor
- otel-collector

---

# 📦 OpenTelemetry Collector

Arquivo: `otel/config.yaml`

- Recebe OTLP (gRPC/HTTP)
- Exporta traces para Tempo
- Expõe métricas internas em `:8889`
- Health check em `:13133`

---

# 🧾 Logs (Loki + Alloy)

- Alloy descobre containers via Docker
- Lê logs diretamente do Docker daemon
- Envia para Loki

Labels padrão:
- container
- stream
- compose_service
- compose_project

---

# 🔎 Traces (Tempo)

- Recebe traces via OTLP (Collector)
- Armazenamento local
- Pronto para integração com aplicações

---

# 📈 Grafana

Provisionamento automático de datasources:

- Prometheus
- Loki
- Tempo

Acesse:
http://localhost:3000

---

# 💾 Persistência

Volumes utilizados:

- prometheus_data
- grafana_data
- loki_data
- tempo_data

Garantem que dados não sejam perdidos entre reinicializações.

---

# ⚖️ Trade-offs da solução

## Vantagens
- Arquitetura próxima de produção
- Baixo consumo de recursos
- Fácil de subir e reproduzir
- Stack moderna (OTel + Grafana ecosystem)

## Limitações
- Sem alta disponibilidade (HA)
- Storage local (não distribuído)
- Sem autoscaling
- Não recomendado para produção real

---

# 🧪 Validação rápida

docker compose ps

## Testes básicos

curl http://localhost:9090/-/healthy  
curl http://localhost:3100/ready  
curl http://localhost:3200/ready  
curl http://localhost:13133/  
curl http://localhost:9100/metrics | head

---

# 🔄 Fluxo de dados

## Métricas
node-exporter / cadvisor → Prometheus → Grafana

## Logs
Docker → Alloy → Loki → Grafana

## Traces
Application → OTel Collector → Tempo → Grafana

---

# 📌 Próximos passos recomendados

- Instrumentar aplicação com OpenTelemetry
- Criar dashboards no Grafana
- Adicionar alertas (Alertmanager)
- Migrar storage para S3/MinIO (produção)
- Adicionar tracing distribuído real

---

# 🧠 Observações finais

Esta stack foi desenhada para:

- ser didática
- ser reproduzível
- manter baixo custo de execução local
- preservar conceitos de arquitetura real

Para produção, recomenda-se:
- Kubernetes
- storage distribuído
- HA
- segurança (auth, TLS)

---

# ✅ Status

Stack pronta para:
- desenvolvimento
- testes
- aprendizado de observabilidade
- validação de instrumentação
