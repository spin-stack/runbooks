---
id: workspace-held
title: A workspace waits for its owner after its runner stopped answering
applies_to:
  alerts: []
  jobs: []
  events: [HELD]
  dashboards: [fleet, storage]
severity: critical
owner: operator
last_reviewed: 2026-12-27
---

## Symptoms

The owner is emailed (on by default) and sees on their notifications page
([Settings → Notifications](/settings/notifications)) and in the workspace's history:

> Workspace `<workspace>` is waiting for you: its runner stopped answering

with what moving it would give up and the command, which says it as it is now and prints the one that accepts it:

```
spin workspace recover <workspace> --accept-data-loss
```

The workspace cannot start: a workspace starts only on its own runner, and that runner is silent.

## Impact

The owner has no workspace until either its runner comes back or they give up the work the runner
had not published to the object store. That work is on the silent runner's disk and nowhere else.

The control plane moves a workspace off a silent runner on its own only when the installation
says so: `rehome_after_seconds` set, and the runner's unpublished bytes at or under
`rehome_max_unpublished_bytes`. HELD means one of these: the cost is over that limit, the
runner never reported what it had not published, or it could not tell how much that was, or since
when. A runner cannot tell where it could not read all it has of the disk, or where its clock was set
back after the disk was written. Both settings unset (the default) means nothing is ever moved on its
own, and the owner must recover by hand.

HELD may also say that no other runner is given the disk. The notice then has one of these reasons:

- **The object store no longer has all of the disk.** The silent runner may have the only whole copy.
- **Whether the store has the newest writes that the runner published could not be told.**
- **An earlier release gave the disk to a runner, and the store no longer tells which runner has its
  newest writes.**
- **The store no longer has what the disk was last moved with, or has it from another release that this
  one does not read.** No runner can open it.
- **The runners of this release refuse a signature on the disk**, as they refuse those that an earlier
  release made. None of them opens it, the silent one included once it runs this release.
- **The database was restored from a backup, and another runner was given the disk after that backup.** That
  one may have newer writes of the disk than the silent runner and the store. It is not connected, or has no
  room for the workspace.

## Diagnose

1. Is the runner coming back? Open [Admin → Runners](/admin/runners), or:

   ```
   spin admin runner list
   ```

   A runner that is not connected, with its last heartbeat old, is the cause. If many runners
   went at once, follow [host-not-reporting](host-not-reporting.md) first.
2. What would moving cost? *What losing a host would cost* on
   [Admin → Metrics](/admin/metrics?dashboard=storage) shows the RPO and unpublished bytes per
   runner. The owner sees the same for their workspace by running `recover` without the flag:

   ```
   spin workspace recover <workspace>
   ```

   which changes nothing and prints the cost. Where the runner could not tell how much it had not
   published, the cost is not known. A workspace that was suspended and whose runner is connected is
   then started with `spin workspace start <workspace> --from-disk`: it gives up those writes and the
   memory, and the disk left behind stays on its runner.
3. `spin workspace status <workspace> --details` (run by the owner) shows what the control plane,
   the supervisor, the runner and the volume each believe.

## Fix

- **The notice says that no other runner is given the disk**: do not revoke or remove the silent
  runner before the owner decides. What it has of the disk goes with it. Until then a recover is
  refused, with `--accept-data-loss` too. Bring the runner back where you can. Where the store lost
  something, give it back what it had: a versioned bucket keeps the earlier versions of an object for
  as long as its Object Lock retention lasts.
- **The notice says that another runner was given the disk after the backup**: that is the runner to bring
  back, not the silent one, or to make room on. The workspace goes on from what it has. Where it is gone for good, the
  owner runs `spin workspace recover <workspace>`, and then the command that it prints, which gives up
  what that runner had not published ([database-restore](database-restore.md)).
- **The runner can be brought back** (a reboot, a network fault): bring it back. The workspace runs
  on it again with nothing lost. Nobody needs to recover anything.
- **The runner is gone for good**: tell the owner. The owner recovers it with
  `spin workspace recover <workspace>`, and then the command that it prints. That takes the disk from the dead runner
  and places it on a live one; then they start it. Afterwards retire the runner
  ([lost-runner](lost-runner.md)).
- **The runner is gone for good, and the object store no longer has all of the disk, or that could not be
  told**: the recover is accepted once the runner is revoked or removed, so the owner decides first.
  Where it lacks some of it, the workspace does not start after the recover until the owner restores
  an earlier snapshot of it (`spin workspace restore <workspace> <snapshot-id>`), which gives up what
  was written since. Where it could not be told, they restore one if it does not start.
- **The runner is gone for good, and the store does not tell which runner has the newest writes, or no
  longer has what the disk was last moved with, or has it from another release**: a recover stays
  refused. The owner makes another workspace from an earlier snapshot
  (`spin workspace create --from <snapshot-id>`). A disk that another release wrote opens again once the
  installation runs that release.
- **The notice says that this release's runners refuse a signature on the disk**: a recover stays
  refused, whether the runner comes back or not, and nothing was deleted. The release that signed the
  disk still opens it. Meanwhile the owner makes a new workspace to work in.
- **The owner cannot recover it, and you recover it for them**: run it first without
  `--accept-data-loss` to see the work that is given up, and then the command that it prints, which names
  that. Nothing changes until you run that one. Where more would go by then, it fails, and says what.
  `--reason` is required:

  ```
  spin admin workspace recover <workspace-id> --reason "<why>"
  spin admin workspace recover <workspace-id> --reason "<why>" --accept-data-loss --gives-up <what it names>
  ```

  It is audited, and written to the workspace's history with your reason, which its owner sees
  on Activity.
- **The installation should move such workspaces on its own** next time: set
  `rehome_after_seconds` and `rehome_max_unpublished_bytes` in the installation's configuration
  file, and apply the change on [Admin → Settings](/admin/settings). Giving up unpublished work
  without asking is a policy decision; make it on purpose.

## Verify

`spin workspace get <workspace>` shows a live runner, and the workspace starts: after a restore, where
the store had lost some of its disk. A recovery is in [Admin → Audit](/admin/audit) as
`workspace_recovered`, with the bytes given up, and `history_lost` or `history_untraced` where one of
those was so. `given_up_of_host_id` is a runner that was given the disk after the backup, where what that
one had was given up, and `also_given_up_of_host_id` a second one.

## Escalate

Stop if `recover --accept-data-loss` fails with no runner able to take the disk
(`RESOURCE_EXHAUSTED`) while runners have room, or if the runner is connected and the workspace
still will not start. Bring the workspace id, the runner id, the output of
`spin workspace status <workspace> --details`, the trace id of the failed call from
[Admin → Traces](/admin/traces) and `spin version`, and open an issue at
https://github.com/spin-stack/spin/issues.
