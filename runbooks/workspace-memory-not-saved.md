---
id: workspace-memory-not-saved
title: A workspace was not moved off a runner that is being taken away
applies_to:
  alerts: []
  jobs: []
  events: [MEMORY_NOT_SAVED]
  dashboards: [fleet, storage]
severity: warning
owner: operator
last_reviewed: 2026-12-29
---

## Symptoms

The owner is emailed, and sees on [Settings → Notifications](/settings/notifications):

> Workspace `<workspace>` could not be moved off a runner that is being taken away

with the publish its disk is safe up to, why it was not put off the runner, how to move it by hand, and
`spin workspace status <workspace>`. One that was stopped to be moved, and whose disk could not be
published, says so instead:

> Workspace `<workspace>` was stopped on a runner that is being taken away, before its disk was published

## Impact

The cloud announced it was taking the runner away (a reclaimed spot instance), or the runner's
machine is shutting down. A runner taken away keeps its workspaces' disks and never their memory: in
the notice's time it publishes each running workspace's disk and stops its machine, and the workspace
boots again from that disk on another runner. Every workspace on it loses what was running in it, and
that alone sends no notice.

This workspace was not put off the runner before the deadline, or could not be after it. It runs there
for as long as the runner does, which may be past its time. Once the runner goes, it comes back from its
disk as last published: what it wrote after that publish is lost, unless the runner published more
before it went. It is then moved to another runner when the move loses no more than the installation
gives up on its own ([workspace-rehomed](workspace-rehomed.md)), and otherwise waits for its owner
([workspace-held](workspace-held.md)).

Until then it is tried again, on the runner's next stream or once its time is over. One that is moved so,
with all of its disk, says in its history that its disk was published after all.

Several at once from one runner mean the runner had more unpublished writes than it could upload
in its notice.

## Diagnose

1. Which runner was taken, and when? [Admin → Audit](/admin/audit) has `host_going_away` with the
   grace the cloud gave, and `host_evacuated` with what was put off and what failed.
2. Why was this one not put off? The notice's *Why* says: the deadline came before its turn, its
   publish was still running when the deadline came, or the runner refused it.
3. How much did the runner have to upload, and how fast? *Uploads to the object store* is on the
   runner's page in [Admin → Runners](/admin/runners), and *What losing a host would cost* on
   [Admin → Metrics](/admin/metrics?dashboard=storage) shows how far behind each runner's
   publishing was. A disk is published at least once per recovery point, so what a reclaim has
   left to upload is at most that much of its writes.

## Fix

- While it runs on that runner, its owner can move it: `spin workspace stop <workspace>` publishes its
  disk, and `spin workspace start <workspace>` starts it on another runner.
- A runner that is there five minutes past its time is shown overdue:
  [host-not-reporting](host-not-reporting.md) says what to do with it.
- Once the runner is gone, the owner starts the workspace as soon as it is moved:
  `spin workspace start <workspace>`; or, if it waits for them, moves it as
  [workspace-held](workspace-held.md) says.
- If it happens often, lower *Recovery point (seconds)* on [Admin → Settings](/admin/settings),
  so less is left to publish when a runner is taken, or run the workspaces whose writes must not
  wait on a publish on runners their cloud does not take away.

## Verify

The workspace runs on another runner, from the publish the notice named or a later one.

## Escalate

If this notice names a runner that was not taken away (no `host_going_away` in the audit), stop:
that is a defect. Open an issue at https://github.com/spin-stack/spin/issues with the audit
entries, the runner's id, and `spin admin versions`.
