---
commit_ref: 6c6f8cbc2fb06ca1f754b02edd7248844d95e700
title: "Remove users on test project cleanup"
author: "Janik von Rotz <login@janikvonrotz.ch>"
action: implement
state: completed
date_completed: 2026-12-21
harness: pi
provider: mistral
model: deepseek-v4-1-flash-1017
input_tokens: 57322
output_tokens: 7882
---

# Remove users on test project cleanup

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` and `README.md` to get an understanding of the project
- Read entire task section and prepare a list of todos
- Update the todo list while working on task

## Task

When running `test-project cleanup` it removes the containers, but not the users of the `iam` role.

The users can only be removed explicitly by setting `state: absent`.

The relevant inventory is `test_inventory/host_vars/localhost.yml`.

Add ansible cleanup command for iam and set this attribute temporary.

@Clanker When task is completed set frontmatter state to review. Prompt the author to verify the results.

## Worklog

- `roles/cleanup/tasks/iam.yml`: Remove users from `iam_users` and `host_iam_users` matching the host, only if `state: absent` is set explicitly (default `present`). Fix invalid `user` parameter to `name`.
- `task`: `test-project cleanup` now runs the `iam` cleanup tag and the manual `jq` based user/group removal loop is dropped.
- `test_inventory/host_vars/localhost.yml`: Temporary `state: absent` for `admin` and `operator`. Must be reverted to `present` before the test project can be set up again.
- Verified with `ansible-playbook -i test_inventory plays/cleanup.yml -t iam` (no failures) and `plays/localhost.yml -t iam --check` (setup unaffected).
- Verified end-to-end with throwaway users `iamtest01` (`absent`, user and home removed) and `iamtest02` (`present`, untouched).
- `./task test-project cleanup` runs the `iam` tag within the cleanup play (`ok=47 changed=3 failed=0`).
- Prompt state set to `completed` by the author.

@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, provider and model. If you have access to session info also add token count.
