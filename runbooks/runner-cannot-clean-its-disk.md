---
id: runner-cannot-clean-its-disk
title: A runner cannot clean its disk
applies_to:
  alerts: [runner-cannot-clean-its-disk]
  jobs: []
  events: []
  dashboards: [storage]
severity: warning
owner: operator
last_reviewed: 2026-12-31
---

## Symptoms

**A Runner Cannot Clean Its Disk** fires when a runner (`instance`) could not remove from its disk what nobody needs
any more, for 15 minutes or longer (`disk_uncleaned_seconds`).

The same runner is *Degraded* in [Admin → Runners](/admin/runners), and its page has *Disk cleaned* as failing. That
line says since how long, how much room is left, and for each disk that is in the way its id and the reason:

> this runner has not removed from its disk what nobody needs any more for 2 h 25 min, and 31.4 GB of its 200 GB are
> left: disk `<volume_id>`: its record cannot be read: ...

## Impact

No workspace stops for it, and nothing is lost. A runner shares the files of a disk between all the disks that were made
from it. Where it cannot tell which files one disk needs, any file can be one of them, so it removes none, of any disk.

- **The runner's disk fills.** What deleted and moved workspaces had there stays. At 70 % full it is given no new disk,
  and once it is full no workspace on it can write to its own.
- **A disk that was on this runner before can be refused as it comes back**, with `no record ties to this commit`
  ([volume-not-served](volume-not-served.md)): files of it are still there. That runbook has another runner take it.

## Diagnose

1. Read the runner's page, or its log, which says the same reasons once a minute from the first on:

   ```
   spin admin logs 'service_name:spin-runner AND body.message:"reconciliation is not converging"' --since 2h
   ```

2. Say whose the disk is: [Admin → Storage](/admin/storage) and `spin admin storage list` have each disk by its id, with
   its workspace. A disk that is in neither is one that the runner keeps of an earlier day.
3. See how long there is: the line says the room that is left anew each time that the runner looks. With little of it, do
   step 1 of *None of these ends it* first.

## Fix

By the reason that the line gives:

- **`its record cannot be read`, `the list of what a restore put here for it cannot be read`, `which layer it is at cannot
  be told`, or `it has a directory here and no record`.** A file of that disk is damaged, or gone. It does not end by
  itself.
  - **The disk is a workspace's.** That workspace does not start on this runner. Its owner recovers it, and reads the
    cost first: it starts elsewhere from the last commit that the store has.

    ```
    spin workspace recover <workspace>
    ```

    An administrator does it for them with `spin admin workspace recover <workspace-id> --reason "<why>"`. Once another
    runner has the disk, this one lets go of what it has, and cleans its disk within some minutes. If the workspace came
    back to this same runner, or is running on another already and the line stays, go on with *None of these ends it*.
  - **The workspace is deleted.** The runner lets go of its disk once its days in the trash are over.
  - **No workspace has it.** Remove the disk. The command says first whether the runner may have the only copy of
    something ([disk-only-on-its-runner](disk-only-on-its-runner.md)):

    ```
    spin admin storage remove <volume_id>
    ```
- **`its machine does not say which files it has open`.** The workspace's machine has not answered since the runner's program
  started, or something else answers in its place. Stop that workspace, and start it again. If it does not stop, see
  why on a [host-shell](host-shell.md).
- **`image <id>, held here: which layer it is cannot be read`.** The runner makes that note again as it connects to the
  control plane. On a machine that you log in to, run `systemctl restart spin-runner`: its workspaces go on meanwhile.
  A machine of an autoscaling group is replaced (*None of these ends it*).
- **`removing <file>: ...`.** The runner knows that nobody needs the file, and its disk does not let go of it. With
  `input/output error` or `read-only file system` the machine's disk is failing: replace the runner.

**None of these ends it.** Replace the runner:

1. Give it no new workspace: `spin admin runner cordon <runner-id>`.
2. Empty it. Each running workspace is suspended, which publishes its disk, and resumes on another runner:

   ```
   spin admin runner drain <runner-id>
   ```
3. Remove it. If it may have the only copy of a disk it is refused, and says which:
   see [disk-only-on-its-runner](disk-only-on-its-runner.md) before you accept that.

   ```
   spin admin runner remove <runner-id>
   ```

Never delete a file in `layers` by hand, however full the disk is: other workspaces can read the same one.

## Verify

*Disk cleaned* passes on the runner's page, and the alert resolves, within a few minutes of the first cleaning that goes
through.

## Escalate

If the same reason comes back on a runner whose machine is new, or on several runners at once, it is a defect: open an
issue at https://github.com/spin-stack/spin/issues with the whole line from the runner's page, the runner's log of the
hour in which it began and `spin admin versions`.
