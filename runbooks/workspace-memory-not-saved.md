---
id: workspace-memory-not-saved
title: A workspace's runner was taken away before its disk was published
applies_to:
  alerts: []
  jobs: []
  events: [MEMORY_NOT_SAVED]
  dashboards: [fleet, storage]
severity: warning
owner: operator
last_reviewed: 2026-12-06
---

## Symptoms

The owner is emailed, and sees on [Settings → Notifications](/settings/notifications):

> Workspace `<workspace>` comes back from its last publish: its runner was taken away first

with the publish its disk is safe up to, why it was not put off the runner in time, and
`spin workspace start <workspace>`.

## Impact

The cloud announced it was taking the runner away (a reclaimed spot instance). A runner taken
away keeps its workspaces' disks and never their memory: in the notice's time it publishes each
running workspace's disk and stops its machine, and the workspace boots again from that disk on
another runner. Every workspace on it loses what was running in it, and that alone sends no
notice.

This workspace was not put off the runner before the deadline, so it comes back from its disk as
last published: what it wrote after that publish is lost, unless the runner published more before
it went. Once the deadline passes, the workspace is moved to another runner when the move loses
no more than the installation gives up on its own ([workspace-rehomed](workspace-rehomed.md)),
and otherwise waits for its owner ([workspace-held](workspace-held.md)).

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

- The owner starts the workspace once it is moved: `spin workspace start <workspace>`; or, if it
  waits for them, moves it as [workspace-held](workspace-held.md) says.
- If it happens often, lower *Recovery point (seconds)* on [Admin → Settings](/admin/settings),
  so less is left to publish when a runner is taken, or run the workspaces whose writes must not
  wait on a publish on runners their cloud does not take away.

## Verify

The workspace runs on another runner, from the publish the notice named or a later one.

## Escalate

If this notice names a runner that was not taken away (no `host_going_away` in the audit), stop:
that is a defect. Open an issue at https://github.com/spin-stack/spin/issues with the audit
entries, the runner's id, and `spin admin versions`.
