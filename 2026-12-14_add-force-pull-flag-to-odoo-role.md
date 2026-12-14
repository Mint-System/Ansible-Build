---
commit_ref: affc20516ccaf9a87900e9239c03bfae53111f68
title: "Add force pull flag to odoo role"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: 01a2740e-2e0e-75bd-bd77-864ed7ed3061
action: execute
state: completed
date_completed: 2026-12-14
harness: pi
provider: mistral
model: deepseek-v4-1-flash-1017
sandbox:
input_tokens: 65309
output_tokens: 7572
---

# Add force pull flag to odoo role

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos
- Update the todo list while working on task

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

I want to pass an extra var to `task play` / `ansible-playbook` command. Something like `-e 'force_pull=true'` and `-e 'recreate=true'`.

Setting the `force_pull` flag ensures that the Docker image is (re-)pulled.

The `recreate` flag ensures the container is recreated (and the new image is used).

Upate the docs section `./roles/odoo/README.md` with details.

## Worklog

Added two extra vars to the `odoo` role:

- `odoo_force_pull` (default `false`): pulls `odoo_image` with `community.docker.docker_image` (`source: pull`, `force_source: true`) before the container tasks. Runs for both the single container and the configmap path.
- `odoo_recreate` (default `false`): passed as `recreate` to `community.docker.docker_container` in `tasks/odoo.yml` and `tasks/odoo_configmap.yml`, so the container is replaced even when its configuration is unchanged.

Files changed:

- `roles/odoo/defaults/main.yml`, `roles/odoo/tasks/main.yml`, `roles/odoo/tasks/odoo.yml`, `roles/odoo/tasks/odoo_configmap.yml`
- `roles/odoo/README.md`: new "Force pull and recreate" docs section plus the two variables in the usage block
- `CHANGELOG.md`: one entry under Changed

Verification:

- `ansible-playbook plays/localhost.yml --syntax-check` with both extra vars: pass
- `./task lint`: no findings for `roles/odoo/`
- Test run against `test_inventory` (`-e configmap_filter=odoo01-int`) with `-e odoo_force_pull=true -e odoo_recreate=true`: image pulled, container recreated (container image ID == pulled image ID)
- Rerun without the extra vars: `changed=0` (idempotent, no recreate)

Note: with `odoo_build_image` the image tag is built locally, so `odoo_force_pull` would attempt a registry pull and fail. Documented in the README.


@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, sandbox, provider and model. If you have access to session info update token count. Finally, update the changelog with the most important changes.
