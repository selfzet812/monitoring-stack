# Observability & Monitoring Stack (Prometheus, Grafana, Alertmanager, Loki, Alloy)

Containerized monitoring and logging stack built with Docker Compose. Collects host metrics, per-container resource metrics, external HTTP/HTTPS availability probes, and centralized Docker container logs, with automated Grafana datasource provisioning and Telegram alert routing.

## Architecture

```mermaid
flowchart LR
    subgraph Targets["Monitored Targets"]
        NE["Node Exporter (:9100)<br/>Host CPU / RAM / Disk / Network"]
        CA["cAdvisor (:8080)<br/>Container cgroups metrics"]
        BB["Blackbox Exporter (:9115)<br/>HTTP / HTTPS / TLS probes"]
        DOCKER[("Docker Socket & Containers<br/>stdout / stderr")]
    end

    subgraph Core["Storage & Processing"]
        PROM["Prometheus (:9090)<br/>TSDB + Alert Rules"]
        LOKI["Grafana Loki (:3100)<br/>TSDB v13 Log Storage"]
        ALLOY["Grafana Alloy (:12345)<br/>Log Collector & Pipeline UI"]
    end

    subgraph Presentation["Visualization & Alerting"]
        GRAF["Grafana (:3000)<br/>Provisioned Dashboards & Explore"]
        AM["Alertmanager (:9093)<br/>Grouping, Inhibition & Routing"]
        TG(("Telegram Bot"))
    end

    PROM -- "pull (15s)" --> NE
    PROM -- "pull (15s)" --> CA
    PROM -- "pull /probe" --> BB
    DOCKER --> ALLOY -- "push logs" --> LOKI
    PROM -- "firing alerts" --> AM --> TG
    GRAF -- "PromQL" --> PROM
    GRAF -- "LogQL" --> LOKI
```

### Components & Ports

| Service | Image | Port | Role |
|---|---|---|---|
| `prometheus` | `prom/prometheus:v2.54.1` | `9090` | Metrics scraping, TSDB (`15d` retention), alert rule evaluation |
| `grafana` | `grafana/grafana:11.2.0` | `3000` | Metrics dashboards & Loki log exploration (datasources provisioned as code) |
| `alertmanager` | `prom/alertmanager:v0.27.0` | `9093` | Alert deduplication, grouping, severity inhibition, Telegram delivery |
| `node-exporter` | `quay.io/prometheus/node-exporter:v1.8.2` | `9100` | Host OS hardware and filesystem telemetry (`/proc`, `/sys`, `/`) |
| `cadvisor` | `ghcr.io/google/cadvisor:latest` | `8080` | Per-container CPU, memory, network, and filesystem usage |
| `blackbox-exporter` | `prom/blackbox-exporter:v0.25.0` | `9115` | External synthetic HTTP/HTTPS status, latency, and SSL checks |
| `loki` | `grafana/loki:3.6.5` | `3100` *(internal)* | Label-indexed centralized log storage (`tsdb` schema `v13`) |
| `alloy` | `grafana/alloy:latest` | `12345` | Container log discovery via Docker socket and pipeline graph UI |

## Repository layout

```text
.
├── docker-compose.yml
├── .gitignore
├── .telegram_token.example             # template for Telegram Bot token (actual token is gitignored)
├── prometheus/
│   ├── prometheus.yml                  # scrape jobs, relabeling configs, Alertmanager target
│   └── alert.rules.yml                 # HighCpuUsage, LowDiskSpace, InstanceDown, WebsiteDown
├── blackbox/
│   └── blackbox.yml                    # HTTP 2xx probe module configuration
├── alertmanager/
│   └── alertmanager.yml                # routing tree, inhibition rules, Telegram HTML template
├── grafana/
│   └── provisioning/
│       └── datasources/
│           └── datasources.yml         # auto-provisioned Prometheus & Loki datasources
├── loki/
│   └── loki-config.yml                 # single-node Loki 3 TSDB configuration (7d retention)
└── alloy/
    └── config.alloy                    # Grafana Alloy Docker discovery & Loki forward pipeline
```

