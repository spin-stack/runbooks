---
id: quarantine-workspace
title: Quarantine a workspace, read its denials, release it
applies_to:
  alerts: []
  jobs: []
  events: [QUARANTINED_BY_POLICY]
  dashboards: []
severity: info
owner: security
last_reviewed: 2026-12-25
---

## Symptoms

A workspace is held in quarantine, or should be:

- **The control plane held it.** Its machine's guard refused what it attempted (a denial). The
  supervisor reports each denial, and the first one stops the workspace by force
  and holds it. Its owner is told that it was stopped and is held, not what was refused, and every
  security administrator is told whose it is, what was refused and how to release it. Its owner
  sees "this workspace is held in quarantine until an installation administrator releases it" on
  every start, move or delete. `spin admin health` counts it until somebody releases it.
- **An administrator decides to hold it**: it is suspected of abuse or compromise, and its disk
  must be kept as it is.

## Impact

While held, the workspace cannot be started, moved or deleted by its owner, and its disk is kept
as it was. Nothing else of the owner's is affected. Releasing it puts it back to stopped; the
record of what it attempted stays.

## Diagnose

All of these are an administrator's and take the workspace's id (not its name): it is on the
workspace's page address (`/workspaces/<id>`), in the owner's `spin workspace list -o json`, and
on its entries in [Admin → Audit](/admin/audit).

What the guard refused, newest first: the kernel hook it was refused at, the uid of the last process
refused there and, where the guard counts them, how many times. It keeps neither the process nor a
reason, and the time is when the report was stored, not when the attempt was made. The egress its
network policies refused is not among them: `spin admin workspace egress <id> --reason "<why>"`
lists it.

```
spin workspace denials <id> --limit 100
```

[Admin → Audit](/admin/audit) shows `workspace_quarantined_by_guard` for a hold the control plane
made, by nobody, with each hook that refused and how many times, as the workspace's guest reported
it. `workspace_quarantined` and `workspace_unquarantined` are an administrator's, with who and the
reason. Every hold the control plane ever made:

```
spin admin audit --action workspace_quarantined_by_guard --since 0
```

## Fix

- **Hold a workspace.** A running one is stopped first, forced, and held once its runner says it
  stopped. The reason is kept on the audit entry:

  ```
  spin workspace quarantine <id> --reason "<why>"
  ```

- **Release it** once the denials are understood (an agent tool that needed something the
  guard refuses, not an escape):

  ```
  spin workspace unquarantine <id>
  ```

  It goes back to stopped, with its disk as it was. A quarantine whose stop ended failed is
  released as failed, and no longer held.
- **The denials show an attempt to escape**: keep it held, and escalate as a security problem.

## Verify

`spin workspace denials <id>` still answers (the record stays). After a release the owner can
start the workspace; the audit has the `workspace_unquarantined` entry.

## Escalate

Denials that show an attempt to get past the guard, or a workspace that keeps running after
`quarantine`, are security problems: report them privately through
https://github.com/spin-stack/spin/security/policy, with the workspace id, the denials, the
audit entries and `spin admin versions`. Never paste denials into a public issue: they can name
what the agent was after.
