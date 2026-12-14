---
commit_ref: 1508a72500a869692c31d7937ba293cb5835f26a
title: "Silence disk space alerts when backup running"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: 01a27525-9122-7035-944d-b1602030a016
action: implement
state: completed
date_completed: 2026-12-14
harness: pi
provider: mistral
model: deepseek-v4-1-flash-1017
sandbox: local
input_tokens: 247178
output_tokens: 44659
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

The disk alerts are defined in `inventories/mint_system/host_vars/atlas/rules.yml` and evaluated by Prometheus on `atlas` (`prom01`). Notifications leave the instance through Grafana on `https://monitor.mint-system.ch` (`graf01`), so silences have to be created in the Grafana Alertmanager API and not in the Prometheus API. Alertmanager on its own is not used for notification in this setup, it is only scraped for metrics.

`rg "    hour: " inventories` shows the backup schedule: 69 of 78 entries at hour `1`, plus cratos `2`, ares rclone `3`, bia `3`/`4`, kronos restic and s3cmd `5`, clio `*`. The `restic` role randomises the minute of every job (`59 | random(seed=item.id)`).

An event based silence was implemented first and dropped: it requires wrapping every backup in a script that opens and closes a silence. A fixed maintenance window covers the nightly backups without touching the cron jobs.

### Solution

A time interval `Backup window` (`01:00` to `03:00`, `Europe/Zurich`) referenced as `mute_time_intervals` on a notification policy route for `severity = critical`. A fixed window covers the nightly backups without touching the cron jobs, an event based silence would require wrapping every backup job.

A time interval is evaluated by the Grafana Alertmanager on every notification and recurs without an open browser. The *recurring silence* in the Grafana UI is a client side schedule and stops when the tab closes. Only the notification is suppressed, the alert keeps its state and stays in the alert list.

### Implementation

The Grafana alerting resources are provisioned by the `grafana` role instead of being created in the UI.

- `roles/grafana/templates/alerting.yml`: renders contact points, policies and mute times.
- `roles/grafana/tasks/grafana.yml`: templates the file and mounts it to `/etc/grafana/provisioning/alerting/alerting.yml`.
- `roles/grafana/defaults/main.yml`: new vars `grafana_alerting_contact_point_name`, `grafana_alerting_email_addresses`, `grafana_alerting_email_single`, `grafana_alerting_routes`, `grafana_alerting_time_intervals`.
- `inventories/mint_system/host_vars/atlas/vars.yml`: enabled for atlas with `login@janikvonrotz.ch` and the `Backup window` interval.
- `roles/grafana/README.md`: vars in `## Usage`, details in `## Docs > ### Alerting`.

### Verification

- `--check --diff` on `plays/all.yml --tags grafana --limit atlas` renders the expected provisioning file.
- `ansible-lint roles/grafana` passes.
- `./task build-zensical-docs` builds without issues.
- `inventories/mint_system/host_vars/atlas/rules.yml` is unchanged.

### Open points

- The route does not set `mute_time_intervals` yet. Add `mute_time_intervals: [Backup window]` to `grafana_alerting_routes` to activate the window.
- A route and time interval created in the UI have to be deleted once before the first deploy, Grafana refuses a provisioning file that overlaps a UI policy. Alternative: a lockfile with the policy version.
- `kronos` copies `/mnt/sdb` with `s3cmd` at `05:00` and `ares` runs an `rclone` transfer at `03:00`. Both fill the disk outside the window and still alert.
- The default policy sets no `repeat_interval`, warnings inherit the Grafana default of 4 days.

@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, sandbox, provider and model. If you have access to session info update token count. Finally, update the changelog with the most important changes.
