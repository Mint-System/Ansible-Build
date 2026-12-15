# Prometheus, Grafana and Alertmanager

How the monitoring stack collects metrics, displays them and sends alert notifications.

## Overview

Three services share a Docker network and each has one job.

| Service | Role | Container |
|---|---|---|
| Prometheus | Scrapes metrics, evaluates alert rules | `prom01` |
| Alertmanager | Routes firing alerts to a receiver | `alertmanager01` |
| Grafana | Queries Prometheus and renders dashboards | `graf01` |

```mermaid
flowchart LR
  subgraph hosts["Monitored hosts"]
    exp["node-exporter<br/>cadvisor<br/>blackbox"]
  end

  subgraph atlas
    prom["Prometheus<br/>prom01:9090"]
    am["Alertmanager<br/>alertmanager01:9093"]
  end

  graf["Grafana<br/>graf01:3000"]
  mail["SMTP<br/>mail.infomaniak.com:587"]
  user["Browser"]

  exp -- "scrape" --> prom
  prom -- "post firing alerts" --> am
  am -- "email" --> mail
  graf -- "PromQL query" --> prom
  user --> graf
  user -. "alert status" .-> am
```

Prometheus is the only service that evaluates alert rules. Grafana reads the same metrics for dashboards but does not send the notifications, it only displays the alert state it queries from Prometheus.

## Alert flow

A metric crosses four stages before a mail arrives.

```mermaid
sequenceDiagram
  participant P as Prometheus
  participant R as Rule
  participant A as Alertmanager
  participant M as SMTP

  P->>P: scrape every 30s
  P->>R: evaluate expression
  R-->>P: pending
  Note over R: after `for: 5m`
  R-->>P: firing
  P->>A: POST /alertmanager/api/v2/alerts
  A->>A: match route, check mute timings
  alt muted
    A-->>A: suppress notification
  else not muted
    A->>M: send grouped email
  end
```

1. **Scrape** - Prometheus pulls metrics from the exporters on every host.
2. **Evaluate** - each rule expression is compared against the threshold. A match moves the alert to `pending`.
3. **Fire** - once the alert stays true for its `for` duration it becomes `firing`.
4. **Notify** - Prometheus posts the alert to Alertmanager, which matches it against a route and sends the mail.

The alert rules live in `inventories/<inventory>/host_vars/<host>/rules.yml` and are copied to the rules directory of the Prometheus container. Grafana and Alertmanager do not define rules.

!!! note
    The `for` duration delays the notification. A rule with `for: 5m` that flaps for four minutes never notifies.

## Notification routing

Alertmanager decides who is notified. A route matches labels and selects a receiver.

```mermaid
flowchart TD
  alert["Firing alert"] --> root{"Default route<br/>receiver: email"}
  root --> crit{"severity = critical?"}
  crit -- "yes" --> window{"Backup window<br/>01:00-03:00?"}
  crit -- "no" --> send1["Send email"]
  window -- "yes" --> muted["Notification muted"]
  window -- "no" --> send2["Send email"]
```

The default route delivers every alert. A child route for `severity = critical` adds a mute time interval on top, so critical alerts are silenced during the backup window and every other severity notifies without interruption.

### Mute time interval

A backup fills the disk and trips the disk usage alert. Instead of wrapping every backup job in a silence, a fixed window suppresses the notification.

```mermaid
gantt
  title Mute window on a day
  dateFormat HH:mm
  axisFormat %H:%M
  section Notifications
  delivered   :00:00, 01:00
  muted       :01:00, 2h
  delivered   :03:00, 21:00
```

The window is defined once in the Alertmanager config and evaluated on every notification. It recurs daily without any client involved.

A mute time interval only suppresses the notification. The alert keeps its state, stays visible in the Alertmanager UI and in Grafana, and notifies again after the window if it is still firing. A backup that hangs past `03:00` alerts as usual.

!!! warning
    Grafana has its own alerting engine with contact points and mute timings. It only notifies for alerts that Grafana itself evaluates. When the rules live in Prometheus, the Grafana alerting config stays silent and the notification settings belong in Alertmanager.

## Services in the browser

Each service is published through the nginx proxy.

| URL | Service |
|---|---|
| `https://monitor.mint-system.ch` | Grafana |
| `https://monitor.mint-system.ch/alertmanager/` | Alertmanager |
| `https://prometheus.mint-system.ch` | Prometheus |

Alertmanager answers under the `/alertmanager` path prefix. Prometheus has to be told about that prefix, otherwise it posts to `/api/v2/alerts` and receives a `404`:

```yml
prometheus_alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager01:9093
      path_prefix: /alertmanager
```

A missing `path_prefix` is the most common reason for a stack that evaluates alerts but never sends them. The Prometheus log shows `Error sending alert: bad response status 404 Not Found`.

## Deployment

The services are deployed with three roles. Each role README documents its variables.

| Role | Provides | Documentation |
|---|---|---|
| `prometheus` | Metric collection, rules, alertmanager target | [prometheus role](https://github.com/Mint-System/Ansible-Build/blob/main/roles/prometheus/README.md) |
| `alertmanager` | Routing, mute time intervals, mail receiver | [alertmanager role](https://github.com/Mint-System/Ansible-Build/blob/main/roles/alertmanager/README.md) |
| `grafana` | Dashboards and the Prometheus datasource | [grafana role](https://github.com/Mint-System/Ansible-Build/blob/main/roles/grafana/README.md) |

The rules file is read from the host vars directory, so an alert rule is added by editing `rules.yml` and running the `prometheus` role.

```yml
# inventories/<inventory>/host_vars/<host>/rules.yml
groups:
  - name: General Alerting
    rules:
      - alert: ServerDiskUsageHigh
        expr: (100.0 - 100 * (node_filesystem_avail_bytes{fstype=~"ext4|xfs"} / node_filesystem_size_bytes{fstype=~"ext4|xfs"})) > 90
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Disk usage above 90%"
```

Deploy the roles on the host that runs the stack:

```bash
ansible-playbook -i inventories/<inventory> plays/all.yml --tags prometheus,alertmanager,grafana
```

## Verification

Check the chain from the bottom up. A failure at one step makes the following step look broken.

**Prometheus is scraping and the rules load**

```bash
curl -s http://127.0.0.1:9090/api/v1/rules | jq '.data.groups[].rules[] | {name, health, state}'
```

`health` must be `ok`. `unknown` means the expression is invalid. `state` is `inactive`, `pending` or `firing`.

**Prometheus knows the Alertmanager**

```bash
curl -s http://127.0.0.1:9090/api/v1/alertmanagers | jq '.data.activeAlertmanagers'
```

The URL has to include the `/alertmanager` prefix. An empty list means no `alerting` block reached the container.

**Alertmanager receives and sends**

```bash
curl -s http://127.0.0.1:9093/alertmanager/metrics | grep -E 'alerts_received_total|notifications_total\{integration="email"'
```

`alerts_received_total` counts incoming alerts, `notifications_total` counts sent mails. A rising received counter with a flat sent counter means the route or a mute time interval suppressed the alert.

**The mail arrives**

The mail shows the grouped alert with its labels and annotations. A missing mail with a rising `notifications_total` points at the SMTP settings in `alertmanager_config.global`.
