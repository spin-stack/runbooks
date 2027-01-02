---
id: disk-only-on-its-runner
title: A runner has the only copy of a disk
applies_to:
  alerts: [disk-only-on-its-runner]
  jobs: []
  events: [DISK_SET_ASIDE]
  dashboards: [storage]
severity: warning
owner: operator
last_reviewed: 2026-12-29
---

## Symptoms

**A Runner Has The Only Copy Of A Disk** fires when a runner (`instance`) says for 15 minutes that it keeps disks which
it does not serve, and which nothing says are elsewhere (`kept_volumes_only_here`).

A runner that lost a disk deletes it once another has all that it published. Here nothing says so, so it keeps the disk
until a person decides. Most often this follows a restore of the database or of the bucket to an earlier day. A runner
that was away for long can have some with nothing restored: step 2 says which.

After a restore of the database, [Admin → Storage](/admin/storage) and `spin admin storage list` have each such disk that
is no workspace's, also where the bucket has nothing of it: as an orphan where the database does not have the disk, with
its runner and why it stays. It waits there for a person to give it up (*Nobody wants it*, below).

The owner of a workspace is emailed where one of them was set aside from its disk, and the workspace's history says it:

> Workspace `<workspace>` started on an older copy of its disk

or *may have started*, where nobody can tell whether the runner has more than the bucket. It comes with the time up to
which its disk was saved, where that is known. They were told to look for what is missing and to ask an administrator.
That is once for each disk set aside, and comes before the alert.

## Impact

Nothing is lost while that runner's machine is there. With the machine goes what was written to those disks and is not
in the bucket. The control plane keeps the machine for each disk that the runner's page in
[Admin → Runners](/admin/runners) names under *A disk that only this runner may have*: an update, the autoscaler and a
plain removal leave it, and it is paid for. It stays so once the runner is silent or revoked. **A disk that the log names
and that page does not keeps nothing** (step 2).

## Diagnose

1. First, keep the runner. Do not remove or revoke it with `--leave-workspaces` until each disk is accounted for: that
   gives up all the disks that only it may have. One alone is given up too:
   - A workspace's disk, and what was set aside of it, by whoever erases the workspace, or deletes it and lets its days in
     the trash run out. Those days do not end a disk whose workspace was in the trash already when the database was put
     back ([database-restore](database-restore.md)). Nor does a delete end one that its runner was granted later than
     the database has, as after a restore that nobody declared: the runner keeps it, and `why` says so (step 2).
   - A disk that no workspace has, by `spin admin storage remove <volume_id> --accept-data-loss`.

   If a disk in the log is not on the runner's page, nothing holds the machine for it: remove and replace no runner, and
   where autoscaling is on, raise *Give back an idle runner after (minutes)* in [Admin → Settings](/admin/settings).
2. Each disk is one line of the runner's log, with its `volume_id` and `why`. It is written when the disk is first found
   to be so, and again when the runner starts:

   ```
   spin admin logs 'service_name:spin-runner AND body.message:"may have the only copy"' --since 168h
   ```

   After a restore the last of these lines can come an hour later: look again then, before you give any runner back.

   A disk that the bucket is known to lack a part of keeps its runner always, and so does one that was set aside. Of any
   other nobody can tell, and it keeps its runner only once the database was restored to an earlier time. The runner's
   page has the ones that keep it.
   **Was the bucket alone put back?** Nothing records that. A runner that is away then is not kept for what only it has,
   until it is heard again and says so.

   | `why` | What happened |
   |---|---|
   | the database does not have it, and nobody is known to have deleted it | The database has no record of its delete. The disk was made after the day that the database was restored to, and may have been deleted since. The bucket does not tell the two apart, as a bucket that is restored in its place marks what it lacks as deleted. Or it was deleted by a release that kept no record. Ask who had it. If it was deleted, go on with *Nobody wants it* below. |
   | the database does not have it, and it was brought back in the object store ... | It was deleted, and the bucket has it again. The database was restored to a day between the two, or the disk was never put back into it. Ask who brought it back: what was written to it since may be on this runner alone. |
   | the database does not have it, and it was brought back ..., as its runner was granted it later | It was deleted, brought back and used again. Then the database and the bucket were restored to a day between the two, whether or not anybody told the control plane. The bucket has nothing of it, and this runner is kept for it always. **Or it was deleted on purpose** after a restore that nobody declared: if nobody wants it, remove it (*Nobody wants it*, below), by `aside_of` where that has a value. |
   | ... never reaches commit ..., or ... measures ..., and the database anchors ... | The bucket's history of the disk does not have the last thing that this runner published. The bucket was restored to a day before it. Or, with nothing restored, the runner's program ended while it merged what it had published of a suspended disk into one: the bucket has all of it, under a name that the runner does not know. |
   | ... has no history in the bucket ... | The same, to a day before anything of the disk was published. |
   | ... the HEAD volume ... is granted over ... | The bucket does not have the disk's history whole, as after a restore of a part of it. |
   | ... was granted over sequence ..., and its signed history reaches ..., or ... HEAD was written by a host it was not granted to | The bucket has the grant of the disk and not the history that it went on from, or a history that is not of that grant. A part of it was restored, or the whole to a day before. |
   | ... two signed HEADs ... | The bucket was restored in its place, and the disk was published to again since. The bucket does not say which of the two is the disk's history. |
   | ... is not in the newest 1024 of ... | **Nothing needs to have been restored.** The disk moved at least twice while this runner was away, and more was published in between than the control plane looks through. This does not end by itself. |
   | ... no version of ... measures ... | **Nothing needs to have been restored.** The history goes through something that was replaced, which the bucket drops after about a month. |
   | ... does not say which commit it is over | An earlier release moved the disk, and did not record what it went on from. The next time that the disk moves, this ends by itself if nothing is missing. |
   | its runner has no record of what it published of it ... | The record on this runner is lost or damaged, or names nothing that was published, and the bucket does not know that the runner had the disk. The bucket was restored to a day before that. Or, with nothing restored, the runner was away for longer than the month that the bucket keeps this. |
   | its runner has no record of what it published of it, nor of the grant that it had it at ... | Both files in which this runner notes that are damaged or gone. **Nothing needs to have been restored**, and it says nothing of the bucket: look at the runner's own disk first ([runner-cannot-clean-its-disk](runner-cannot-clean-its-disk.md)). If the runner can read one of them again, this ends by itself. |

   Was neither the bucket nor the database restored since this runner had the disk? Then the bucket has all that the
   runner published, and only what it had not published is here alone. Ask whoever has the workspace if something is
   missing from it. If not, go on with *Nobody wants it* below.

   A line where `aside_of` has a value is of a disk that this runner was given again, after the bucket was put back. The
   runner serves what the bucket has of it, and set aside what it had itself. `aside_of` is then the disk that the
   workspace has, which runs without what is only here, and `volume_id` is the name of what was set aside: copy it out
   by that one. Its `why` begins with "it was set aside as its runner was granted volume ... again", and
   what follows is in the table. On the runner's page it is `disk <volume_id> (<workspace>, set aside)`.
   **Deleting the workspace deletes what was set aside of its disk too**, on whichever runner it is, but for one that was
   granted the disk later than the database has it (step 1). While the workspace goes on, no command gives up that
   alone: `spin admin storage remove` finds no volume of that name. It goes with its runner's machine, or on a machine
   of your own with its directory (*Nobody wants it*, below).

