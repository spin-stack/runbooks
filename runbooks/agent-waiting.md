---
id: agent-waiting
title: An agent waited for its person, or its run failed, and they were mailed
applies_to:
  alerts: []
  jobs: []
  events: [AGENT_WAITING, AGENT_FAILED]
  dashboards: []
severity: info
owner: operator
last_reviewed: 2026-11-30
---

## Symptoms

A person gets one of these mails about an agent task of theirs:

> An agent waits for you: `<task title>`

> An agent's run failed: `<task title>`

The mail names the task's project, or its workspace where it has none, and links the task. It
never quotes what the agent asked.

The mail leaves once the wait or the failure has lasted the installation's delay, `notify_waiting_after_seconds` on
[Admin → Settings](/admin/settings) (300 seconds unless changed), and up to half a minute after
that, when the **notifications** job next runs. A person asks why they got one, or why they did not.

## Impact

None on the installation. The agent waits for the person until they answer it in its conversation on
Agents, where Workspaces' Needs you opens it, or mark the task done.

## Diagnose

1. A person who got no mail: is email configured at all? [Admin → Integrations](/admin/integrations)
   says so. Did they turn the kind off? Their [Settings → Notifications](/settings/notifications)
   has one switch for each kind.
2. Was it no longer waiting when the mail was due? The job drops a mail instead of sending it
   when, by then, the request was answered or another wait of the task began, or the task was
   marked done or closed. A failed run's mail is dropped only for done. The
   job's last run on [Admin → Jobs](/admin/jobs) counts the ones it dropped as `dropped`.
3. A run at its provider's usage limit, which T3 Code resumes by itself, is no failure and sends no
   mail.
4. The job failing sends nothing: `spin admin jobs list` shows its last error.

## Fix

- **Mail comes too soon or too late for the people here**: change the delay.

  ```
  spin admin settings set notify_waiting_after_seconds 600
  ```

- **The job fails**: follow [job-failing](job-failing.md), then run it again:

  ```
  spin admin jobs run notifications
  ```

## Verify

The job's last run on Admin → Jobs succeeded and counts what it sent.

## Escalate

If a mail went out for a request that was answered before the delay was over, or none went out for one still
waiting with email on, open an issue at https://github.com/spin-stack/spin/issues with the time
of the request, the delay in force, the job's counts from that time and `spin admin versions`.
