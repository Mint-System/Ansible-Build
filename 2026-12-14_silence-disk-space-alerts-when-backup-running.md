---
commit_ref: fd4b1cd8e3b3dec14db06cfaa0399fb7088ba5e5
title: "Silence disk space alerts when backup running"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: 01a27525-9122-7035-944d-b1602030a016
action: implement
state: completed
date_completed: 2026-12-15
harness: pi
provider: mistral
model: deepseek-v4-1-flash-1017
sandbox: local
input_tokens: 452667
output_tokens: 107587
---

# Silence disk space alerts when backup running

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos
- Update the todo list while working on task

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

Have a grafana instance running an would like to setup alert silences when backup cron job is running.

The instance is at <https://monitor.mint-system.ch/>. The alert rules are at `./inventories/mint_system/host_vars/atlas/rules.yml`.

The backup jobs are defined in `./roles/restic/tasks/restic_*.yml`.

Let me know what solution is to setup the alerts silences.

Further, let me know how the contact point can be setup. I want to receive alerts by mail.

## Worklog

### Analysis

Alerts are evaluated by Prometheus on `atlas` (`prom01`) from `inventories/mint_system/host_vars/atlas/rules.yml`. The initial assumption that Grafana sends the notifications was wrong: Prometheus had no `alerting` block, no Alertmanager container was deployed, Grafana had no managed alert rules and its Alertmanager was empty. `CronJobExitCode` had been firing since 2026-12-01 without any delivery.

`rg "    hour: " inventories` shows the backup schedule: 69 of 78 entries at hour `1`, plus cratos `2`, ares rclone `3`, bia `3`/`4`, kronos restic and s3cmd `5`, clio `*`. The `restic` role randomises the minute of every job.

An event based silence was rejected: it requires wrapping every backup job in a script that opens and closes a silence. A fixed maintenance window covers the nightly backups without touching the cron jobs.

### Solution

Alert rules stay in Prometheus. Prometheus posts firing alerts to Alertmanager, which sends them by mail. A time interval `Backup window` (`01:00` to `03:00`, `Europe/Zurich`) referenced as `mute_time_intervals` on a route for `severity = critical` suppresses notifications during backups.

The Grafana alerting provisioning implemented first was reverted, it was dead weight: Grafana only notifies for alerts that Grafana itself evaluates.

A time interval is evaluated by Alertmanager on every notification and recurs without an open browser. Only the notification is suppressed, the alert keeps its state and notifies again after the window when it is still firing.

### Implementation

- `roles/alertmanager/defaults/main.yml`: mail based receiver defaults with `alertmanager_mail_*`, reusing `vault_grafana_mail_password` for SMTP.
- `roles/alertmanager/README.md`: documents the mail vars and the `path_prefix` requirement.
- `roles/grafana/templates/datasource.yml`: adds an Alertmanager datasource and links it with `alertmanagerUid` when `grafana_alertmanager_hostname` is set. `manageAlerts: true` is required, otherwise Grafana excludes the datasource from the alerting UI.
- `roles/grafana/README.md`: documents `grafana_alertmanager_hostname`.
- `roles/prometheus/defaults/main.yml`, `tasks/prometheus.yml` and `README.md`: new `prometheus_web_external_url` applied as `--web.external-url`. Without it Prometheus falls back to the container hostname and the source link in alert mails is unusable.
- `docs/Guides/prometheus-grafana-alertmanager.md`: new guide with mermaid diagrams for the alert flow and routing.
- `inventories/mint_system/host_vars/atlas/vars.yml`: Alertmanager behind `127.0.0.1:9093` without path prefix, route on `severity = critical`, `Backup window` time interval, Grafana alerting vars.

The Grafana alerting provisioning (`templates/alerting.yml`, tasks and vars) was added and fully reverted.

### Verification

- Mail delivery confirmed: a grouped `CronJobExitCode` alert arrived at `login@mint-system.ch`.
- Mute window confirmed empirically: with a test window set to `14:00`-`15:00`, `alerts_received_total` rose 4 to 6 to 8 while `notifications_total{integration="email"}` stayed at 1. Restored to `01:00`-`03:00` afterwards.
- Prometheus `activeAlertmanagers` resolves to `http://alertmanager01:9093/api/v2/alerts`.
- Grafana lists all six rules from `rules.yml` with their state through `/api/prometheus/000000002/api/v1/rules`.
- `prometheus` `--web.external-url` resolves to `https://prometheus.mint-system.ch` and the alertmanager target is still active after the restart.
- `ansible-lint roles/alertmanager roles/grafana roles/prometheus` passes, `./task build-zensical-docs` builds without issues.

### Open points

- `alertmanager_basic_auth_password` reuses `vault_prometheus_basic_auth_password`. A dedicated vault secret would be cleaner, this is currently unused because the public route was removed.
- The "View in Alertmanager" link in the mail points at `http://alertmanager01:9093` and is not reachable from a browser. Alertmanager generates it from `alertmanager_web_external_url`, a custom notification template would be required to replace it.
- `alertmanager_web_external_url` defaults to `https://monitoring.example.com/alertmanager`, which implies a path prefix. Hosts without a path need to override it.
- The alert roles are deployed but the inventory vars are not part of the repo, `inventories/` is gitignored.
- `kronos` copies `/mnt/sdb` with `s3cmd` at `05:00` and `ares` runs an `rclone` transfer at `03:00`. Both fill the disk outside the window and still alert.
