---
kind: system
---

<img src="/logos/ufw.png" alt="ufw logo" width="100" height="100">

# UFW role

Configures UFW rules.

## Usage

Configure the role.

```yml
ufw_enabled: true # default false
host_ufw_rules_sets:
  custom:
    - rule: allow
      port: "46022"
      proto: tcp
ufw_active_rules: # default: - default
  - bbb_install
  - wireguard
  - k3s
  - custom
```

And include it in your playbook.

```yml
- hosts: ufw
  roles:
  - role: ufw
```

## Docs

### SSH port

The role resets the firewall, so the rule for `ssh_port` is replaced by the port `sshd -T` reports. The play fails if no port is found. Set `ssh_port` to the same value as the `ssh` role to avoid the warning.

### Disable or enable ufw manually

Enable ufw manually.

```bash
ufw enable
```

Disable ufw manually.

```bash
ufw disable
```
