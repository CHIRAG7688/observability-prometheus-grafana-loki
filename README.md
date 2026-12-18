# observability-prometheus-grafana-loki

[![Prometheus](https://img.shields.io/badge/Prometheus-Metrics_%26_Alerts-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)
[![Loki](https://img.shields.io/badge/Grafana_Loki-Log_Aggregation-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/oss/loki/)
[![Docker Compose](https://img.shields.io/badge/Docker_Compose-Local_Sandbox-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](./LICENSE)

Full-stack **Observability, Logging & Alerting** blueprint using **Prometheus**, **Grafana**, **Loki**, and **Promtail** — runnable **100% locally for $0 via Docker Compose** or deployed to **Azure AKS** via **Argo CD** (**[gitops-argocd-platform](https://github.com/CHIRAG7688/gitops-argocd-platform)**).

---

## Observability Data-Flow Diagram

```mermaid
flowchart LR
    APP["sample-api (/metrics + JSON stdout)"] -->|"Pull scrape (15s)"| PROM["Prometheus (7d retention)"]
    APP -->|"Log tailing"| PT["Promtail"]
    PT -->|"Push logs"| LOKI["Grafana Loki (7d retention)"]
    PROM --> GRAF["Grafana Dashboards"]
    LOKI --> GRAF
    PROM --> ALERT["Alert Rules (TargetDown / High5xx / CrashLoop / OOM)"]
```

---

## Repository Structure

```text
observability-prometheus-grafana-loki/
├── docker-compose.yml                          # Zero-cost local sandbox
├── prometheus/
│   ├── prometheus.yml                          # Scrape config for self, sample-api, Loki
│   └── alerts/platform-alerts.yml              # PromQL alert definitions
├── loki/
│   ├── loki-config.yml                         # TSDB filesystem storage + 7d retention
│   └── promtail-config.yml                     # Log shipper config
├── grafana/
│   ├── provisioning/datasources/datasources.yml
│   ├── provisioning/dashboards/dashboards.yml
│   └── dashboards/platform-overview.json       # Pre-built metrics + logs dashboard
├── kubernetes/
│   ├── manifests/monitoring-crds.yaml          # Namespace, ServiceMonitor, PrometheusRule
│   └── helm-values/                            # Cost-conscious AKS Helm values
├── LICENSE
└── README.md
```

---

## Quick Start (100% Local, $0 Cost)

```bash
# Start Prometheus (9090), Loki (3100), Promtail, and Grafana (3000)
docker compose up -d

# Stop and clean up
docker compose down
```

- **Grafana:** `http://localhost:3000` (default local sandbox credentials configured via `.env` / `docker-compose.yml` — change for any shared environment)
- **Prometheus:** `http://localhost:9090`
- **Loki Ready Check:** `http://localhost:3100/ready`

---

## Key PromQL Queries (Interview Cheat Sheet)

| Goal | Query |
| :--- | :--- |
| Request Rate (RPS) | `sum by (path) (rate(http_requests_total[5m]))` |
| Error Rate % | `sum(rate(http_requests_total{status=~"5.."}[5m])) / clamp_min(sum(rate(http_requests_total[5m])), 0.001) * 100` |
| Average Latency | `sum(rate(http_request_duration_seconds_sum[5m])) / clamp_min(sum(rate(http_requests_total[5m])), 0.001)` |
| Container Restarts | `increase(kube_pod_container_status_restarts_total[15m]) > 3` |
