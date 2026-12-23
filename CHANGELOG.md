# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Updated the `nginx` image from `nginx:1.31.3-alpine` to `nginx:1.31.9-alpine`. Versions `1.9.5` through `1.31.8` are affected by [nginx2root](https://nginx2root.com/) (CVE-2026-123007, CVE-2026-123634, CVE-2026-123633, CVE-2026-121810, CVE-2026-113425).

### Removed

- Removed `snap_packages` from `packages` role.
- Removed `grafana-backup` script from `grafana` role.
- Removed Ansible Galaxy support: deleted `galaxy.yml` and `.env.template`, dropped the `build-galaxy` and `publish-galaxy` commands from `task`, and removed the `[galaxy]` config from `ansible.cfg` and `ansible.cfg.template`. `bin/visualize-dependencies` now reads only the role `kind` key instead of the `galaxy_info.kind` fallback. This collection can no longer be published to Ansible Galaxy.

### Added

- New `gitea_runner` role that deploys the `gitea/runner` container and registers it on a Gitea instance with `gitea_runner_url` and `gitea_runner_registration_token`. Jobs run in containers of the host Docker daemon, the runner is configured with `gitea_runner_labels` and `gitea_runner_capacity`, and the registration is kept in the `gitea_runner_volume_name` volume.
- Deployed `gitea_runner` as `runner02` on `eos` with the `ubuntu-latest` label for `git.aersolution.com`.
- New `taskfile_build` role that deploys the `mintsystem/taskfile.build` container to clone, build and serve a git repo. Supports deploy keys (`taskfile_build_ssh_public_key`, `taskfile_build_ssh_private_key`), a sops age key (`taskfile_build_sops_age_key`), Taskfile commands, a container command override and cron jobs running `docker exec` in the container.
- `taskfile_build` role options `taskfile_build_etc_hosts` for extra `/etc/hosts` entries and `taskfile_build_extra_env` for additional container env vars.
- `taskfile_build_cron_jobs` supports `chdir` to set the working directory of the `docker exec` call.
- New `odoo_repos` scripts `odoo-repos-list`, `odoo-repos-clone` and `odoo-repos-pull` including an install script and role tasks.
- New "Guides" documentation section with `Guides.md` overview, "Deploy Odoo module repo" guide and relocated "Upgrade Odoo" guide.
- Do a port knocking in `certbot_check.yml` task.
- `alertmanager` role sends alerts by mail per default (`alertmanager_mail_*`) instead of to an unused webhook receiver.
- `grafana` role links the Prometheus datasource with the Alertmanager when `grafana_alertmanager_hostname` is set, so Prometheus alert rules are listed in the Grafana alerting UI.
- `prometheus` role sets `--web.external-url` from `prometheus_web_external_url`, fixing source links in alert mails pointing at the container hostname.
- Guide "Prometheus, Grafana and Alertmanager" explaining the alert flow, notification routing and verification.
- Command `run` to execute Ansible commands.
- New role "Open WebUI" created using `postgres` role as template.
- New scripts for writing Docker metrics.
- Completion section added to `scripts.md` for Docker Odoo.
- `list-hosts` command now displays hosting provider information in output table.
- New `upgrade-odoo` command for managing Odoo version upgrades between environments.
- Documentation for Odoo upgrade process in `upgrade-odoo.md`.
- Documentation link "Upgrade Odoo" added to navigation menu.
- Dotenv management commands: `copy-dotenv`, `create-dotenv`, `edit-dotenv`, `list-dotenv`, `load-dotenv`, `remove-dotenv`, `rename-dotenv`, `restore-dotenv-files`, `show-dotenv`.

### Changed

