---
id: quarantine-workspace
title: Quarantine a workspace, read what it was refused, release it
applies_to:
  alerts: []
  jobs: []
  events: [QUARANTINED_BY_GUARD]
  dashboards: []
severity: info
owner: security
last_reviewed: 2027-01-01
---

## Symptoms

A workspace is held in quarantine, or should be:

- **The control plane held it.** Its machine's guard refused what it attempted. The supervisor
  reports what was refused, and the first refusal of the guard's stops the workspace by force
  and holds it. Its owner is told what was refused, what to do about it and that it is held, and every security
  administrator is told whose it is, what it attempted and how to release it. Its owner
  sees "this workspace is held in quarantine until a security administrator of this installation
  releases it" on every start, move or delete. `spin admin health` counts it until somebody
  releases it.
- **An administrator decides to hold it**: it is suspected of abuse or compromise, and its disk
  must be kept as it is.

## Impact

While held, the workspace cannot be started, moved or deleted by its owner, and its disk is kept
as it was. Nothing else of the owner's is affected. Releasing it puts it back to stopped; the
record of what it attempted stays.

## Diagnose

Which workspaces their guard had held, those still held first: whose each is, what it attempted
and how many times, its id, and the command that releases it. The same list is on
[Administration → Kernel protection](/admin/kernel), under "Refused". A hold is reviewed and released on
its card there, or by the commands below.

```
spin admin kernel refusals list --held --by workspace
```

A count there is of whole boots of the workspace, and never of a period: `--since 24h` keeps what
was reported in the last day, and still counts from the start of the boot.

The commands below are an administrator's too, and take the workspace's id (not its name): that
list has it, and it is on the workspace's page address (`/workspaces/<id>`) and on its entries in
[Admin → Audit](/admin/audit).

What the kernel protection of its machine refused, what held it first and then the last reported: which part of it refused
(the guard, or the seal), for what reason and what that is in words, how many times, whom, and
whether it held the workspace. Only a refusal of the guard's holds it. "last:" before a caller says
that the times are everybody's and the caller is only the last one. The process is not kept, and the
times are when the installation was told, not when the attempt was made.

```
spin workspace refusals <id> --details
```

Its owner reads the same with that command and on the workspace's page, without whom. The egress its
network policies refused is not among them: `spin admin workspace egress <id> --reason "<why>"`
lists it.

[Admin → Audit](/admin/audit) shows `workspace_quarantined_by_guard` for a hold the control plane
made, by nobody, with each reason and how many times, as the workspace's guest reported it.
`workspace_quarantined` and `workspace_unquarantined` are an administrator's, with who and the
reason, which the workspace's history has too, for its owner to read. Every hold the control plane
ever made:

```
spin admin audit --action workspace_quarantined_by_guard --since 0
```

## Fix

- **Hold a workspace.** A running one is stopped first, forced, and held once its runner says it
  stopped. The audit entry keeps the reason with your name, and the workspace's owner reads it:

  ```
  spin workspace quarantine <id> --reason "<why>"
  ```

- **Release it** once what was refused is understood (a program that needed something the
  guard refuses, not an escape). Say why: a release without a reason is refused, and the audit
  entry keeps it with your name, and the workspace's owner reads it:

  ```
  spin workspace unquarantine <id> --reason "<why>"
  ```

  It goes back to stopped, with its disk as it was. A quarantine whose stop ended failed is
  released as failed, and no longer held.
- **What was refused is an attempt to escape**: keep it held, and escalate as a security problem.

## Verify

`spin workspace refusals <id>` still answers (the record stays). After a release the owner can
start the workspace; the audit has the `workspace_unquarantined` entry, with who released it and
why.

## Escalate

Refusals that show an attempt to get past the guard, or a workspace that keeps running after
`quarantine`, are security problems: report them privately through
https://github.com/spin-stack/spin/security/policy, with the workspace id, the refusals, the
audit entries and `spin admin versions`. Never paste refusals into a public issue: they can name
what the program was after.
