---
id: disk-only-on-its-runner
title: A runner has the only copy of a disk
applies_to:
  alerts: [disk-only-on-its-runner]
  jobs: []
  events: []
  dashboards: [storage]
severity: warning
owner: operator
last_reviewed: 2026-12-28
---

## Symptoms

**A Runner Has The Only Copy Of A Disk** fires when a runner (`instance`) says for 15 minutes that it keeps disks which
it does not serve, and which nothing says are elsewhere (`kept_volumes_only_here`).

A runner that lost a disk deletes it once another has all that it published. Here nothing says so, so it keeps the disk
until a person decides. This follows a restore of the database or of the bucket to an earlier day. A runner that was
away for longer than a month can have some too, of disks that an earlier release deleted.

## Impact

Nothing is lost while that runner's machine is there. With the machine goes what was written to those disks and is not
in the bucket. **Nothing keeps the runner for them**: a drain, an update or the autoscaler can take it.

## Diagnose

1. First, keep the runner. Drain, replace and remove no runner until each disk is accounted for. Where autoscaling is
   on, raise *Give back an idle runner after (minutes)* in [Admin → Settings](/admin/settings).
2. Each disk is one line of the runner's log, with its `volume_id` and `why`. It is written when the disk is first found
   to be so, and again when the runner starts:

   ```
   spin admin logs 'service_name:spin-runner AND body.message:"may have the only copy"' --since 168h
   ```

   | `why` | What happened |
   |---|---|
   | the database does not have it, and nobody is known to have deleted it | The bucket has no mark of its delete, and the database has no record of one. The disk was made after the day that the database was restored to. Or it was deleted by a release that kept no record, or after that day, and its runner asked more than a month later. |
   | ... looking for commit ... in its history | The disk goes on elsewhere, and what it goes on from does not have the last thing this runner published. The bucket was restored to a day before it. |
   | ... does not say which commit it is over | An earlier release moved the disk, and did not record what it went on from. The next time that the disk moves, this ends by itself if nothing is missing. |
   | its runner cannot read its record of it ... | The record on this runner is damaged. What it had published is not known. |

   A line where `aside_of` has a value is of a disk that this runner was given again, after the bucket was put back. The
   runner serves what the bucket has of it, and set aside what it had itself. `aside_of` is then the disk that the
   workspace has, which runs without what is only here, and `volume_id` is the name of what was set aside: copy it out,
   and remove it, by that one.

3. Say whose it is. [Admin → Storage](/admin/storage) lists the disks that are in the bucket, each with its workspace.
   For a line with `aside_of`, look for that one. A disk that the database does not have is listed as an orphan, and only
   its runner and the time of its files say whose it was: ask who worked in that time. **Remove no orphan there**: that
   deletes the disk in the bucket and on its runner.

## Fix

**Somebody wants what is on it.** Copy it out of the runner. The runner goes on serving its other workspaces meanwhile.

1. Get a root shell with `--incident`, so that its workspaces stay ([host-shell](host-shell.md)). **Once that shell ends,
   the runner is retired and its machine goes, with every disk that it keeps.** Do this for all of them in one shell. On
   a machine of your own, log in to it as usual: nothing is retired.
2. As root, with the `volume_id` of step 2 above:

   ```
   cd /var/lib/spin-agent/volumes
   id=<volume_id>
   qemu=$(find /usr/share/spin-stack -name qemu-img | head -n 1)
   "$qemu" convert -O qcow2 "$(cat volumes/$id/active/current)" /var/tmp/$id.qcow2
   "$qemu" check /var/tmp/$id.qcow2
   ```

   The copy is as large as what the disk holds. Look with `df /var/tmp` first. If `active/current` is not there, or the
   first command fails, stop and escalate.
3. Take the copy off the machine: `scp` from a machine of your own, or `curl --upload-file` to an address that you made
   for it. It is a whole disk, not encrypted: treat it as the workspace itself.
4. Open the copy on a Linux machine with `qemu-nbd --read-only`, and give its owner the files. There is no command that
   puts a disk back into a workspace.

**Nobody wants it, or it is copied.** With a root shell, closing it ends the disk with the machine. On a machine of your
own, as root, remove the directory of that one volume, and nothing else:

```
rm -r /var/lib/spin-agent/volumes/volumes/<volume_id>
```

The runner need not stop. Within a minute it deletes the layers that no other disk reads. Never delete a file in
`layers` by hand: other workspaces can read the same one.

## Verify

`kept_volumes_only_here` is 0 for that runner on the storage dashboard
([Admin → Metrics](/admin/metrics?dashboard=storage)), and the alert resolves. Then put *Give back an idle runner after
(minutes)* back to what it was.

## Escalate

If the disk cannot be copied, leave the runner as it is and open an issue at https://github.com/spin-stack/spin/issues
with the log line, `ls -R volumes/<volume_id>` and `spin admin versions`. If disks are said to be only on their runner
and nobody restored anything, that is a defect: open an issue too, and remove nothing.
