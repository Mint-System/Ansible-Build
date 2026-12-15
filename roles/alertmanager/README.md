---
kind: service
---

<img src="/logos/alertmanager.png" alt="alertmanager logo" width="100" height="100">



Deploy Alertmanager container.

## Usage

Configure the role.

```yml
alertmanager_image: prom/alertmanager:v0.27.0
alertmanager_hostname: alertmanager01
alertmanager_description: Alertmanager
alertmanager_web_external_url: https://monitoring.example.com/alertmanager
alertmanager_basic_auth_username: alertmanager
alertmanager_basic_auth_password: # default: "{{ vault_alertmanager_basic_auth_password }}"
alertmanager_nginx_data_dir: /usr/share/nginx/proxies # default: "{{ nginx_data_dir }}/proxies"
alertmanager_mail_hostname: mail.example.com:587
alertmanager_mail_from: alertmanager@example.com
alertmanager_mail_username: bot@example.com
alertmanager_mail_password: "{{ vault_grafana_mail_password }}"
alertmanager_mail_to: ops@example.com
alertmanager_config:
  route:
    group_by: ['alertname']
    group_wait: 30s
    group_interval: 5m
    repeat_interval: 1h
    receiver: 'web.hook'
  receivers:
    - name: 'web.hook'
      webhook_configs:
        - url: 'http://127.0.0.1:5001/'
  inhibit_rules:
    - source_match:
        severity: 'critical'
      target_match:
        severity: 'warning'
      equal: ['alertname', 'dev', 'instance']
```

And include it in your playbook.

```yml
- hosts: alertmanager
  roles:
  - role: alertmanager
```

Point Prometheus at the instance. The `path_prefix` is required when `alertmanager_web_external_url` contains a path, otherwise the notifications fail with `404 Not Found`.

```yml
prometheus_alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager01:9093
      path_prefix: /alertmanager
```

## Docs

### Alertmanager config

Alertmanager is configured using the `alertmanager_config` variable. It accepts a alertmanager configuration as described [here](https://prometheus.io/docs/alerting/latest/configuration/)

The defaults send the alerts by mail. Override `alertmanager_config` to change the receiver.

### Mute notifications during backups

A backup fills the disk and triggers the disk usage alert. Silence the notification for a fixed window instead of wrapping the backup jobs.

```yml
alertmanager_config:
  route:
    receiver: email
    routes:
      - matchers: ['severity = "critical"']
        receiver: email
        mute_time_intervals: [Backup window]
  time_intervals:
    - name: Backup window
      time_intervals:
        - location: Europe/Zurich
          times:
            - start_time: "01:00"
              end_time: "03:00"
```

The mute timing is evaluated on every notification and recurs daily. The alert keeps its state, only the notification is suppressed.

### Nginx config

Ensure the nginx proxy includes the exporter config:

```yml
nginx_proxies:
  - src_hostname: server.example.com
    tls: true
    monitor: /
    exporter: node,cadvsior,nextcloud,bigbluebutton,postgres,restic,mysqld,odoo,alertmanager
    options: |
      include /etc/nginx/conf.d/proxies/node-exporter.nginx;
      include /etc/nginx/conf.d/proxies/cadvisor.nginx;
      include /etc/nginx/conf.d/proxies/nextcloud-exporter.nginx;
      include /etc/nginx/conf.d/proxies/bigbluebutton-exporter.nginx;
      include /etc/nginx/conf.d/proxies/postgres-exporter.nginx;
      include /etc/nginx/conf.d/proxies/mysqld-exporter.nginx;
      include /etc/nginx/conf.d/proxies/odoo-exporter.nginx;
      include /etc/nginx/conf.d/proxies/alertmanager.nginx;
```
