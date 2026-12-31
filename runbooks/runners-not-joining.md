---
id: runners-not-joining
title: No runner of this release joins
applies_to:
  alerts: [runners-not-joining]
  jobs: []
  events: []
  dashboards: [fleet]
severity: critical
owner: operator
last_reviewed: 2026-12-31
---

## Symptoms

**No Runner Of This Release Joins** fires when, twice in a row, the control plane asked a kind of
runner's autoscaling group for a machine and no runner of its own release joined from it
(`runner_tries_never_joined` at 2 or more, by `class`): none joined within 15 minutes, or the one that
did is of the release before.

[Admin → Overview](/admin) says the same, and since when. It is usually seen after an update whose
runner image does not come up, or after a change of the network or of a role the runners use.

**The update of runner class `<class>` waits for room** is another thing: no machine failed. The class has
every runner it may have, each is in use, and the first one of the new release has no place. No alert fires.
[Admin → Overview](/admin) says so after 15 minutes, and [Admin → Runners](/admin/runners) asks what to do.
Administrators get one mail: at once where a workspace waits for a runner, otherwise when half of
`drain_within_hours` is over.

## Impact

- The runners of the release before go on with the workspaces they run, for as long as this lasts, and
  take no new one. The installation takes none of them away, but the one below.
- A workspace that starts waits until a runner joins. One that is stopped or suspended meanwhile
  keeps its disk, and waits too when its owner starts it.
- A kind of runner at its most machines has no place for a try. It gave up one older runner for it: an
  idle one, or, once `drain_within_hours` (24) was over or an administrator chose so, the one that held
  least. What ran there was suspended, and waits for a runner.
- While an update waits for room nobody's work is ended. The older runners take no new workspace, so one that
  starts and finds no place waits 30 minutes, and then fails. It keeps its disk, and its owner starts it
  again once there is room. Once a runner was emptied for the update it does not fail: it waits for the first
  runner of the new release, however long that takes.
- Where none of its older runners can be emptied, it asks for no machine and starts no workspace. This
  alert does not fire for that. [Admin → Overview](/admin) says it after an hour, and what each runner
  still holds.

The control plane goes on asking for one machine at a time. It waits longer after each that does not
join, from 5 minutes up to 30. Once one runner joins, the rest of the update follows by itself.

## Diagnose

1. [Admin → Overview](/admin) says that the last runner is of the release before: the group still starts
   that release's image. Skip to Fix. Where it says that an update waits for room, nothing is wrong with the
   machines: skip to that line of Fix.
2. Read what the new machines said as they started. In the directory of the installation's module:

   ```
   tofu output boot_log
   ```

   It prints one command for each role. Run the runner's. The last lines of a machine that failed name
   the step and the cause, before *this machine is not installed*. A machine that joined says *This
   machine joined the installation*.
3. No lines at all from a new machine: its image does not start, or it reaches no log. In the EC2
   console, look at the machine while it runs or soon after it ends: its status checks, and *Get system
   log*. The group's *Activity* says when each was started and ended.
4. *Joining the installation* failed: the line says what the control plane answered.
   - *is not a role this installation's hosts are*, or *names no role whose machines join it*: the
     installation's configuration names another role under `host_join` than the runners' machines have.
   - The attestation was refused: the image is not one the control plane trusts for its runners
     (`host_attestation.runner`).
   - It timed out, or the name was not found: the machine does not reach the control plane. Look at the
     subnet's routes, the security groups and the DNS name.
5. See which runners are left and what they run: `spin admin versions`, `spin admin runner list`.

## Fix

- **The configuration, a role or the network is wrong**: correct it in the module's inputs and apply.
  Nothing else is needed. The next machine the control plane asks for starts on it, within 30 minutes.
- **The group still starts the release before**: the apply of the update did not reach the runners, or
  the module's `image_ids` names an image of the release before. Correct it and apply.
- **The update waits for room**: choose on [Admin → Runners](/admin/runners), or read the same with
  `spin admin runner make-room <class>` and take one with its flag. Each choice says what it costs, and holds
  for that class and that update alone. Each workspace that it suspends is named, with whose it is, whether it
  starts again by itself and whether it loses what runs in it.
  - *Start one runner above the maximum* (`--above`) ends nobody's work now. It costs about as much as one of
    the runners you have, and is paid for until an older runner is empty and goes. That is at the latest once
    `drain_within_hours` is over, when each older runner is emptied, as in any update. A class has no more than
    one above its maximum. Where the one of an update before is there still, this is not possible and the page
    says who chose it: that one goes first.
  - *Empty what holds least now* (`--empty <host>`) costs nothing more, and suspends what runs there. Most
    of it starts again by itself once the new runner joins. What nobody used for a while stays suspended until
    its owner starts it. A workspace that the new release cannot resume from its memory boots from its disk,
    and what was running is lost: tell its owner first. A choice is refused where more is in use there by then
    than you were shown: read it again.
  - *Wait* (`--wait`) does nothing. When `drain_within_hours` is over the runner that holds least is emptied by
    itself, and one more where the class has one above its maximum already. Another choice may be made until then.

  Only waiting can be changed afterwards. The page says who chose what, and so does the audit log. Where the
  choice made no place within an hour, or nothing came of it in a day, it is asked again, with why.
- **A runner class is still above its maximum**: the runner that somebody chose to start above it is there after
  a day, or no older one is left to go for it. The same page asks: empty the runner that holds least, or leave it
  (`--leave`), and then nobody is asked again. What is suspended for that starts again once a runner of the class
  has room. One that finds none for 30 minutes fails, with its memory kept, until its owner starts it.
- **No older runner can be emptied**: each is not connected, or holds a workspace that failed or that an
  administrator holds. A failed one leaves once it is stopped (`spin workspace stop --force`, which keeps
  its disk) or deleted. A held one is released first ([quarantine-workspace](quarantine-workspace.md)).
  The runner is then emptied and makes the place by itself. For one that is not connected and does not
  come back, see [lost-runner](lost-runner.md).
- **The image does not come up**: move to a release whose image does. The control plane that runs has
  let people in, so nothing goes back by itself.
  - A newer release is out: set `spin_version` to it and apply.
  - None is: report it (Escalate). The runners of the release before keep what they run until then. Ask
    owners not to stop their workspaces meanwhile.
  - Going back to the release before is no way out. Its control plane refuses to start on a database a
    newer one prepared, and a restore to a point before the update loses every write since
    ([database-restore](database-restore.md)).
- **The cloud starts no machine at all**: this alert does not fire for that.
  [Admin → Overview](/admin) says what the cloud answered.

Do not remove or revoke the older runners to make room. They hold the workspaces that still run.

## Verify

`spin admin versions` shows a runner of the control plane's release, connected and served. The alert
resolves at the control plane's next pass, and the workspaces that waited start. The older runners are
then emptied and replaced, as in any update.

After a choice that makes room, the question is gone from [Admin → Runners](/admin/runners) once a runner of the
new release takes work.

## Escalate

Where the image of a release does not come up, open an issue at
https://github.com/spin-stack/spin/issues with `spin admin versions`, `spin version`, the machine's
type, and the last lines of the runner's boot log or of its system log. Take the installation's
hostnames and account ids out first.
