---
kind: service
---

<img src="/logos/gitea_runner.png" alt="gitea_runner logo" width="100" height="100">

# Gitea Runner role

Deploy Gitea runner container. The runner uses the host Docker daemon to spawn jobs.

## Usage

Configure the role.

```yml
# https://hub.docker.com/r/gitea/runner/
gitea_runner_image: gitea/runner:6.2.1 # default
gitea_runner_hostname: runner02 # default: runner
gitea_runner_description: Gitea Runner # default: Gitea Runner
gitea_runner_url: https://git.example.com
gitea_runner_registration_token: # default: "{{ vault_gitea_runner_registration_token }}"
gitea_runner_labels: ["ubuntu-latest:docker://docker.gitea.com/runner-images:ubuntu-latest"] # default
gitea_runner_capacity: 1 # default
gitea_runner_force_pull: false # default
gitea_runner_volume_name: runner02 # default: "{{ gitea_runner_hostname }}"
gitea_runner_data_dir: /usr/share/runner02 # default: "/usr/share/{{ gitea_runner_hostname }}"
```

And include it in your playbook.

```yml
- hosts: setup
  roles:
  - role: gitea_runner
```

## Docs

### Create runner

Create a runner on the Gitea instance: https://git.example.com/-/admin/actions/runners

Add the registration token to the encrypted vault variable.

```yml
vault_gitea_runner_registration_token: <registration token>
```

Encrypt the value with `./task encrypt-string <vault id> vault_gitea_runner_registration_token <token> -q` and store it in the host `vault.yml`.

The container registers itself on startup and stores the result in the `{{ gitea_runner_volume_name }}` volume. The token is only read when the runner is not yet registered, so it can be removed from the vault afterwards. Removing the volume registers the runner again with a new identity.

Registering and running requires the `Actions` feature of the Gitea instance to be enabled.

### Jobs with Docker

The runner connects to the host Docker daemon over `/var/run/docker.sock`. Workflows declare a label, e.g. `runs-on: ubuntu-latest`, to run jobs in containers.

Set `gitea_runner_force_pull: true` to pull job images even when a local copy of the tag exists. Without it the runner reuses a stale `latest` image indefinitely.

The runner starts a cache server reachable from job containers only if the runner container shares the job network, which is not the case with a fixed `docker_network_name`. Caching is therefore disabled (`cache.enabled: false`) in the config.
