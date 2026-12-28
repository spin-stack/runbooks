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
last_reviewed: 2026-12-28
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
   | `no_read_view` | The host could not read the volume's published history: the store did not answer, or a layer arrived cut short. Nothing is known to be lost. |
   | `no_key` | The volume is encrypted and the host holds no key, or the wrong one. |
   | `lease_lost` | The host's lease lapsed, and the bucket says that another host was given the volume since. This one gave it up for good: it serves it again only once it is given it anew. |
   | `isolated` | The host could reach neither the control plane nor the store, and paused the guest. |
   | `publish_fenced` | Another host published to this volume: this one is not its writer any more. |
   | `history_unanchored` | The bucket's history is not the one the database anchors: something other than the writer changed the bucket, or took its HEAD back. Or this release takes no signature on the volume's HEAD: the line says `HEAD is not signed by a writer`. |
   | `attach_failed` | Everything else: QMP not answering, a `qemu-img` run that failed, a file of the volume that the host could not read. The log line's error says which. |

5. Look at the host: [Admin → Runners](/admin/runners) and *Volumes: refused, unplaced, at the depth
   ceiling* on [Admin → Metrics](/admin/metrics?dashboard=fleet).

## Fix

- **`isolated`**: the host's network. When it reaches the control plane and the store again it reports
  and serves. If it does not come back, follow [host-not-reporting](host-not-reporting.md).
- **`lease_lost`**: the same network, but the volume does not come back with it, nor with a restart of the
  runner. Where the workspace was moved, the host it is on now serves it, and this refusal ends with the move.
  Where `spin workspace status <workspace> --details` still shows it on this runner, its disk has to be given to a
  runner anew: the owner recovers it, as for `durability_lost` below, and reads the cost first. If the next runner
  refuses the disk too, escalate.
- **`publish_fenced`**: two hosts wrote one volume. Follow
  [host-wrote-foreign-volume](host-wrote-foreign-volume.md) before anything else.
- **`image_missing` with `not signed by a writer of its volume`**, after an upgrade: the disk was
  made from an image an earlier release published, and nobody needs to have changed the bucket. The control plane
  publishes its own images again: [Admin → Extensions](/admin/extensions) shows them as published.
  Publish an image of your own again with
  `controlplane storage publish-image <qcow2> <ref> --name "<name>"`. Then
  the owner makes the workspace again: the old one cannot be repaired, and its disk is not
  readable on this release. If there was no upgrade, treat it as the next case.
- **`history_unanchored`, any other `image_missing`**: the bucket was changed from outside Spinbox. Find
  who in the cloud's audit log of the bucket; Object Lock kept the version the database anchors.
  Do not delete anything in the bucket by hand. Escalate. While the bucket does not have the disk's
  newest commit, the workspace is moved to no other runner: the one it is on may have the only copy.
  Where the line says `HEAD is not signed by a writer` and `its image is of <release>`, nobody needs to
  have changed the bucket: a runner of a release too old to be taken now published it. Escalate it as that.
- **`no_key`**: the host's key does not open the volume. Check the host's access to the key
  service (on AWS, its role's permission on the KMS key); the log line's detail says which.
- **`no_read_view`**: no loss is known, and what only that host has is still there, so do not recover the
  workspace with `--accept-data-loss`. The line's error says why the store was not read. The host tries
  again, every five minutes at the latest, and serves the volume once it can. On one host alone, it is that
  host's network or its access to the bucket; on many, it is the store. Where the same object arrives damaged
  each time, the bucket was changed: treat it as `history_unanchored`.
- **`durability_lost`, `attach_failed`**: the host tries again on each cycle, and an `attach_failed` that was
  only a busy host ends by itself. If the refusal stays, move the workspace off the host. The
  owner runs, and reads the cost before accepting it:

  ```
  spin workspace recover <workspace>
  spin workspace recover <workspace> --accept-data-loss
  ```

  A refused volume counts as stopped, so recover does not wait for the host. The workspace
  restarts from the last commit the store has; see [workspace-rehomed](workspace-rehomed.md).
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

`history_unanchored` is always escalated, and so is `image_missing` unless an upgrade explains it as
above: open an issue at
https://github.com/spin-stack/spin/issues with the refusal, the runner's log line and
`spin version`. If you think someone changed the bucket on purpose, report it privately instead:
https://github.com/spin-stack/spin/security/advisories/new.
