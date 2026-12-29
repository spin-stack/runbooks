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
until a person decides. Most often this follows a restore of the database or of the bucket to an earlier day. A runner
that was away for long can have some with nothing restored: step 2 says which.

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

   After a restore the last of these lines can come an hour later: look again then, before you give any runner back.

   | `why` | What happened |
   |---|---|
   | the database does not have it, and nobody is known to have deleted it | The bucket has no mark of its delete, and the database has no record of one. The disk was made after the day that the database was restored to. Or it was deleted by a release that kept no record, or after that day, and its runner asked more than a month later. |
   | ... never reaches commit ..., or ... measures ..., and the database anchors ... | The bucket's history of the disk does not have the last thing that this runner published. The bucket was restored to a day before it. |
   | ... has no history in the bucket ... | The same, to a day before anything of the disk was published. |
   | ... the HEAD volume ... is granted over ... | The bucket does not have the disk's history whole, as after a restore of a part of it. |
   | ... two signed HEADs ... | The bucket was restored in its place, and the disk was published to again since. The bucket does not say which of the two is the disk's history. |
   | ... is not in the newest 1024 of ... | **Nothing needs to have been restored.** The disk moved at least twice while this runner was away, and more was published in between than the control plane looks through. |
   | ... no version of ... measures ... | **Nothing needs to have been restored.** The history goes through something that was replaced, which the bucket drops after about a month. |
   | ... does not say which commit it is over | An earlier release moved the disk, and did not record what it went on from. The next time that the disk moves, this ends by itself if nothing is missing. |
   | its runner has no record of what it published of it ... | The record on this runner is lost or damaged, or names nothing that was published, and the bucket does not know that the runner had the disk. The bucket was restored to a day before that. Or, with nothing restored, the runner was away for longer than the month that the bucket keeps this. |

   Was neither the bucket nor the database restored since this runner had the disk? Then the bucket has all that the
   runner published, and only what it had not published is here alone. Ask whoever has the workspace if something is
   missing from it. If not, go on with *Nobody wants it* below.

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
([Admin → Metrics](/admin/metrics?dashboard=storage)), and the alert resolves. After a restore, take 0 for the
answer only an hour later: until then a disk can still count as what was found of it before. Then put *Give back an
idle runner after (minutes)* back to what it was.

## Escalate

If the disk cannot be copied, leave the runner as it is and open an issue at https://github.com/spin-stack/spin/issues
with the log line, `ls -R volumes/<volume_id>` and `spin admin versions`. If nobody restored anything, and step 2 does not
say that this can be so, that is a defect: open an issue too, and remove nothing.
