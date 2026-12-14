---
kind: service
---

<img src="/logos/grafana.png" alt="grafana logo" width="100" height="100">

# Grafana role

Deploy Grafana container.

## Usage

Configure the role.

```yml
# https://hub.docker.com/r/grafana/grafana/
grafana_image: grafana/grafana:12.1.4
grafana_hostname: grafana01
grafana_description: Prometheus dashboard # default: Grafana
grafana_data_dir: /usr/share/graf # default: "/usr/share/{{ grafana_hostname }}"
grafana_volume_name: grafana_data01 # default: "{{ grafana_hostname }}"
grafana_admin_user: admin
grafana_admin_password: # default: "{{ vault_grafana_admin_password }}"
grafana_prometheus_hostname: prom01
grafana_server_domain: "monitor.example.com"
grafana_server_root_url: "https://monitor.example.com"

grafana_mail_enabled: "true" # default: "false"
grafana_mail_hostname: mail.example.com:587
grafana_mail_from: grafana@example.com
grafana_mail_from_name: Monitoring # default: Grafana
grafana_mail_username: bot@example.com
grafana_mail_password: "{{ vault_grafana_mail_password }}"

grafana_alerting_contact_point_name: E-Mail # default: E-Mail
grafana_alerting_email_addresses: ops@example.com # default: ''
grafana_alerting_email_single: true # default: true
grafana_alerting_routes: # default: []
  - label: severity
    value: critical
    repeat_interval: 4h
grafana_alerting_time_intervals: # default: []
  - name: Backup window
    timezone: Europe/Zurich
    start_time: "01:00"
    end_time: "03:00"
```

The `grafana_alerting_*` vars render `alerting.yml` and provision contact points, notification policies and time intervals.

And include it in your playbook.

```yml
- hosts: prometheus
  roles:
  - role: grafana
```

## Docs

### Alerting

The role renders `alerting.yml` and mounts it to `/etc/grafana/provisioning/alerting/`. It provisions the contact points, the notification policies and the time intervals from the `grafana_alerting_*` vars configured above.

The contact point is only created when `grafana_alerting_email_addresses` is set. Alert rules are not provisioned, they stay in Prometheus. See [Grafana alerting](https://grafana.com/docs/grafana/latest/alerting/set-up/provision-alerting-resources/file-provisioning/) for the file format.

### Setup Loki Nginx config 

For livetrailing with loki use this nginx config:

```yml
nginx_proxies:
  - src_hostname: monitor.example.com
    dest_hostname: grafana01
    dest_port: 3000
    tls: true
    monitor: /
    options: |
      include /etc/nginx/conf.d/proxies/loki.nginx;
    locations:
      - path: '~ /(api/datasources/proxy/\d+/loki/api/v1/tail)'
        dest_hostname: grafana01
        dest_port: 3000
        options: |
          proxy_set_header Connection $connection_upgrade;
          proxy_set_header Upgrade $http_upgrade;
```

### OAuth-Login with Keycloak

Create a client for your Grafana instance in Keycloak and define these vars:

```yml
grafana_generic_oauth_enabled: "true" # default: "false"
grafana_generic_oauth_name: "Example" # default: "Keycloak"
grafana_generic_oauth_sign_up: "false" # default: "true"
grafana_generic_oauth_client_id: "monitor.example.com"
grafana_generic_oauth_client_secret: "{{ vault_grafana_generic_oauth_client_secret }}"
grafana_generic_oauth_scopes: email # default: openid profile email
grafana_generic_oauth_auth_url: "https://login.example.com/realms/example.com/protocol/openid-connect/auth"
grafana_generic_oauth_token_url: "https://login.example.com/realms/example.com/protocol/openid-connect/token"
grafana_generic_oauth_api_url: "https://login.example.com/realms/example.com/protocol/openid-connect/userinfo"
```

### OAuth-Login with Azure

Create a client for your Grafana instance in Keycloak and define these vars:

```yml
grafana_azuread_enabled: "true" # default: "false"
grafana_azuread_name: Microsoft # default: Azure AD
grafana_azuread_tenant_id: $TENANT_ID
grafana_azuread_sign_up: "false" # default:  "true"
grafana_azuread_auto_login: "true" # default: "false"
grafana_azuread_client_id: $CLIENT_ID
grafana_azuread_client_secret: # default: "{{ vault_grafana_azuread_client_secret }}"
grafana_azuread_scopes: openid # default: openid email profile
```
