---
kind: service
---

<img src="/logos/prometheus.png" alt="prometheus logo" width="100" height="100">

# Prometheus role

Deploy Prometheus container.

## Usage

Configure the role.

```yml
# https://hub.docker.com/r/prom/prometheus
prometheus_image: prom/prometheus:v2.54.1
prometheus_hostname: prometheus01
prometheus_description: Monitoring # default: Prometheus
prometheus_volume_name: prom_data01 # default: "{{ prometheus_hostname }}"
prometheus_data_dir: /usr/share/prom # default: "/usr/share/{{ prometheus_hostname }}"
prometheus_hosts: # default: groups['all']
  - server1.example.com
  - server2.example.com
  - server3.example.com
prometheus_port: 127.0.0.1:9999 # default: 127.0.0.1:9090
prometheus_retention_time: "90d" # default: "30d"
prometheus_web_external_url: https://prometheus.example.com # default: "https://monitoring.example.com"
prometheus_basic_auth_username: metric # default: prometheus
prometheus_basic_auth_password: # default: "{{ vault_prometheus_basic_auth_password }}"
prometheus_write_endpoint_enabled: true # default: false
prometheus_etc_hosts: # defaults: {}
  "server.example.com": 10.42.5.2

# Scrape config
prometheus_node_exporter_basic_auth_username: node-exporter
prometheus_node_exporter_basic_auth_password: # default: "{{ vault_prometheus_node_exporter_basic_auth_password }}"
prometheus_cadvisor_basic_auth_username: cadvisor
prometheus_cadvisor_basic_auth_password: # default: "{{ vault_prometheus_cadvisor_basic_auth_password }}"
prometheus_nextcloud_exporter_basic_auth_username: nextcloud-exporter
prometheus_nextcloud_exporter_basic_auth_password: # default: "{{ vault_prometheus_nextcloud_exporter_basic_auth_password }}"
prometheus_bigbluebutton_exporter_basic_auth_username: bigbluebutton-exporter
prometheus_bigbluebutton_exporter_basic_auth_password: # default: "{{ vault_prometheus_bigbluebutton_exporter_basic_auth_password }}"
prometheus_postgres_exporter_basic_auth_username: postgres-exporter
prometheus_postgres_exporter_basic_auth_password: # default: "{{ vault_prometheus_postgres_exporter_basic_auth_password }}"
prometheus_restic_exporter_basic_auth_username: restic-exporter
prometheus_restic_exporter_basic_auth_password: # default: "{{ vault_prometheus_restic_server_basic_auth_password }}"
prometheus_mysqld_exporter_basic_auth_username: mysqld-exporter
prometheus_mysqld_exporter_basic_auth_password: # default: "{{ vault_prometheus_mysqld_exporter_basic_auth_password }}"
prometheus_odoo_exporter_basic_auth_username: odoo-exporter
prometheus_odoo_exporter_basic_auth_password: # default: "{{ vault_prometheus_odoo_exporter_basic_auth_password }}"
prometheus_n8n_exporter_basic_auth_username: n8n-exporter
prometheus_n8n_exporter_basic_auth_password: # default: "{{ vault_prometheus_n8n_exporter_basic_auth_password }}"
prometheus_uptime_kuma_exporter_basic_auth_username: uptime-kuma-exporter
prometheus_uptime_kuma_exporter_basic_auth_password: # default: "{{ vault_prometheus_uptime_kuma_exporter_basic_auth_password }}"
prometheus_meilisearch_exporter_api_key: "{{ vault_prometheus_meilisearch_exporter_api_key }}"
```

Ensure the targets nginx proxy includes the exporter config:

```yml
nginx_proxies:
  - src_hostname: server.example.com
    tls: true
    monitor: /
    exporter: node,cadvsior,nextcloud,bigbluebutton,postgres,restic,mysqld,odoo,n8n
    options: |
      include /etc/nginx/conf.d/proxies/node-exporter.nginx;
      include /etc/nginx/conf.d/proxies/cadvisor.nginx;
      include /etc/nginx/conf.d/proxies/nextcloud-exporter.nginx;
      include /etc/nginx/conf.d/proxies/bigbluebutton-exporter.nginx;
      include /etc/nginx/conf.d/proxies/postgres-exporter.nginx;
      include /etc/nginx/conf.d/proxies/restic-exporter.nginx;
      include /etc/nginx/conf.d/proxies/mysqld-exporter.nginx;
      include /etc/nginx/conf.d/proxies/odoo-exporter.nginx;
      include /etc/nginx/conf.d/proxies/n8n-exporter.nginx;
```

