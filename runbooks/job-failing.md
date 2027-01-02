---
id: job-failing
title: A control plane job keeps failing, or has not succeeded in two days
applies_to:
  alerts: [job-runs-failing, job-not-succeeding]
  jobs: [sessions, expired-data, workspace-trash, workspace-grants, prebuilds, forge-revocations, pull-request-trailers, forwards, stale-workspaces, workspace-resumes, notifications, credential-checks, usage, given-to-workspaces, collect-releases, storage-gc, mark-ended-boot-keys, audit-export, bill]
  events: []
  dashboards: [fleet]
severity: warning
owner: operator
last_reviewed: 2026-12-29
---

## Symptoms

- **A Job Keeps Failing** fires when one job (`job`) failed more than 3 runs in the last hour
  (`job_run_duration_seconds_count{outcome="failed"}`).
- **A Job Has Not Succeeded In Two Days** fires when a job's last success is more than 48 hours
  old (`job_last_success_timestamp_seconds`), for 15 minutes. That is a job failing every run, or
  one that stopped running at all, which a failure count cannot show.

Some jobs have their own runbook: `supply-vulnerabilities`
([supply-vulnerabilities](supply-vulnerabilities.md)), `identity-audit`
([identity-audit-failing](identity-audit-failing.md)), `silent-supervisors`
([workspace-unresponsive](workspace-unresponsive.md)), `forget-gone-hosts`
([lost-runner](lost-runner.md)), `vscode-servers` and `agent-clis` ([third-party-terms](third-party-terms.md)). The rest are below.

## Impact

A job repairs or cleans something on a schedule. While it fails, that work stays undone; each job
below says what. Nothing breaks at once, but it piles up.

## Diagnose

1. Open the job on [Admin → Jobs](/admin/jobs): its last runs, each failure's error, what its last
   good run did, and when it runs next. Or:

   ```
   spin admin jobs list
   ```

