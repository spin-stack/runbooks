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

No workspace stops for it, and no other disk loses anything. A runner shares the files of a disk between all the disks
that were made from it. Where it cannot tell which files one disk needs, any file can be one of them, so it removes none,
of any disk.

- **What the disk in the way has not sent to the bucket is on this runner alone.** While its record cannot be read, no
  more of it is sent. Its workspace runs on if it is up, and does not start here again.
- **The runner's disk fills.** What deleted and moved workspaces had there stays. At 70 % full it is given no new disk,
  and once it is full no workspace on it can write to its own.
- **A disk that comes to this runner can be refused**, with `no record ties to this commit`
  ([volume-not-served](volume-not-served.md)), where the runner has a file of it that only the disk in the way had too, or
  that a restore left which was cut off. That runbook has another runner take it. A disk that was on this runner before
  is served again, except one that left it, or was deleted, under an earlier release.

## Diagnose

1. Read the runner's page, or its log, which says the same reasons once a minute from the first on:

   ```
   spin admin logs 'service_name:spin-runner AND body.message:"reconciliation is not converging"' --since 2h
   ```

2. Say whose the disk is: [Admin → Storage](/admin/storage) and `spin admin storage list` have each disk by its id, with
   its workspace. A disk that is in neither is one that the runner keeps of an earlier day.
3. See how long there is: the line says the room that was left as the runner last tried, and is said anew every five
   minutes. With little of it, do step 1 of *None of these ends it* first.
4. Does the line have `input/output error`? Then the machine's disk is failing, and the next look may still read that
   file. The runner looks once a minute. Give nothing up before you have seen for ten minutes that the line stays.
   Replace the runner in any case (*None of these ends it*).

## Fix

**First, get out what somebody wants.** To recover the workspace, to remove the disk and to replace the runner each delete
what only this runner has of the disk in the way, and that is the last copy. Ask whoever has the disk.

- Their workspace is up: they push their work, or download their files, from inside it. Mostly that is all.
- It is not, or they want the whole disk: copy it out, as *Somebody wants what is on it* of
  [disk-only-on-its-runner](disk-only-on-its-runner.md) says. Before you ask for its root shell:
  1. Drain the runner (steps 1 and 2 of *None of these ends it*). It is revoked as that shell ends, and its other
     workspaces are better gone by then. On a machine that you log in to, skip this.
  2. Stop the workspace whose disk it is, with `spin workspace stop <workspace>`, or with `--force` too if it does not
     stop: a disk that a machine has open is not copied. The disk stays on the runner.
  3. Is the reason `which layer it is at cannot be told`? Then `active/current` does not name the file, and the disk's
     record does. In the same shell, run:

     ```
     tail -n +2 volumes/$id/state.json
     ```

     Take the id that `"next"` has, and where there is no `"next"`, or no file `layers/<that id>.qcow2`, the first of
     `"layers"`. Put `layers/<that id>.qcow2` into the command that copies, in place of
     `"$(cat volumes/$id/active/current)"`.

Then, by the reason that the line gives:

- **`its record cannot be read`, `the list of what a restore put here for it cannot be read`, `which layer it is at cannot
  be told`, or `it has a directory here and no record`.** A file of that disk is damaged, or gone. It does not end by
  itself.
  - **The disk is a workspace's.** Its owner recovers it. The first command says what that gives up, and changes nothing.
    The second does it: another runner has the disk, as the last commit in the store has it.

    ```
    spin workspace recover <workspace>
    spin workspace recover <workspace> --accept-data-loss --gives-up <what it names>
    ```

    An administrator does it for them, in the same two steps:

    ```
    spin admin workspace recover <workspace-id> --reason "<why>"
    spin admin workspace recover <workspace-id> --reason "<why>" --accept-data-loss --gives-up <what it names>
    ```

    Once another runner has the disk, this one deletes what it has of it, and cleans its disk within some minutes. If the
    answer is that the workspace is on this same runner again, or it is on another already and the line stays, go on with
    *None of these ends it*.
  - **The workspace is deleted.** The runner lets go of its disk once its days in the trash are over.
  - **No workspace has it.** Ask whose it was: step 3 of [disk-only-on-its-runner](disk-only-on-its-runner.md) says how to
    find out. Then remove it. **That deletes the disk in the bucket and on its runner.**

    ```
    spin admin storage remove <volume_id>
    ```

    If it is refused, as the runner may have the only copy of something, it names the runner. Once that is copied out, or
    nobody wants it, run it with `--accept-data-loss`. If it finds no volume of that name, the runner set this aside from
    another disk, and no command removes it alone: the same runbook says how it goes.
- **`its machine does not say which files it has open`.** The workspace's machine has not answered since the runner's
  program started, or something else answers in its place. Stop that workspace, and start it again. If it does not stop,
  see why on a [host-shell](host-shell.md).
- **`image <id>, held here: which layer it is cannot be read`.** The runner makes that note again as it connects to the
  control plane. On a machine that you log in to, run `systemctl restart spin-runner`: its workspaces go on meanwhile.
  A machine of an autoscaling group is replaced (*None of these ends it*).
- **`removing <file>: ...`, `listing <directory>: ...`, `... cannot be listed`, or `its record cannot be looked for`.**
  The runner's disk does not do what it is asked. With `input/output error` or `read-only file system` it is failing:
  replace the runner.

**None of these ends it.** Replace the runner:

1. Give it no new workspace: `spin admin runner cordon <runner-id>`.
2. Empty it. Each running workspace is suspended, which publishes its disk, and resumes on another runner:

   ```
   spin admin runner drain <runner-id>
   ```

   The workspace whose disk is in the way cannot be suspended. The command names it, says that it was not suspended and
   runs on, and ends with an error. Get out of it what somebody wants, and recover it, as above.
3. Remove it, which ends its machine with all that is on it:

   ```
   spin admin runner remove <runner-id>
   ```

   A runner that you registered with a token is revoked instead, and its machine is yours to end:

   ```
   spin admin runner revoke <runner-id>
   ```

   Both are refused, and name the disk, while a workspace's disk is on this runner alone or it may have the only copy of
   another. Recover that workspace, or remove that disk, as above. What is left then is in
   [disk-only-on-its-runner](disk-only-on-its-runner.md). Read it before you pass `--leave-workspaces`: that gives up all
   the disks that only this runner has.

Never delete a file in `layers` by hand, however full the disk is: other workspaces can read the same one.

## Verify

*Disk cleaned* passes on the runner's page, and the alert resolves, within a few minutes of the first cleaning that goes
through.

## Escalate

If the same reason comes back on a runner whose machine is new, or on several runners at once, it is a defect: open an
issue at https://github.com/spin-stack/spin/issues with the whole line from the runner's page, the runner's log of the
hour in which it began and `spin admin versions`.