And include it in your playbook.

```yml
- hosts: prometheus
  roles:
  - role: prometheus
```

### Agent mode

Deploy Prometheus in agent mode to scrape local exporters and forward metrics without nginx:

```yml
prometheus_image: prom/prometheus:v2.54.1
prometheus_hostname: prom01
prometheus_agent_enabled: true # default: false
prometheus_agent_write_endpoint: https://prometheus.example.com/api/v1/write
node_exporter_hostname: node01
cadvisor_hostname: cadvisor01
```

The agent scrapes `node_exporter_hostname:9100` and `cadvisor_hostname:8080` over the Docker network. Both jobs set `instance` to `ansible_host` and the external `agent` label to `inventory_hostname`. Remote write credentials default to `prometheus_basic_auth_username` and `prometheus_basic_auth_password`; override them with `prometheus_agent_write_basic_auth_username` and `prometheus_agent_write_basic_auth_password` if needed.

## Docs

### Predefined scrape configs

The `prometheus.yml` template contains predefined srcape jobs that lookup proxy configurations of `prometheus_hosts` in the Ansible inventory.

* **prometheus**: Target is `localhost:9090`.
* **loki**: Target is `loki_hostname`.
* **node-exporter https**: Targets are `nginx_proxies` with exporter `node`.
* **cadvisor https**: Targets are `nginx_proxies` with exporter `cadvisor`.
* **nextcloud https**: Targets are `nginx_proxies` with exporter `nextcloud`.
* **bigbluebutton http**: Targets are `nginx_proxies` with exporter `bigbluebutton`.
* **postgres https**:Targets are `nginx_proxies` with exporter `postgres`.
* **restic https**: Targets are `nginx_proxies` with exporter `restic`.
* **mysqld https**: Targets are `nginx_proxies` with exporter `mysqld`.
* **odoo https**: Targets are `nginx_proxies` with exporter `odoo`.
* **n8n https**: Targets are `nginx_proxies` with exporter `n8n`.
* **uptime-kuma https**: Targets are `nginx_proxies` with exporter `uptime-kuma`.
* **meilisearch https**: Targets are `nginx_proxies` with exporter `meilisearch`.
* **blackbox**: Targets are `nginx_proxies` with option `monitor` set to `true`.

### Nginx config

Setup this Nginx configuration for the `prom01` host:

```yaml
nginx_proxies:
  - src_hostname: prometheus.example.com
    tls: true
    monitor: false
    options: |
      include /etc/nginx/conf.d/proxies/prometheus.nginx;
      include /etc/nginx/conf.d/proxies/prometheus-write-endpoint.nginx;
```

### Custom scrapers

Set the `prometheus_custom_scrapers` variable with your job definition:

```yml
prometheus_custom_scrapers: |
  - job_name: n8n business metrics https
    metrics_path: "/webhook/metrics"
    scrape_interval: 60s
    honor_labels: true
    scheme: https
    basic_auth:
      username: {{ prometheus_n8n_business_metrics_username }}
      password: {{ prometheus_n8n_business_metrics_password }}
    static_configs:
      - targets: ['n8n.example.com']
```

### Deploy Prometheus container

Select multiple inventories when deploying.

```bash
task play -i inventories/mint_system plays/setup.yml -l prometheus -t prometheus
```

### Clear Prometheus data

Remove container and volume.

```bash
docker rm -f prom01
docker volume rm prom01
```

Then redeploy.

### Remove timeseries metrics

Use the prometheus web api to delete a time series.

```bash
curl -X POST -g 'http://prom01:9090/api/v1/admin/tsdb/delete_series?match[]={instance="https://n8n.example.com/"}'
```

Then restart the container.

### List targets

Filter the targets by job:

```bash
JOB="mysqld https"
curl -s http://localhost:9090/api/v1/targets | jq ".data.activeTargets[] | select(.labels.job == \"$JOB\") | {instance, health, scrapeUrl, lastError}"
```
