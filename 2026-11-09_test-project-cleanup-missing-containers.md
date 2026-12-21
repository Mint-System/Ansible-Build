---
commit_ref: 4c01e0e7d2fca3e09207567a85a01888cf2a8ea5
title: "Test project cleanup missing containers"
author: "Janik von Rotz <login@janikvonrotz.ch>"
action: implement
state: completed
date_completed: 2026-12-21
harness: pi
provider: mistral
model: deepseek-v4-1-flash-1017
input_tokens: 56658
output_tokens: 6558
---

# Test project cleanup missing containers

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` and `README.md` to get an understanding of the project
- Read entire task section and prepare a list of todos
- Update the todo list while working on task

## Task

The `test-project cleanup` command is missing containers. I had to remove them manually:

```
[main][~/Odoo-Build]$ docker rm -f doc01 keycloak01 pgbouncer01 open_webui01
doc01
keycloak01
pgbouncer01
open_webui01
```

Dobule check the list.


@Clanker When task is completed set frontmatter state to review. Prompt the author to verify the results.

## Worklog

Compared all roles deployed in `plays/localhost.yml` against the cleanup role. Four containers were absent from `task test-project cleanup`:

| Container | Role | Cause |
| --- | --- | --- |
| `doc01` | onlyoffice_documentserver | no cleanup task file, tag not in cleanup list |
| `keycloak01` | keycloak | cleanup task file existed, tag missing in `task` |
| `pgbouncer01` | pgbouncer | no cleanup task file, tag not in cleanup list |
| `open_webui01` | open_webui | no cleanup task file, tag not in cleanup list |

Changes:

- Added `roles/cleanup/tasks/onlyoffice_documentserver.yml`, `pgbouncer.yml` and `open_webui.yml`.
- Registered the tags `onlyoffice_documentserver`, `open_webui` and `pgbouncer` in `roles/cleanup/tasks/main.yml` and documented them in `roles/cleanup/README.md`.
- Extended the tag list of `test-project()` in `task` with `keycloak`, `open_webui,open_webui_volume`, `pgbouncer` and `onlyoffice_documentserver`.
- Fixed the typo `promatil_volume` → `promtail_volume` in the same tag list.

Verification:

- `ansible-playbook -i test_inventory plays/cleanup.yml --syntax-check` passes.
- Running the playbook with the new tags resolves to exactly the four missing names `doc01`, `keycloak01`, `open_webui01` and `pgbouncer01`; no failures.
- `ansible-lint roles/cleanup/` reports only the pre-existing `risky-shell-pipe` violation in `bbb_install.yml`.
- `rabbitmq` and `crowdsec` are deployed by the localhost play but have no vars in `test_inventory`, so they are skipped and need no cleanup entry.

Note: the full `test-project cleanup` was not executed, because the local Docker daemon holds containers of the Odoo-Build project.

@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, provider and model. If you have access to session info also add token count.
