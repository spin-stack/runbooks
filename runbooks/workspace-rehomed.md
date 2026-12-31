---
id: workspace-rehomed
title: A workspace was moved off a runner that stopped answering
applies_to:
  alerts: []
  jobs: []
  events: [REHOMED]
  dashboards: [fleet, storage]
severity: warning
owner: operator
last_reviewed: 2026-11-09
---

## Symptoms

The owner sees on [Settings → Notifications](/settings/notifications) (email is off by default
for this one):

> Workspace `<workspace>` was moved off a runner that stopped answering

with how much work its runner had not published, and `spin workspace start <workspace>`.

## Impact

The runner stopped answering for longer than `rehome_after_seconds`, and what it had not
published was at or under `rehome_max_unpublished_bytes`, so the control plane moved the
workspace to another runner on its own, as the installation's settings allow. The owner lost the
writes that runner had not published (the amount is in the notice). One that was running starts on
its new runner by itself, 90 seconds after the move: the old runner may have its guest up until then.

A workspace whose runner went as it resumed there, before it said whether it came up, was taken off
that runner and put back on the memory it was suspended with, which the notice says. If it did come up
there, what it did since is lost. One with no memory, which was being restored with a snapshot's, is
back on the disk it had: where the notice says that disk's runner is gone too, its owner recovers it
again (`spin workspace recover <workspace>`) before they start it.

Put back on its memory, one that was to run is not started by the move: it waits for a runner that can resume it. That one
starts it by itself, no sooner than 90 seconds after the move. A stopped one stays stopped.

After the installation's database was restored from a backup, a workspace may be moved back to the runner that was given its
disk after that backup, which the notice says. It has what that runner has of the disk, and no limit on unpublished work
counts, as the runner that stopped answering has older writes.

Many such notices at once mean a runner, or several, went away.

## Diagnose

1. Which runner went silent? [Admin → Audit](/admin/audit) has a `workspace_recovered` entry per
   move, with the bytes given up; *Per host: heartbeat age* on
   [Admin → Metrics](/admin/metrics?dashboard=fleet) shows which runner went quiet.
2. Why? Follow [host-not-reporting](host-not-reporting.md).
3. Was the loss larger than expected? *What losing a host would cost* on
   [Admin → Metrics](/admin/metrics?dashboard=storage) shows how far behind each runner's
   publishing was. A runner that publishes far behind its RPO loses more when it goes.

## Fix

- The owner starts the workspace where it was stopped: `spin workspace start <workspace>`.
- Deal with the runner that went: bring it back, or retire it ([lost-runner](lost-runner.md)).
- If the loss is more than the installation is willing to give up without asking, lower
  `rehome_max_unpublished_bytes` (or unset `rehome_after_seconds` to move nothing on its own)
  in the installation's configuration file and apply the change on
  [Admin → Settings](/admin/settings). Workspaces over the limit then wait for their owner
  instead ([workspace-held](workspace-held.md)).

## Verify

The workspace runs on its new runner. The silent runner is back, or gone from
[Admin → Runners](/admin/runners).

## Escalate

If workspaces are moved while their runner is connected and heartbeating, stop: that is a defect.
Open an issue at https://github.com/spin-stack/spin/issues with the audit entries, the runner's
id and heartbeat age at the time, and `spin admin versions`.
