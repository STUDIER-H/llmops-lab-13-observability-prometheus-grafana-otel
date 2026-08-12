# 🧪 LAB 13: Instrumentação de Observabilidade de LLMs com Prometheus & Grafana (TTFT / TPS)

## 🎯 Objetivo do Lab
Construir uma plataforma de observabilidade universal para métricas físicas de inferência de LLMs em produção.

---

## 📋 Pré-requisitos
- Ter concluído *DevOps Monitoring, Prometheus, Grafana & OpenTelemetry* (IBM).
- vLLM, Prometheus, Grafana, Docker / K8s.

---

## 🛠️ O que você deve construir neste Lab:

### Etapa 1: Exportação & Scrape Prometheus
1. Configure o scrape do Prometheus para coletar os endpoints de métricas exportados pelo vLLM (`:8000/metrics`).

### Etapa 2: Dashboard Grafana Personalizado
1. Importe e configure o dashboard no Grafana exibindo em tempo real:
   - **TTFT (Time to First Token)** por percentil (p50, p90, p99).
   - **TPS (Tokens per Second)** por modelo.
   - **VRAM Utilization (%)** e ocupação do KV Cache.

---

## ✅ Critérios de Aceitação & Entrega
- [ ] Dashboard no Grafana ativo mostrando os gráficos de latência TTFT e TPS atualizados ao vivo sob carga.
