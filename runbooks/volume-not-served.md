---
id: volume-not-served
title: A host will not serve a workspace's disk
applies_to:
  alerts: [volume-refused, volume-restores-failing]
  jobs: []
  events: []
  dashboards: [fleet, storage]
severity: critical
owner: operator
last_reviewed: 2026-12-30
---

## Symptoms

- **A Volume Is Not Served** fires when the database records any volume whose host reported it
  will not serve it (`volumes_refused`, by `refusal`), for 5 minutes. The `refusal` label says why.
- **A Volume Keeps Failing To Restore** fires when more than 3 restores of a volume's published
  chain onto a host failed in 30 minutes, across the fleet
  (`volume_restores_total{outcome="failed"}`), for 10 minutes. Restores back off from five seconds
  to five minutes, so this is usually one volume stuck, not a host in trouble.

The workspace's owner sees a workspace that will not start, or one that stopped writing.

## Impact

The workspace on that volume cannot start, or runs with a disk that is not being published: what
it writes from now on is lost with its host. Each failed restore reads the object store again.

## Diagnose

1. Find the volume and its refusal in the runners' log:

   ```
   spin admin logs 'service_name:spin-runner AND body.message:"will not serve a volume"' --since 24h
   ```

   Each line names the `volume_id` and the `refusal` (as `VOLUME_REFUSAL_ISOLATED` for the
   alert's `isolated`). For restores, search
   `body.message:"restore finished without a chain"` the same way.
2. Find whose it is: `spin admin storage list` lists every volume with what it is.
3. The workspace's owner sees every party's view, the volume's included, with
   `spin workspace status <workspace> --details`.
4. Read the refusal:

   | `refusal` | What it means |
   |---|---|
   | `image_missing` | The volume's layers are not where the host must find them: a stray delete, a lifecycle expiry in the bucket. From a runner of an earlier release it may also be a store that did not answer: the line says so. Or an earlier release signed the image the disk was made from, and this one does not take its signature: the line says `not signed by a writer of its volume`. |
   | `durability_lost` | QEMU flagged the disk image corrupt, or a layer still to be published is damaged or gone. The last commit is the newest point that can be restored. |
   | `no_read_view` | The host could not read the volume's published history, or put it on its disk: the store did not answer, a layer arrived cut short, or a file that the host does not give up is in its place. Or the database does not name all that the disk goes on from. Nothing is known to be lost. |
   | `no_key` | The volume is encrypted and the host holds no key, or the wrong one. |
   | `lease_lost` | The bucket says that the volume was granted again since: the host's lease lapsed meanwhile, or the database is behind the bucket. This one gave it up for good: it serves it again only once it is given it anew. |
   | `isolated` | The host could reach neither the control plane nor the store, and paused the guest. |
   | `publish_fenced` | Another host published to this volume: this one is not its writer any more. |
   | `history_unanchored` | The bucket's history is not the one the database anchors: something other than the writer changed the bucket, or took its HEAD back. Or this release takes no signature on the volume's HEAD: the line says `HEAD is not signed by a writer`. |
   | `attach_failed` | Everything else: QMP not answering, a `qemu-img` run that failed, a file of the volume that the host could not read. The log line's error says which. One of them is no fault of the host: *a disk that the bucket has with a gap*, below. |

5. Look at the host: [Admin → Runners](/admin/runners) and *Volumes: refused, unplaced, at the depth
   ceiling* on [Admin → Metrics](/admin/metrics?dashboard=fleet).

## Fix

- **`isolated`**: the host's network. When it reaches the control plane and the store again it reports
  and serves, unless the store says that the volume was granted again since: the refusal is `lease_lost` then, below. If it
  does not come back, follow [host-not-reporting](host-not-reporting.md).
- **`lease_lost`**: the same network, but the volume does not come back with it, nor with a restart of the
  runner. Where the workspace was moved, the host it is on now serves it, and this refusal ends with the move.
  Where `spin workspace status <workspace> --details` still shows it on this runner, its disk has to be given to a
  runner anew: the owner recovers it, as for `durability_lost` below, and reads the cost first. If the next runner
  refuses the disk too, escalate.
  Where the line says `records a later grant of this volume than the control plane names here`, the network is well: the
  database is behind the bucket, as after a restore of it, and another runner may have the disk. Nothing ends that by
  itself, and nothing is dropped meanwhile. What was written there since the disk's last upload is on this runner alone, so
  first ask the workspace's owner if they miss something. If they do, copy the disk off the runner, by the Fix of
  [disk-only-on-its-runner](disk-only-on-its-runner.md). Then:
  - **`spin admin volume refused` names a workspace**: it cannot start until its owner recovers it, as above, which gives up
    what is on this runner alone.
  - **It names none**: the workspace went on from another of its disks, and waits for nothing here. The disk stays, and
    keeps its runner from being given back, until the workspace is erased, or the runner is revoked with
    `--leave-workspaces`, which gives up every other disk that only that runner has too.
- **`publish_fenced`**: two hosts wrote one volume. Follow
  [host-wrote-foreign-volume](host-wrote-foreign-volume.md) before anything else.
- **`image_missing` with `not signed by a writer of its volume`**, after an upgrade: the disk was
  made from an image an earlier release published, and nobody needs to have changed the bucket. The control plane
  publishes its own images again: [Admin → Extensions](/admin/extensions) shows them as published.
  Publish an image of your own again with
  `controlplane storage publish-image <qcow2> <ref> --name "<name>"`. Then
  the owner makes the workspace again: the old one cannot be repaired, and its disk is not
  readable on this release. If there was no upgrade, treat it as the next case.
- **`image_missing` with `could not be rebuilt in full` and `not found`**: see first whether it is a disk that
  lacks a commit, which an earlier release's own collection deleted (below). If it is not, treat it as the next case.
- **`history_unanchored`, any other `image_missing`**: the bucket was changed from outside Spinbox. Find
  who in the cloud's audit log of the bucket; Object Lock kept the version the database anchors.
  Do not delete anything in the bucket by hand. Escalate. While the bucket does not have the disk's
  newest commit, the workspace is moved to no other runner: the one it is on may have the only copy.
  Where the line says `HEAD is not signed by a writer` and `its image is of <release>`, nobody needs to
  have changed the bucket: a runner of a release too old to be taken now published it. Escalate it as that.
- **`no_key`**: the host's key does not open the volume. Check the host's access to the key
  service (on AWS, its role's permission on the KMS key); the log line's detail says which.
- **`no_read_view`**: no loss is known, and what only that host has is still there. The host tries again, every
  five minutes at the latest, and serves the volume once it can. The line's error says what stands in the way:
  - **The store was not read.** On one host alone, it is that host's network or its access to the bucket; on many,
    it is the store. Do not recover the workspace with `--accept-data-loss`: it would give up work that is safe.
    Where the same object arrives damaged each time, the bucket was changed: treat it as `history_unanchored`.
  - **`no record ties to this commit`.** The store is well and has every commit: this is not *a disk that lacks
    a commit* (below), which another runner refuses too, and which is `image_missing` with `not found`. The host
    keeps a file that it has of one of the volume's layers, and does not put the store's copy in its place, as
    another disk's machine may still write to it. That ends by itself once that machine goes on, or its disk has
    left the host. A runner whose page has *Disk cleaned* as failing keeps such files until that is mended
    ([runner-cannot-clean-its-disk](runner-cannot-clean-its-disk.md)). If the refusal is still there after 15
    minutes, waiting longer does not help: another runner has to take the disk. Recover the workspace as for
    `durability_lost` below: it starts on another runner that has room, from the last commit the store has. Read
    the cost first: for a disk that this host never served, there is none. Where the answer is that it went back
    to the same runner, that one refuses it again: make room on another, or add one, and recover it once more.
  - **`the database names`.** A workspace's disk goes on from the disk that it was made from, and only the database
    says from which commit. One that was made again from the bucket with `controlplane storage rebuild-metadata` does
    not have that, so the host does not open the disk: what is missing would read as zeros. Nothing of it is lost. A
    runner that has the whole disk serves it still, and once it merges the disk's layers, which it does by itself as
    they grow in number, the bucket has the whole disk and every runner opens it. So remove no runner until this is
    mended. A workspace that was suspended before that does not resume until this is mended, not on its own runner
    either: its resume makes a new disk from the bucket's. Mend it in this order:
    1. Have every runner on this release. An earlier one puts a disk that is whole in the bucket over the disk that it
       was made from once that has a name again, and reads old data where the workspace had written zeros.
    2. Put back the newest backup of the database that has the disk or what it was made from
       ([database-restore](database-restore.md)).
    3. Run `controlplane storage rebuild-metadata` again. It names each volume that is still so. Until its base has a name,
       `controlplane storage attach-volume --host <runner> <volume>` refuses it on every runner, and names each that may
       have the whole disk. Attach it with `--accept-data-loss` to the one of those that `spin admin storage list` says has
       it: that gives up nothing. Attached to another, the runner that has it lets go of it.
    4. Move each workspace whose runner says `its layers are not merged into one` of the disk to another runner, once
       what that disk was made from has its name again. An earlier release opened it empty, and its runner never merges
       it: near 256 layers, one for each upload, nothing more of it goes to the bucket. The next runner has what the
       disk was made from under what the workspace wrote since, and merges it.
- **`durability_lost`, `attach_failed`**: the host tries again on each cycle, and an `attach_failed` that was
  only a busy host ends by itself. See first that it is not *a disk that the bucket has with a gap*, next. If the
  refusal stays, move the workspace off the host. The owner runs, and reads the cost before accepting it:

  ```
  spin workspace recover <workspace>
  spin workspace recover <workspace> --accept-data-loss --gives-up <what it names>
  ```

  A refused volume counts as stopped, so recover does not wait for the host. The workspace
  restarts from the last commit the store has; see [workspace-rehomed](workspace-rehomed.md).
- **A disk that the bucket has with a gap.** An earlier release could publish what a disk wrote later without
  something that it wrote before. That is on this runner alone, so the runner does not serve the disk, and it does not
  end by itself. It is this case where the refusal is `attach_failed` and the line's error says
  `this host's chain is behind the published history: volume <id> has a local chain at ...`, with a commit at its end:
  `that is at commit "<a commit>" of host "<a host>"`. It is not where either of the two is `""`, nor where the error says
  `the two went on apart`.

  **Copy the disk before anybody recovers or deletes the workspace.** A recover starts it from what the bucket has,
  without what is in the gap, and this runner then deletes the only copy of that.

  1. Get a root shell on the runner, with `--incident`: step 1 of the Fix of
     [disk-only-on-its-runner](disk-only-on-its-runner.md). It is open for 30 minutes at most unless you raise that, which
     the copies can take longer than. Nobody gets a second one: the runner is revoked as the first ends. Its machine is kept
     while the disk may be there alone, but nobody gets into it any more. So raise the minutes first, up to 1440, and set them
     back after:

     ```
     spin admin settings set host_shell_max_minutes 480
     spin admin shell open <runner-id> --reason "<why>" --incident --minutes 480
     ```
  2. As root, with the `volume_id` of the line. A copy of the disk made as that page does it can lack what is in the gap
     and not say so: another disk that was made on this runner from the same history has a layer of the two read what
     the bucket has under it. The runner's record of the disk says which layer is over which. This copies them, and
     puts the copies over each other as the record has it. It writes to no file of the runner:

     ```
     id=<volume_id>
     ( set -e
       cd /var/lib/spin-agent/volumes
       qemu=$(find /usr/share/spin-stack -name qemu-img | head -n 1)
       copies=/var/tmp/$id
       tip=$(basename "$(cat volumes/$id/active/current)" .qcow2)
       under=$(grep -o '"layers":\[[^]]*' volumes/$id/state.json | grep -oE '[0-9a-f]{8}(-[0-9a-f]{4}){3}-[0-9a-f]{12}' | grep -v "$tip")
       mkdir "$copies"
       over=
       for layer in $tip $under; do
         cp layers/$layer.qcow2 "$copies"
         chmod 600 "$copies/$layer.qcow2"
         [ -z "$over" ] || "$qemu" rebase -u -f qcow2 -b "$copies/$layer.qcow2" -F qcow2 "$copies/$over.qcow2"
         over=$layer
       done
       "$qemu" convert -O qcow2 "$copies/$tip.qcow2" "$copies.qcow2"
       "$qemu" check "$copies.qcow2" )
     ```

     It needs room for what the disk holds, and for those layers besides: look with `df /var/tmp` first. To run it again,
     first remove what the run before left there, `/var/tmp/<volume_id>`. If it fails again, leave the shell open and
     escalate.
  3. Take `/var/tmp/<volume_id>.qcow2` off the machine before the shell ends, and open it elsewhere: steps 3 and 4 of that
     Fix. The shell need not wait for the owner. They look at the copy there, and step 4 waits until they found in it what
     they miss.
  4. The owner recovers the workspace, as for `durability_lost` above. What it starts from is not the disk at any one
     moment: what was written in the gap is not there, and what was written after it is. So they put back from the copy
     what they need, or go back to a snapshot from before and put back the rest.
- **A disk that lacks a commit.** A workspace that is resumed from a suspension with memory, or made from a
  snapshot, goes on over a commit of the disk that it came from. Until this release, the storage collection deleted
  that commit about a day after the snapshot was let go of, where the old disk had been compacted since. The
  workspace runs on where it is, with all of its files: its runner has them, and still has them after it was started
  again. **Another runner refuses it, and so does its own a resume after it was started again.** What is refused is
  whole and opens once the commit is back. Until step 2 is done do not move the workspace, nor drain, start again or
  remove its runner.

  1. Find the disks. This deletes nothing:

     ```
     controlplane storage gc
     ```

     Under `BEHIND A MARKER` and `LOST` each line ends in `by snapshot <id> of volume <id>, which volume <id> was made
     from`: that last volume lacks the object, and so does every disk made from it in turn. `spin admin storage list`
     says whose each one is. If the first lines of the report do not say `or that a volume was made from`, this is an
     earlier release: go to *On an earlier release*, below.
  2. The storage collection puts back what is `BEHIND A MARKER`, with `storage_gc_report_only` on too. It runs as the
     control plane starts, so right after an update, and once a day from then on. A run also deletes what nothing needs,
     but not in the first day of this release, nor in the day after the database was restored, and one that you start by
     hand waits for that day too. To have one now:

     ```
     spin admin jobs run storage-gc
     ```

     A runner that refused the disk tries again within five minutes, and the workspace can then be started or moved.
  3. What is `LOST` is in no version of the bucket: the bucket keeps a deleted object for its retention, 30 days unless
     you set another. Only a runner that has the disk opens it. Leave the workspace there, ask its owner to copy out what
     they need, and have them delete it after. Where no runner has the disk, only the objects from a backup of the bucket
     bring it back. Until such a disk is deleted `storage-gc` fails each time and names it. It does all the rest.
  4. What `MAY BE NEEDED` is of a disk that the database has no row of, or whose row does not say what it was made from,
     as after a restore of the database. The line names the disk, and a commit that it may stand on. No collection puts
     that back, as what somebody deleted looks the same, and `storage-gc` fails and names it until the bucket's retention
     is over. If the disk is wanted, take the markers off by hand before that, with the loop of step 3 of *On an earlier
     release* and the `volumes/<volume-id>/` of the line. If it is not, delete the disk as the error says.

  **On an earlier release**, updating is the way back: the control plane is updated first, and its first collection
  does step 2 as it starts, before a runner is replaced. A runner that was replaced or started again before that refuses
  these disks until the collection is done, and no longer. Before you update:

  1. Stop the collection from deleting. It would delete a commit for every workspace that this happens to, and once
     more what you put back by hand. Do not run `controlplane storage gc --delete` either.

     ```
     spin admin settings set storage_gc_report_only true
     ```

     **Leave it on until the control plane of the earlier release is gone.** It is still up for up to a minute after the
     new one has started, and a collection that it runs in that time deletes such commits again unless the setting is on.
     The new one does not put those back before its next run: a day after it started, or as it starts again. If you go back
     to the earlier release, turn it on first. Set it to `false` once every control plane is updated and
     `controlplane storage gc` names nothing `BEHIND A MARKER`.
  2. Find the disks. Save what this answers as `made-from.txt`, a line for each disk (`psql -At -F ' '`):

     ```
     SELECT c.volume_id, 'volumes/' || s.volume_id || '/hosts/' || s.commit_host || '/commits/' || s.commit_id || '.json'
       FROM volumes c JOIN snapshots s ON s.snapshot_id = c.parent_snapshot_id
      WHERE s.commit_id IS NOT NULL
     ```

     Then ask the bucket for each, and for the older commits that it stands on. This names the disks that lack one, and
     says how many versions of it are left:

     ```
     while read -r disk commit; do
       while [ -n "$commit" ]; do
         if aws s3 cp --only-show-errors "s3://<volumes bucket>/$commit" commit.txt 2>answer.txt; then
           older=$(sed -n 's/.*"parent_commit_id":"\([^"]*\)","parent_host":"\([^"]*\)".*/\2\/commits\/\1.json/p' commit.txt)
           commit=${older:+${commit%%/hosts/*}/hosts/$older}
           continue
         fi
         grep -q '(404)' answer.txt &&
           left=$(aws s3api list-object-versions --bucket <volumes bucket> --prefix "$commit" \
             --query 'length(Versions || `[]`)' --output text 2>answer.txt) ||
           { echo "STOPPED at $disk, which was not looked at: $(cat answer.txt)"; break 2; }
         echo "$disk lacks $commit: $left versions left"
         break
       done
     done < made-from.txt
     ```

     If it ends in `STOPPED`, the bucket did not answer: neither that disk nor any after it was looked at. Mend what the
     line says, mostly the credential, and run it again.

     With `0 versions left` the update brings nothing back, and it replaces the runner that has the disk. Do step 3 above
     for that one first.
  3. Update before the bucket's retention is over, counted from the first collection that deleted one. If you cannot,
     put the objects back by hand, and leave the setting on until you update. The commits are under the
     `volumes/<volume-id>/` that step 2 named, one for each disk. What they name is under `layers/`, and has no volume in
     its name, so take every marker there off:

     ```
     for prefix in volumes/<volume-id>/ layers/; do
       aws s3api list-object-versions --bucket <volumes bucket> --prefix "$prefix" \
         --query 'DeleteMarkers[?IsLatest].[Key,VersionId]' --output text |
       grep -e /commits/ -e ^layers/ |
       while read -r key version; do
         aws s3api delete-object --bucket <volumes bucket> --key "$key" --version-id "$version"
       done
     done
     ```

     That brings back what was rightly deleted too, but no disk nor memory opens by it, and the first collection after
     the update deletes it again. `controlplane storage restore-volume` is not for this: it brings back the memory of
     snapshots that their owner deleted, which no collection deletes again.

- **The host is the cause for many volumes**: stop it taking new work with
  `spin admin runner cordon <runner-id>`. To see why, open a [host-shell](host-shell.md): it
  empties the runner first and retires it when the shell ends, so the host is replaced either
  way. To replace it without looking, `spin admin runner drain <runner-id>` and then
  `spin admin runner remove <runner-id>`.

- **Which workspaces it is**: list every refused volume, with the refusal, the host, the
  workspace and its owner (the listing is audited):

  ```
  spin admin volume refused
  ```

  If the owner cannot recover one, recover it for them with
  `spin admin workspace recover <workspace-id> --reason "<why>"`, as in
  [workspace-held](workspace-held.md).

## Verify

`volumes_refused` is back to 0 on [Admin → Metrics](/admin/metrics?dashboard=fleet) and the
workspace starts. The restore alert resolves once 30 minutes pass without failed restores.

## Escalate

`history_unanchored` is always escalated, and so is `image_missing` unless an upgrade or an earlier release's
collection explains it as above: open an issue at
https://github.com/spin-stack/spin/issues with the refusal, the runner's log line and
`spin version`. If you think someone changed the bucket on purpose, report it privately instead:
https://github.com/spin-stack/spin/security/advisories/new.