## Alert rules

Configured in `prometheus/alert.rules.yml`:
- **`HighCpuUsage`** (`warning`): Host CPU usage `> 80%` sustained for `1m`.
- **`LowDiskSpace`** (`critical`): Free space on root filesystem `/` `< 20%` sustained for `1m`.
- **`InstanceDown`** (`critical`): Scrape target unreachable (`up == 0`) for `30s`.
- **`WebsiteDown`** (`critical`): External HTTP/HTTPS probe failure (`probe_success == 0`) for `30s`.

`Alertmanager` groups notifications by `alertname` and `job`, suppresses `warning` alerts when a `critical` alert is already firing on the same `instance` (`inhibit_rules`), and sends both `FIRING` and `RESOLVED` notifications to Telegram.

## Deployment

1. **Configure Telegram Bot token:**

```bash
cp .telegram_token.example .telegram_token
echo -n "YOUR_BOTFATHER_TOKEN" > .telegram_token
```

2. **Configure your Telegram `chat_id`:**

Send `/start` to your bot in Telegram, retrieve your numeric `chat_id` via `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates`, and update `chat_id` (as an unquoted integer) in `alertmanager/alertmanager.yml`:

```yaml
receivers:
  - name: "telegram-notifications"
    telegram_configs:
      - chat_id: 123456789   # replace with your numeric Telegram chat_id
```

3. **Configure target URL/IP for Blackbox HTTP probe:**

In `prometheus/prometheus.yml` (under `job_name: "blackbox-http"`, which uses the `http_2xx` module from `blackbox/blackbox.yml`), set `targets` to your deployed web application's public IP or domain:

```yaml
  - job_name: "blackbox-http"
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - "https://<YOUR_APP_IP_OR_DOMAIN>"
```

4. **Validate configurations before startup:**

```bash
docker compose config -q

docker run --rm --entrypoint promtool \
  -v "$(pwd)/prometheus:/etc/prometheus:ro" \
  prom/prometheus:v2.54.1 check config /etc/prometheus/prometheus.yml

docker run --rm --entrypoint amtool \
  -v "$(pwd)/alertmanager:/etc/alertmanager:ro" \
  prom/alertmanager:v0.27.0 check-config /etc/alertmanager/alertmanager.yml
```

5. **Start the stack:**

```bash
docker compose up -d
docker compose ps
```

`grafana` and `alloy` wait for `prometheus` (`/-/ready`) and `loki` (`-health`) container healthchecks before starting.

## Validation & Commands Used

### Hot-reload Prometheus config without downtime

```bash
curl -X POST http://localhost:9090/-/reload
```

### Verify endpoints

- Prometheus Targets & Alerts: `http://<HOST_IP>:9090/targets` / `http://<HOST_IP>:9090/alerts`
- Grafana UI: `http://<HOST_IP>:3000` (provisioned datasources: `Prometheus`, `Loki`; dashboards `1860`, `14282`, `7587`, and custom overview)
- Alertmanager UI: `http://<HOST_IP>:9093`
- Grafana Alloy Pipeline Graph: `http://<HOST_IP>:12345/graph`

### Trigger alerts for testing

1. **Service availability alert (`InstanceDown`):**

```bash
docker compose stop cadvisor
# Wait ~40s for FIRING notification in Telegram, then restore:
docker compose start cadvisor
```

2. **High CPU usage alert (`HighCpuUsage`):**

```bash
sudo apt update && sudo apt install -y stress-ng
stress-ng --cpu 0 --timeout 240s --metrics-brief
```

### Teardown

```bash
docker compose down        # stop containers, keep metric/log volumes
docker compose down -v     # stop containers and wipe all stored data
```