- Updated the Gitea instance on `eos` from `gitea/gitea:1.22.1` to `gitea/gitea:28.5.0` and aligned the `gitea` role README example with the new release line.
- `odoo` role supports the extra vars `odoo_force_pull` and `odoo_recreate` (both default `false`) to pull the image again and recreate the container, so a mutable image tag is actually updated on deploy.
- `odoo` role passes the container env vars `MAX_CRON_THREADS`, `DB_MAXCONN`, `LIMIT_MEMORY_SOFT`, `LIMIT_MEMORY_HARD`, `LIMIT_MEMORY_SOFT_GEVENT` and `LIMIT_MEMORY_HARD_GEVENT`, configurable via `odoo_conf_max_cron_threads`, `odoo_conf_db_maxconn` and `odoo_conf_limit_memory_*`. Defaults are 2 cron threads, `db_maxconn` 64, gevent limits `False` and 768 MB soft / 1 GiB hard per worker. The 2 GiB / 2.5 GiB image defaults were replaced because they exceed the RAM of a small host, so Odoo never recycled a worker and the kernel OOM killer killed a random process instead. 768 MB leaves ~3x headroom over the measured 165-260 MB RSS per worker; raise it per host for long-running reports or a large registry.
- `odoo` role supports the container limits `odoo_memory`, `odoo_memory_swap`, `odoo_cpus` and `odoo_pids_limit`, defaulting to `0`, `0`, `0` and `-1` (unlimited).
- `odoo` role `odoo_configmap.yml` task passes `DB_NAME` from `item.db_name | default(odoo_db_name)`. It previously omitted the variable that `odoo.yml` sets, so multi-container hosts deployed through the configmap path kept an empty `db_name` and their cron workers executed jobs on every database of the shared Postgres container.
- Aligned the `nginx_image` version in `nginx` and `certbot` role documentation and in the test inventory to a single fixed tag.
- `keycloak` role uses hostname v2 options (`KC_HOSTNAME` with scheme, `KC_PROXY_HEADERS`, `KC_HTTP_ENABLED`) instead of the deprecated v1 option `KC_PROXY`, fixing `invalid_redirect_uri` on the admin console with Keycloak 26. New variable `keycloak_proxy_scheme` (default `https`).
- When the `nextcloud` container image is updated, the `occ` config tasks are skipped in that run while the entrypoint upgrade runs and applied on the next deployment; fresh deployments (no existing container) are still configured immediately.
- BREAKING!: Renamed variables with `_proxy_basic_auth_` to `_basic_auth_`.
- Renamed `clean` to `cleanup`.
- Updated bash scripts to follow coding conventions from AGENTS.md.
- Merged `odoo_scripts` into `odoo` role.
- Set Python version to `3.10`.
- Remove version check in `requirements.txt`.
- Renamed `ssl` to `tls`
- Optimized backup scripts to delete destination files before creating new dumps to save disk space.
- Fixed `test-localhost` task to correctly display logs for all containers instead of only failed ones.
- Updated `list-hosts` command to display `hosting_provider` field, increased customer column width, and fixed IFS handling for proper field separation.
- Updated Odoo scripts to use standard PostgreSQL environment variables (`PGHOST`, `PGUSER`, `PGPASSWORD`) instead of legacy variables (`HOST`, `USER`, `PASSWORD`).
- Updated `dev-vuepress` task to automatically open the browser after starting the development server.
- Updated PostgreSQL volume mount path from `/var/lib/postgresql/data` to `/var/lib/postgresql` in `README.md`, `roles/docker_compose/README.md`, `roles/postgres/README.md`, and `roles/postgres/defaults/main.yml`.
- Updated default PostgreSQL image version from `postgres:14-alpine` to `postgres:18-alpine` in `roles/postgres/README.md`.
- `odoo_repos` role creates repo directories with mode `2775` and grants the Odoo group write access, so group members can clone and pull.
- `odoo_repos` role reapplies the `sparse_dirs` pattern on every run with `read-tree`, so adding or removing entries from an existing sparse checkout takes effect. Previously the pattern was only written when the remote URL changed.
- `certbot` role skips certificates that have a `dns` attribute, as those are issued by `acme_sh`, and sanitizes wildcard container names.
- Moved `docs/upgrade-odoo.md` to `docs/Guides/upgrade-odoo.md`.
- `odoo-repos-clone` only changes the repo group when it differs from the addons path group and warns instead of failing when the change is not permitted.
- `odoo_repos` role lists unmanaged repo directories instead of prompting for their removal, so deployments run unattended and never delete unmanaged repos.
- `cron` role sets script job files to `0700` and owned by the job user, since scripts may contain secrets.
- `iam` role supports `iam_ssh_configs` to manage a user's `~/.ssh/config`.
- `restic` role ensures the backup directory exists with `0750` and `restic_owner:restic_group`, so group members can read the backups.
- Fixed `cron` role failing on hosts without `/etc/rsyslog.d/50-default.conf`.
- Fixed `odoo` role backup tag not matching the docker odoo backup tasks.
- Fixed `nginx_waf` role `tasks_from` referencing a task file without the `.yml` extension.
- Fixed `postgres` and `odoo` scripts connecting with a `postgres://user:password@host/db` URI. Passwords containing `/` or `:` (or starting with a digit) were truncated by URI parsing, so libpq reported `invalid integer value "..." for connection option "port"`. Scripts now pass the password via `PGPASSWORD` and use `-U`/`-h`/`-d` flags.
- `docker-postgres-drop` no longer hides connection errors behind `2>/dev/null` and reports `does not exist` only when the existence check succeeds.
- Fixed `docker-postgres-shell`, `docker-postgres-rename` and `docker-postgres-duplicate` passing a second `docker exec` into an already prefixed command, which made Docker interpret `docker` or `exec` as the container name. `docker-postgres-duplicate` now builds its command as an array instead of an unquoted string so `$(docker exec ... printenv ...)` is no longer word-split.
