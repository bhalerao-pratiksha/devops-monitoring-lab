# DevOps Monitoring Lab

Hands-on home lab to learn monitoring and containers: Prometheus, node_exporter and Grafana running in Docker Compose, a custom Grafana dashboard and alert, and a custom Docker image built from a Dockerfile.

## Architecture

node_exporter (:9100) -> Prometheus (:9090) -> Grafana (:3300 on host, 3000 in container)

- node_exporter exposes CPU, memory, disk and network metrics at /metrics
- Prometheus scrapes them every 15 seconds and stores them as time series
- Grafana queries Prometheus with PromQL and shows dashboards and alerts

## Tech stack

Docker, Docker Compose, Prometheus, node_exporter, Grafana, PromQL, nginx, Git

## Repository structure

| Folder | Contents |
| --- | --- |
| monitoring/ | docker-compose.yml and prometheus.yml for the monitoring stack |
| dashboards/ | Grafana dashboard exported as JSON (dashboards as code) |
| docker-practice/ | Dockerfile and web page for a custom nginx image |

## How to run the monitoring stack

1. Install Docker Desktop
2. cd monitoring
3. docker compose up -d
4. Open Grafana at http://localhost:3300 (login admin / admin)
5. Add a Prometheus data source with URL http://prometheus:9090
6. Import dashboards/system-performance-overview.json

## Dashboard: System Performance Overview

| Panel | Type | PromQL |
| --- | --- | --- |
| CPU Usage % | Time series | 100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100) |
| Memory Usage % | Gauge (70 warning, 85 critical) | 100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) |
| Network Traffic | Time series | rate(node_network_receive_bytes_total{device="eth0"}[1m]) and transmit |
| Uptime | Stat | time() - node_boot_time_seconds |

## Alerting

Grafana alert rule "High CPU Usage": fires when CPU is above 80% for 30 seconds (evaluated every 10s, label severity=critical). Tested safely by temporarily lowering the threshold and watching it go Normal -> Pending -> Firing -> Normal.

## Custom Docker image

docker-practice/Dockerfile builds an nginx image serving a static page.

1. docker build -t my-first-image:1.0 .
2. docker run -d --name my-web -p 8088:80 my-first-image:1.0
3. Open http://localhost:8088

Version 1.1 was released by rebuilding with a new tag and replacing the container, keeping 1.0 for rollback.

## Troubleshooting notes

- Grafana failed to start: host port 3000 was already in use. Fixed by remapping to 3300:3000 in docker-compose.yml.
- Grafana reaches Prometheus at http://prometheus:9090 (Compose service name), not localhost.

## What I learned

Containers vs VMs, images and layers, Docker Compose networking and volumes, the Prometheus pull model, metric types (counter, gauge), PromQL with rate(), Grafana panels, thresholds, variables, alert rules and dashboards as code.

## Website monitoring (blackbox exporter)

The blackbox exporter checks the nginx site (docker-practice) from the outside with HTTP probes. Grafana shows an UP/DOWN status panel (probe_success with value mappings) and response time (probe_duration_seconds). The "Website Down" alert fires when probe_success is below 1 for 30 seconds. Tested by stopping the container: Pending at 20:14:20, Firing at 20:14:50, resolved at 20:22:00.
