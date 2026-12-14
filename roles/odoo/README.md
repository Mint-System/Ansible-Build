---
kind: application
---

<img src="/logos/odoo.png" alt="odoo logo" width="100" height="100">

# Odoo role

Deploy Odoo Docker container.

## Usage

Configure the role.

```yml
# https://hub.docker.com/r/mintsystem/odoo/
odoo_revision: "18.0"
odoo_image: mintsystem/odoo:18.0
odoo_build_image: true # default: false
odoo_build_dockerfile: | # default: ""
  RUN pip install prometheus-client
odoo_hostname: odoo01
odoo_timezone: Europe/Paris # default: Europe/Zurich
odoo_description: Odoo 16 # default: Odoo
odoo_state: stopped # default: started
odoo_ports: # default: []
 - "127.0.0.1:8069:8069"
odoo_data_dir: "/mnt/sdb/data/{{ odoo_hostname }}" # default: "/usr/share/{{ odoo_hostname }}"
odoo_volume_name: odoo_data01 # default: "{{ odoo_hostname}}"
odoo_postgres_hostname: postgres01
odoo_postgres_user: odoo # default: {{ postgres_user }}"
odoo_postgres_password: # default: "{{ vault_postgres_password }}"
odoo_master_password: # default: "{{ vault_odoo_master_password | default('') }}"
odoo_addons_git_repos: https://github.com/OCA/partner-contact.git#18.0
odoo_dbfilter: .* # default: "^%d$"
odoo_list_db: "true" # default: "false"
odoo_proxy_mode: "false" # default: "true"
odoo_log_level: debug # default: info
odoo_python_install: prometheus_client
odoo_server_wide_modules: dbfilter_from_header
odoo_workers: 0 # default: 5
odoo_conf_limit_request: 4096 # default: 8192
odoo_conf_limit_time_cpu: 300 # default: 600
odoo_conf_limit_time_real: 600 # default: 1200
odoo_etc_hosts: # defaults: {}
  "odoo.example.com": 10.42.5.2
odoo_backup_set: # See restic_backup_set var in role restic
odoo_force_pull: true # default: false
odoo_recreate: true # default: false
```

And include it in your playbook.

```yml
- hosts: odoo
  roles:
  - role: odoo
```

The following tags are available:

- odoo
- odoo_backup

## Docs

### Run multiple containers

When defining a configmap the role will start multiple containers.

```yaml
odoo_configmap: # default: - hostname: {{ odoo_hostname }}-main
  - hostname: odoo01-main
    dbfilter: odoo
    ports:
     - "127.0.0.1:8069:8069"
     - "127.0.0.1:8072:8072"
  - hostname: odoo01-staging
    dbfilter: staging
    ports:
     - "127.0.0.1:8068:8069"
     - "127.0.0.1:8071:8072"
```

### Deploy selected configmap

Run `ansible-playbook` with extra variables and set the `configmap_filter` (config map name) with the hostname of the config map.

```bash
task play -i inventories/mint_system plays/odoo.yml -t odoo -e "configmap_filter=odoo01-staging"
```

### Force pull and recreate

Docker does not update an image tag that exists locally and only recreates a container on config changes. Set both flags to update a mutable tag.

```bash
task play -i inventories/mint_system plays/odoo.yml -t odoo -e "odoo_force_pull=true" -e "odoo_recreate=true"
```

Omit `odoo_force_pull` for a custom image built by the role (`odoo_build_image`).

### Nginx config

Setup this Nginx configuration for the `odoo01` host:

```yaml
nginx_proxies:
  - src_hostname: odoo.example.com
    dest_hostname: odoo01
    dest_port: 8069
    exporter: odoo
    options: |
      include /etc/nginx/conf.d/proxy-params.conf;
      include /etc/nginx/conf.d/proxies/odoo-exporter.nginx;
    locations:
      - path: /websocket
        dest_hostname: odoo01
        dest_port: 8072
        options: |
          include /etc/nginx/conf.d/proxy-params.conf;
          proxy_set_header Upgrade $http_upgrade;
          proxy_set_header Connection $connection_upgrade;
      - path: /website/info
        options: |
          deny all;
```

## Nginx CORS config

Add this config to the proxy `options` to enable API access from other domains: 

```
      if ($request_method = OPTIONS) {
        add_header Access-Control-Allow-Origin "$http_origin";
        add_header Access-Control-Allow-Credentials true;
        add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS";
        add_header Access-Control-Allow-Headers "Accept,Authorization,Cache-Control,Content-Type,DNT,If-Modified-Since,Keep-Alive,Origin,User-Agent,X-Requested-With";
        add_header Access-Control-Max-Age 1728000;
        add_header Content-Type "text/plain charset=UTF-8";
        add_header Content-Length 0;
        return 204;
      }
      add_header 'Access-Control-Allow-Origin' "$http_origin";
      add_header 'Access-Control-Allow-Credentials' 'true';
      add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, OPTIONS';
      add_header 'Access-Control-Allow-Headers' 'Accept,Authorization,Cache-Control,Content-Type,DNT,If-Modified-Since,Keep-Alive,Origin,User-Agent,X-Requested-With,X-API-Key';
```

### Calculate workers

The amount of workers to be set depends the amount CPUs available on the host.

Get the amount of CPUs on all hosts:

```bash
ansible -i inventories/mint_system all -m shell -a "grep -c ^processor /proc/cpuinfo"
```

Odoo's official formula is: workers = (CPUs × 2) + 1

In case of 4 CPUs it is 9 workers.
