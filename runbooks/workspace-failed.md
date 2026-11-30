---
id: workspace-failed
title: A workspace failed and its owner was mailed
applies_to:
  alerts: []
  jobs: []
  events: [FAILED]
  dashboards: [fleet]
severity: warning
owner: operator
last_reviewed: 2026-11-30
---

## Symptoms

The owner sees on [Settings → Notifications](/settings/notifications), and by mail once the workspace has been failed
for the installation's delay (`notify_waiting_after_seconds` on [Admin → Settings](/admin/settings),
300 seconds unless changed):

> Workspace `<workspace>` failed

with why, and the command `spin workspace start <workspace>`. A workspace started again, stopped
or deleted before the delay was over sends no mail.

## Impact

The workspace does not run. Its disk is kept; a start tries again.

## Diagnose

1. One workspace, or many? Many at once on one runner is the runner: follow
   [host-not-reporting](host-not-reporting.md). *Failures by phase and part* on
   [Admin → Metrics](/admin/metrics?dashboard=fleet) says which part failed.
2. What failed, as the owner sees it, with the trace id:

   ```
   spin workspace get <workspace>
   ```

   and what its machine wrote:

   ```
   spin workspace console <workspace> --lines 300
   ```

3. A failure with no part named is a defect of its own: follow
   [start-failures-unclassified](start-failures-unclassified.md).

## Fix

- **The volume**: follow [volume-not-served](volume-not-served.md).
- **The runner**: follow [host-not-reporting](host-not-reporting.md).
- Once the cause is fixed, the owner starts it again:

  ```
  spin workspace start <workspace>
  ```

## Verify

`spin workspace get <workspace>` shows it running.

## Escalate

If one workspace fails again and again with its runner and volume healthy, open an issue at
https://github.com/spin-stack/spin/issues with the workspace id, what `spin workspace get` says,
the console tail, the trace and `spin admin versions`.
