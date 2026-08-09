# Grafana Observability Stack — Setup Report

**Host:** lynx-LOQ-15IRX9 (Lenovo LOQ 15IRX9, Ubuntu 26 )

**Goal:** Local + cloud-shipped monitoring stack — system metrics, logs, dashboards, and a failed-login alert.

---

## 1. Architecture Overview

| Component | Role | Install method | Persistence |
|---|---|---|---|
| [Grafana OSS](https://grafana.com/oss/grafana/) | Dashboards / alerting UI | apt package | systemd service |
| [Grafana Alloy](https://grafana.com/oss/alloy/) | Metrics + log collection agent, ships to Grafana Cloud and local backends | apt package | systemd service |
| [Prometheus](https://prometheus.io/) | Local metrics storage + scrape of `node_exporter` | manual binary | foreground process see [7](#7-known-issues--open-items) |
| [Loki](https://grafana.com/oss/loki/) | Local log storage | manual binary | foreground process see [7](#7-known-issues--open-items) |

Data flow: Alloy collects host metrics (via its embedded `unix` exporter) and journal logs, forwards metrics to **both** Grafana Cloud and local Prometheus (via remote_write), and logs to **both** Grafana Cloud Loki and local Loki. A separate standalone Prometheus also directly scrapes `node_exporter` on `:9100` into its own local TSDB.

---

## 2. Grafana OSS Installation

```bash
sudo apt-get install -y apt-transport-https wget gnupg

sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
sudo chmod 644 /etc/apt/keyrings/grafana.asc

echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com beta main" | sudo tee -a /etc/apt/sources.list.d/grafana.list

sudo apt-get update
sudo apt-get install grafana
```

Enabled and started as a systemd service (`grafana-server`).

---

## 3. Grafana Alloy — Installation & Configuration

### Install
```bash
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
sudo chmod 644 /etc/apt/keyrings/grafana.asc
echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list

sudo apt-get update
sudo apt-get install alloy
systemctl start alloy
```

### Configuration (`/etc/alloy/config.alloy`)
Configured to:
- Self-monitor Alloy's own metrics (`prometheus.exporter.self`)
- Collect host metrics via an embedded `prometheus.exporter.unix` (node-exporter-equivalent), with `ipvs`, `btrfs`, `infiniband`, `xfs`, `zfs` collectors disabled and virtual/container filesystems and interfaces excluded
- Scrape journal logs (`loki.source.journal`) and flat log files under `/var/log/{syslog,messages,*.log}` (`loki.source.file`)
- Fan out both metrics and logs to **two destinations each**: Grafana Cloud and a local instance

```river
prometheus.exporter.self "alloy_check" { }

discovery.relabel "alloy_check" {
  targets = prometheus.exporter.self.alloy_check.targets
  rule { target_label = "instance"; replacement = constants.hostname }
  rule { target_label = "alloy_hostname"; replacement = constants.hostname }
  rule { target_label = "job"; replacement = "integrations/alloy-check" }
}

prometheus.scrape "alloy_check" {
  targets    = discovery.relabel.alloy_check.output
  forward_to = [prometheus.relabel.alloy_check.receiver]
  scrape_interval = "60s"
}

prometheus.relabel "alloy_check" {
  forward_to = [prometheus.remote_write.metrics_service.receiver]
  rule {
    source_labels = ["__name__"]
    regex = "(prometheus_target_sync_length_seconds_sum|prometheus_target_scrapes_.*|prometheus_target_interval.*|prometheus_sd_discovered_targets|alloy_build.*|prometheus_remote_write_wal_samples_appended_total|process_start_time_seconds)"
    action = "keep"
  }
}

prometheus.remote_write "metrics_service" {
  endpoint {
    url = "https://prometheus-prod-43-prod-ap-south-1.grafana.net/api/prom/push"
    basic_auth {
      username = "XXXX"  # - "username from grafana cloud"
      password = "XXXX"  # - "passwd from cloud "
    }
  }
}

loki.write "grafana_cloud_loki" {
  endpoint {
    url = "https://logs-prod-028.grafana.net/loki/api/v1/push"
    basic_auth {
      username = "XXXX"  # - "username from grafana cloud"
      password = "XXXX"  # - "passwd from cloud "
    }
  }
}

discovery.relabel "integrations_node_exporter" {
  targets = prometheus.exporter.unix.integrations_node_exporter.targets
  rule { target_label = "instance"; replacement = constants.hostname }
  rule { target_label = "job"; replacement = "integrations/node_exporter" }
}

prometheus.exporter.unix "integrations_node_exporter" {
  disable_collectors = ["ipvs", "btrfs", "infiniband", "xfs", "zfs"]
  filesystem {
    fs_types_exclude     = "^(autofs|binfmt_misc|bpf|cgroup2?|configfs|debugfs|devpts|devtmpfs|tmpfs|fusectl|hugetlbfs|iso9660|mqueue|nsfs|overlay|proc|procfs|pstore|rpc_pipefs|securityfs|selinuxfs|squashfs|sysfs|tracefs)$"
    mount_points_exclude = "^/(dev|proc|run/credentials/.+|sys|var/lib/docker/.+)($|/)"
    mount_timeout        = "5s"
  }
  netclass { ignored_devices = "^(veth.*|cali.*|[a-f0-9]{15})$" }
  netdev   { device_exclude   = "^(veth.*|cali.*|[a-f0-9]{15})$" }
}

prometheus.scrape "integrations_node_exporter" {
  targets    = discovery.relabel.integrations_node_exporter.output
  forward_to = [prometheus.relabel.integrations_node_exporter.receiver]
}

prometheus.relabel "integrations_node_exporter" {
  forward_to = [prometheus.remote_write.metrics_service.receiver, prometheus.remote_write.local.receiver]
  rule { source_labels = ["__name__"]; regex = "node_scrape_collector_.+"; action = "drop" }
}

loki.source.journal "logs_integrations_integrations_node_exporter_journal_scrape" {
  max_age       = "24h0m0s"
  relabel_rules = discovery.relabel.logs_integrations_integrations_node_exporter_journal_scrape.rules
  forward_to    = [loki.write.grafana_cloud_loki.receiver, loki.write.local.receiver]
}

local.file_match "logs_integrations_integrations_node_exporter_direct_scrape" {
  path_targets = [{
    __address__ = "localhost",
    __path__    = "/var/log/{syslog,messages,*.log}",
    instance    = constants.hostname,
    job         = "integrations/node_exporter",
  }]
}

discovery.relabel "logs_integrations_integrations_node_exporter_journal_scrape" {
  targets = []
  rule { source_labels = ["__journal__systemd_unit"]; target_label = "unit" }
  rule { source_labels = ["__journal__boot_id"]; target_label = "boot_id" }
  rule { source_labels = ["__journal__transport"]; target_label = "transport" }
  rule { source_labels = ["__journal_priority_keyword"]; target_label = "level" }
}

loki.source.file "logs_integrations_integrations_node_exporter_direct_scrape" {
  targets    = local.file_match.logs_integrations_integrations_node_exporter_direct_scrape.targets
  forward_to = [loki.write.grafana_cloud_loki.receiver, loki.write.local.receiver]
}

loki.write "local" {
  endpoint { url = "http://localhost:3100/loki/api/v1/push" }
}

prometheus.remote_write "local" {
  endpoint { url = "http://localhost:9090/api/v1/write" }
}
```

---

## 4. Loki — Installation & Configuration

### Install
```bash
wget https://github.com/grafana/loki/releases/download/v3.7.3/loki-linux-amd64.zip
unzip loki-linux-amd64.zip
wget https://raw.githubusercontent.com/grafana/loki/main/cmd/loki/loki-local-config.yaml
```

### Config (`loki-local-config.yaml`)
Filesystem-backed, single-node, TSDB index, storage under `/tmp/loki`.

```yaml
auth_enabled: false

server:
  http_listen_port: 3100
  grpc_listen_port: 9096
  log_level: debug
  grpc_server_max_concurrent_streams: 1000

common:
  instance_addr: 127.0.0.1
  path_prefix: /tmp/loki
  storage:
    filesystem:
      chunks_directory: /tmp/loki/chunks
      rules_directory: /tmp/loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

query_range:
  results_cache:
    cache:
      embedded_cache:
        enabled: true
        max_size_mb: 100

limits_config:
  metric_aggregation_enabled: true
  enable_multi_variant_queries: true

schema_config:
  configs:
    - from: 2020-10-24
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h

pattern_ingester:
  enabled: true
  metric_aggregation:
    loki_address: localhost:3100

ruler:
  alertmanager_url: http://localhost:9093

frontend:
  encoding: protobuf
```

### Run
```bash
./loki-linux-amd64 -config.file=loki-local-config.yaml
```
Listens on `:3100` for the Loki push API, matching Alloy's `loki.write "local"` target.

---

## 5. Prometheus — Installation & Configuration

### Install
```bash
wget https://github.com/prometheus/prometheus/releases/download/v3.13.1/prometheus-3.13.1.linux-amd64.tar.gz
tar xvf prometheus-3.13.1.linux-amd64.tar.gz
```

### Config (`prometheus.yml`)
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          # - alertmanager:9093

rule_files:
  # - "first_rules.yml"

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
        labels:
          app: "prometheus"

  - job_name: "node"
    static_configs:
      - targets: ["localhost:9100"]
        labels:
          instance: "lynx-LOQ-15IRX9"
```

### Run
```bash
./prometheus --config.file=prometheus.yml --web.enable-remote-write-receiver
```
The `--web.enable-remote-write-receiver` flag is required for Alloy's `prometheus.remote_write "local"` pushes to `:9090/api/v1/write` to succeed — Prometheus rejects remote-write requests with a 404 without it, even though older migration notes implied it'd be default-on in 3.x.

---

## 6. Grafana Data Sources, Dashboards, Alerts

### 6.1 Adding data sources

1. Open Grafana — `http://localhost:3000` — and log in.
2. Left nav → **Connections → Data sources** (older Grafana: gear icon → **Configuration → Data sources**).
3. Click **Add data source** → select **Prometheus**.
4. Set **URL** to `http://localhost:9090`. No auth needed for a local instance.
5. Click **Save & test** — expect *"Successfully queried the Prometheus API"*.
6. Click **Add data source** again → select **Loki**.
7. Set **URL** to `http://localhost:3100`.
8. Click **Save & test** — expect a success message.

### 6.2 Importing "Node Exporter Full" dashboard (ID 1860)

1. Left nav → **Dashboards** → **New** → **Import** (or the **+** icon → **Import**).
2. Under *"Import via grafana.com"*, enter dashboard ID **1860** and click **Load**.
   (This is Grafana's most-downloaded node_exporter dashboard, published at `grafana.com/grafana/dashboards/1860`.)
3. Optionally rename it and pick a target folder.
4. In the data source dropdown at the bottom (labelled **Prometheus**), select the Prometheus data source added in [6.1](#61-adding-data-sources).
5. Click **Import**.
6. On the rendered dashboard, check the `job` / `node` template-variable dropdowns at the top — they need to match whichever job label your node metrics actually carry (`integrations/node_exporter` from Alloy's embedded exporter, or `node` from the standalone Prometheus scrape on `:9100` — see §7 on the duplication between the two).

### 6.3 Alert: failed login attempts from `/var/log/auth.log`

This alert reads `/var/log/auth.log` through Loki (already shipped there by Alloy's `local.file_match`, since its glob `/var/log/{syslog,messages,*.log}` matches any `*.log` file, `auth.log` included — no Alloy config change needed, but Alloy's process needs read access to that file, typically via the `adm` group or running as root).

1. Left nav → **Alerting → Alert rules → + New alert rule**.
2. Name it, e.g. `Failed login attempts`.
3. **Query A** — data source **Loki**, query:
   ```logql
   count_over_time({filename="/var/log/auth.log"} |= "fail" [5m])
   ```
   This counts log lines in the trailing 5-minute window that contain the string `fail` (matches `Failed password`, `authentication failure`, etc.).
4. Add expression **B — Threshold** on **A**: *"IS ABOVE"* a chosen count, e.g. `3`.
5. Set **Evaluation behavior**: pick/create a folder and evaluation group, set **Evaluate every** (e.g. `1m`) and a **Pending period** (e.g. `0s` for immediate firing, or a few minutes to avoid noise on a single blip).
6. Add **Labels** (e.g. `severity=warning`) and **Annotations** (summary/description referencing `{{ $values.A }}`).
7. Choose or create a **Contact point** for notifications.
8. **Save rule and exit**.

### 6.4 Viewing and Querying Logs

Logs collected by Grafana Alloy are shipped to Loki and can be queried using LogQL. Grafana provides a dedicated interface for ad-hoc log querying and troubleshooting.

**How to Access the Log View:**
1. In the Grafana left-hand navigation menu, click on **Explore** (the compass icon).
2. In the top-left dropdown menu, select your **Loki** data source.
3. Enter a LogQL query in the code box and click **Run query** (or `Shift + Enter`) to view the log streams.

**Understanding Auto-Generated Labels:**
You do not need to manually define identifiers when querying; Alloy automatically tags your logs based on your configuration file before shipping them to Loki:
* `instance="lynx-LOQ-15IRX9"`: Alloy dynamically fetches the operating system's hostname and applies it to all telemetry.
* `job="integrations/node_exporter"`: Alloy's `local.file_match` block is configured to group standard Linux host logs (like `/var/log/auth.log` or `syslog`) under this default integration name.

**Example Queries:**
* **View all logs for this host:**
  `{instance="lynx-LOQ-15IRX9"}`
* **Filter for errors within the host logs:**
  `{instance="lynx-LOQ-15IRX9"} |= "error"`
* **View systemd logs for a specific service (e.g., SSH):**
  `{unit="ssh.service"}`
* **Count log lines per unit over time (Metric Aggregation):**
  `sum by (unit) (rate({instance="lynx-LOQ-15IRX9"}[5m]))`

---

## 7. Known Issues / Open Items

| Issue | Status |
|---|---|
| Local Prometheus rejecting Alloy's remote_write (404) | **Fixed** — added `--web.enable-remote-write-receiver` |
| Possible duplicate node metrics: Alloy's embedded unix exporter (`job=integrations/node_exporter`) vs. standalone `node_exporter` scraped on `:9100` (`job=node`) | Open — confirm whether a separate `node_exporter` binary is actually running on `:9100`, and decide if both paths are needed |
| Loki and Prometheus run as foreground binaries, not systemd services | Open — won't survive reboot/terminal close; alert evaluation stops silently |
| Loki storage under `/tmp/loki` | Open — risk of data loss on reboot depending on tmpfiles cleanup policy; consider moving to `/var/lib/loki` |