2. Read the error. Most failures are one of three things the job reaches: the database, the
   object store, or something outside (a forge, an email server, the cloud's bill).
3. A job not run at all (no recent runs, `NEXT` in the past): the control plane is not running its
   jobs. `spin admin health` names every job whose last run failed, with its error, but not one
   that stopped running.
4. The fleet dashboard has *What the jobs did, and the runs that failed* and *Since each job last
   succeeded*: [Admin → Metrics](/admin/metrics?dashboard=fleet).

### The jobs

- **`sessions`**: deletes expired login sessions. While it fails they stay in the database; an
  expired one logs nobody in. Check the database.
- **`expired-data`**: deletes expired API keys, login, device and registration codes, forge
  states, and audit entries past their retention. While it fails they pile up; an expired one
  admits nobody. Check the database.
- **`workspace-trash`**: erases workspaces whose days in the trash are over, with their disks, and
  gives back what they held of their runners. While it fails, deleted workspaces keep their disks
  and their runners' room ([kept-volumes-growing](kept-volumes-growing.md)). Check the runners
  holding those disks and the object store.
- **`workspace-grants`**: gives back the cores and memory a workspace was granted for a time, once
  the time is up. While it fails, workspaces keep them and their runners offer less. Check the
  database and the runners.
- **`prebuilds`**: watches each project's prebuild refs on its forge, builds when one moves, and
  gives back old prebuilds. While it fails, new workspaces start from an older prebuild. Check the
  forge's connection on [Admin → Integrations](/admin/integrations) and the project's prebuilds
  (`spin project prebuilds <slug>`).
- **`forge-revocations`**: revokes at the forge the tokens people and apps gave up, and finishes
  deleting an app. While it fails, a token given up still works at the forge. Check that the forge
  is reachable. Where the error says it refused the app's credentials, give the app its new client
  secret on [Admin → Integrations](/admin/integrations) ([key-rotation](key-rotation.md)): what
  waited is revoked within ten minutes. This one matters for security: escalate if it fails for
  more than a day.
- **`pull-request-trailers`**: ends each pull request opened in a task with the Assisted-by line of
  the model that helped, as the task's person. While it fails, a pull request does not say which
  model helped, and one not reached within a day of being opened never will. Check that the forge is
  reachable and the app on [Admin → Integrations](/admin/integrations).
- **`forwards`**: asks again whether each open tunnel into a workspace is still allowed, and has its
  runner close those that are not. While it fails, a tunnel outlives a sign-out, a revoked key or
  a disabled account. Check the runners; this one matters for security too.
- **`stale-workspaces`**: fails workspaces stuck creating, starting or stopping past the deadline.
  While it fails, such a workspace stays stuck and its owner cannot leave it. Check the database.
- **`workspace-resumes`**: finishes a resume whose control plane stopped before its runner
  answered: it retires the old disk and lets go of the suspension once the resume came up, or puts
  the workspace back, stopped, on its old disk and suspension when it did not. While it fails, such
  a workspace keeps its old disk and the snapshot it resumed, or stays failed on its clone with its
  memory named by nothing a start reads. Check the database. An error that says that no runner
  starts a workspace, `as what may be up of it on a runner that is gone`, holds that workspace alone,
  and says why. Where it names the object store, check that it answers,
  and the control plane's permissions on `volumes/<volume-id>/`. The next run, a minute later, tries
  again, and the workspace can start once it went through.
- **`notifications`**: sends each person what happened to their workspaces, through the channels
  the installation has. While it fails nobody is told; what is due waits for the next run. Check
  the email settings on [Admin → Integrations](/admin/integrations).
- **`credential-checks`**: asks each model provider again, a few credentials an hour, whether it
  takes the teams' model keys and the people's subscriptions, once the agent CLIs' terms are
  accepted. While it fails, a key revoked since it was kept is found by the first agent refused.
  Check the database and the encryption key; a provider that does not answer is a warning, not a
  failure.
- **`usage`**: records what each workspace held of its runner since the last sample, which the
  bill is shared out by. While it fails, that time is counted to nobody. Check the database.
- **`given-to-workspaces`**: asks the object store each minute whether it still has the base image and
  each extension that a workspace is given, puts back what it deleted of them, and has what it lost
  published again. While it fails, what is lost is not published again, and a runner that has no copy
  of a lost extension, such as a new one, starts no workspace. Check that the object store answers. A
  run that counts some lost did not fail: *New workspaces* on [Admin → Overview](/admin) says which.
- **`collect-releases`**: removes extension releases nothing runs and that are not their
  extension's newest. While it fails they stay in the store and are paid for. Check the object
  store; `spin admin storage list` shows what is kept.
- **`storage-gc`**: deletes objects in the bucket nothing reaches any more, and reads what the
  bucket holds. While it fails they stay, the bucket costs what they take, and
  [Admin → Storage](/admin/storage) shows an older reading. Check the object store's permissions.
  An error that says a volume "has a HEAD or a commit that cannot be read" is of that volume alone:
  every other one was collected. It names the object that has to read again. Do not delete an object
  of a newer format: update the control plane, which then reads it. A `HEAD` with nothing under
  `volumes/<volume-id>/hosts/<host>/commits/` is in no history: delete it from the bucket. The error
  says how to remove a volume that nothing needs.
  An error that names one `HEAD` or commit at every run, while the store answers for the rest, is of
  an object that the store does not open for the control plane. Nothing is collected until another
  is in its place. Where the control plane was just updated, wait a quarter of an hour first: until
  then a runner's credential from before can write it again.
  Put back the version before it: `aws s3api list-object-versions` shows it, and
  `aws s3api copy-object` takes it with `?versionId=<id>` at the end of the source. Where there is
  none, delete the object without naming a version; for a commit, first put back its runner's `HEAD`
  from before it. The version that does not open stays in the bucket until its Object Lock and the
  bucket's lifecycle let it go.
  If the next run stops at a version of that commit, the volume's history needs it, and only
  deleting the volume ends that. Its disk is lost with it, so ask its owner first. Then
  `controlplane storage delete-volume <volume-id>`, or `spin admin storage remove <volume-id>` where
  the database has no row of it.
  An error that says "what a volume was made from is not known" is of one damaged `descriptor.json`, which it
  names. Nothing is deleted until that object reads or its volume is gone, so the bucket only grows: the error
  says how to do either.
  An error that says "a disk reads through objects that no version of the bucket has", or "a disk may stand on a
  commit that an earlier collection deleted", names the disks. See *a disk that lacks a commit* in
  [volume-not-served](volume-not-served.md).
  The run as the control plane starts deletes nothing. The first that deletes is a day later, so where the control
  plane starts again within every day none does: the job reads as done, and the bucket only grows.
- **`mark-ended-boot-keys`**: writes to the bucket that a revoked runner's key is over, within a minute
  of the revoke. The revoke itself waits for nothing. After each start of the control plane it also
  asks the bucket, until it answers, about every runner that the database has, and names one that it
  did not answer for. A restored database has the revokes of after its moment from there, so make the
  job succeed before you restore one ([database-restore](database-restore.md)).
  Check the object store's permissions. Where it goes on naming the same runner though the bucket
  answers, the bucket never heard of that runner's boot: restart its machine, which stops what runs
  on it, and the runner joins again by a boot that the bucket knows.
- **`audit-export`**: copies each entry of the audit log, within a minute, to the installation's
  collector and to its logs bucket, where an object lock keeps it. While it fails, new entries are only
  in the database; none is missed once it runs again. The error says which of the two failed, and the
  other goes on. Check that the collector answers, and the permissions on the logs bucket.
  The bucket's objects are `audit/<chain>/<first>-<last>-<hash>.jsonl`, by the places of their first and
  last entry, so their names in order are the log in order. The hash is the last entry's. After a restore
  of the database, or in a bucket that another installation had, more than one object can hold the same
  places: each line's `link` names the hash of the line before as `prev_hash`, which tells one log from
  the other.
  An error that says "another object is at audit/", with a name, is of an object that no log writes: the
  hash in its name is of these entries, and what it holds is not. Somebody else put it there. Keep a
  copy, and read it before you do anything else. The job goes on once another entry is written, which
  gives them another name. Where 500 or more wait it does not: `aws s3api delete-object`
  with no version frees the name, and the object lock keeps what was there.
- **`bill`**: reads what the cloud bills the installation, a few times a day. While it fails,
  [Admin → Costs](/admin/costs) shows the last reading. Check the control plane's permission to
  read the bill and the installation's `bill_scope`.

## Fix

1. Fix what the error names: the database ([database-slow](database-slow.md)), the object store,
   the forge or the email server.
2. Run the job again without waiting for its schedule, from its page on
   [Admin → Jobs](/admin/jobs) (**Run now**), or:

   ```
   spin admin jobs run <job>
   ```

   It is not waited for; `spin admin jobs list` says how it went. A job already running is
   refused.
3. A job that does not run at all: restart the control plane on its machine,
   `systemctl restart spin-controlplane.service`.

## Verify

The job's next run on [Admin → Jobs](/admin/jobs) succeeds. **A Job Keeps Failing** resolves once
the last hour has no more than 3 failures; **A Job Has Not Succeeded In Two Days** resolves with
the first success.

## Escalate

If the error is not about something the job reaches (a panic, a database error that names a
column, a failure that repeats with everything else healthy), it is a defect. Open an issue at
https://github.com/spin-stack/spin/issues with the job's name, the failed run's error from Admin →
Jobs, the control plane's log lines around it, and `spin version`:

```
spin admin logs 'service_name:spin-controlplane AND severity_text:error' --since 24h
```