3. Say whose it is. [Admin → Storage](/admin/storage) lists the disks that are in the bucket, each with its workspace.
   For a line with `aside_of`, look for that one. A disk that the database does not have is listed as an orphan, and
   only its runner and the time of its files say whose it was: ask who worked in that time. One that a runner may have
   the only copy of says which runner, and asks before it is removed. `spin admin storage remove <volume_id>
   --accept-data-loss` removes it all the same: **that deletes the disk in the bucket and on its runner.**

## Fix

**Somebody wants what is on it.** Copy it out of the runner. The runner goes on serving its other workspaces meanwhile.

1. Get a root shell with `--incident`, so that its workspaces stay ([host-shell](host-shell.md)). **Once that shell ends,
   the runner is revoked, and nobody gets another shell on it.** Do this for all of them in one shell. Its machine stays
   for each disk that its page names, until somebody removes it. If its page names none, the machine goes with every
   disk on it. On a machine of your own, log in to it as usual: nothing is revoked.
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

   Did the owner encrypt files or a disk inside the workspace with a key that its TPM holds? The copy has no TPM, and what
   the TPM held last is not set aside with a disk, so it may be gone. Ask for a recovery key or a passphrase of theirs, and
   see that it opens the copy, before you remove anything.

**Nobody wants it, or it is copied.** One disk that no workspace has is removed alone, also where the bucket has nothing
of it, there or in [Admin → Storage](/admin/storage). It asks first, and the runner deletes the disk within a
minute:

```
spin admin storage remove <volume_id> --accept-data-loss
```

A machine of an autoscaling group is removed with all of its disks. The command lists the ones that only it may have
before it asks:

```
spin admin runner remove <runner-id> --taken --leave-workspaces
```

If it is refused since the runner may have the only copy of others too, the runner said more of them in between. Run it
again: it lists them all.

**The machine of a runner that you registered with a token is gone**, or is to join no more. Revoke the runner. The
command lists what it may have before it asks, and does so too where the runner was revoked before:

```
spin admin runner revoke <runner-id> --leave-workspaces
```

Until then the control plane goes on waiting for it. After a restore, that has every removal of an orphan refused
without `--accept-data-loss`.

On a machine of your own that stays, as root, remove the directory of that one volume, and nothing else:

```
rm -r /var/lib/spin-agent/volumes/volumes/<volume_id>
```

The runner need not stop. Within a minute it deletes the layers that no other disk reads. Never delete a file in
`layers` by hand: other workspaces can read the same one.

## Verify

`kept_volumes_only_here` is 0 for that runner on the storage dashboard
([Admin → Metrics](/admin/metrics?dashboard=storage)), and the alert resolves. After a restore, take 0 for the
answer only an hour later: until then a disk can still count as what was found of it before. Where the bucket has what it
lacked again, the count is 0 an hour and a quarter later at the latest. A disk whose runner has no record of what it
published of it is looked at again only once the control plane starts, or the disk moves.

Then put *Give back an idle runner after (minutes)* back to what it was.

## Escalate

If the disk cannot be copied, leave the runner as it is and open an issue at https://github.com/spin-stack/spin/issues
with the log line, `ls -R volumes/<volume_id>` and `spin admin versions`. If nobody restored anything, and step 2 does not
say that this can be so, that is a defect: open an issue too, and remove nothing.
