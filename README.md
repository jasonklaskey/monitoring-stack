# monitoring-stack

Prometheus, Grafana and node-exporter in one `docker compose up`. Prometheus scrapes the host metrics and Grafana is pre-wired to Prometheus.

## Use it
```bash
docker compose up -d
```

- Grafana: http://localhost:3000 (admin / admin)
- Prometheus: http://localhost:9090

In Grafana, import dashboard ID `1860` (Node Exporter Full) to see CPU, memory, disk and network.

```bash
docker compose down
```
