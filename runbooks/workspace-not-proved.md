---
id: workspace-not-proved
title: A workspace's kernel is not proved, and its agents are stopped
applies_to:
  alerts: [attestations-failing]
  jobs: [shirudo-attestations]
  events: [ATTESTATION_FAILED, ATTESTATION_HOLDS_AGAIN]
  dashboards: []
severity: critical
owner: security
last_reviewed: 2027-01-01
---

## Symptoms

Every five minutes the **shirudo-attestations** job asks each running workspace with a signed
kernel to prove, with its machine's TPM, that its kernel holds what this installation signed for
it. When an answer that held no longer does:

- The owner is told *Agents are stopped in workspace `<workspace>`: its kernel is not proved*, with
  what the check found and what to do, and told again when it is proved.
- Operators and security administrators get one mail for the round, which counts the workspaces
  and names the first ten.
- `spin admin health` and [Admin](/admin) read the attestations as degraded while any is not
  proved. Admin says why, with the workspaces under each reason, 20 of them at most and the longest
  first. `spin admin health` says how many there are, and names the longest.
- **Most Workspaces Do Not Prove Their Kernel** fires when that is more than half of those asked,
  for two rounds.

The same part of `spin admin health` names a workspace, running or not, whose kernel protection keeps
a log of 4 MB or more, and its owner reads the same on the workspace's page. No more than 8 MB of one
can be read. That is no failed proof yet, and it is the only warning: past 8 MB no proof holds and the
workspace no longer starts.

Nobody is told of a workspace that did not answer while it was starting, or in the first round of
a control plane that has just become the leader: its last verdict stays.

## Impact

Agents are refused in that workspace, and its runner gives them no credential. The rest of it
works: its owner's sessions, its processes and its disk. It is not held and not stopped.

If the job itself fails, no verdict changes: a workspace whose kernel no longer holds what was
signed for it keeps its agents until a round is made.

## Diagnose

1. How many, and since when:

   ```
   spin admin health
   ```

2. Why each stopped. An entry has `holds: false` with the reason in the verifier's own words, or
   `holds: true` when it is proved again. The owner's email,
   `spin workspace status <workspace> --details` and the workspace's page say the same as a
   sentence, which is what *Fix* goes by:

   ```
   spin admin audit --action workspace_attestation --since 0
   ```

3. **Many at once** share something. Compare their runner, their image and when they were
   started, on their pages: one runner is [host-not-reporting](host-not-reporting.md); every
   workspace after an update is the release.
4. **One alone**: read what the check found.
   - *Its machine gave no proof when the installation asked for it*: nothing in it answered in time.
     Its supervisor may be stopped or its machine overloaded; see
     [workspace-unresponsive](workspace-unresponsive.md).
   - *The log its kernel protection keeps is past the 8 MB that can be read, so it no longer starts from
     its disk*: **do not restart it, drain its runner or move it**. See *Fix*.
   - *The installation could not check its proof, and asks it for another within minutes*: the fault
     is the installation's and not the workspace's. The job's own error says it:
     `spin admin jobs list`.
   - Anything else: it answered, and the answer is not what this installation signed. Read what its
     machine's kernel protection refused too, with the workspace's id:

     ```
     spin workspace refusals <id>
     ```

## Fix

- **A boot changes it**: its machine gave no proof, its kernel does not hold the egress seal, its
  machine did not boot what its runner started it with, its kernel protection was not started by its
  machine's own start, its proof is signed by another TPM, its runner did not report what it booted, or
  its kernel loaded and unloaded more patches than its proof has room for. Its owner restarts it, and
  what runs in it ends:

  ```
  spin workspace restart <workspace>
  ```

- **The log its kernel protection keeps is long, or past what can be read**: nothing shortens it, and a
  clone and a snapshot at a size that boots shirudo keep it. Its owner moves out while it runs, one of
  two ways:
  - Create another workspace at the same size and copy what they need into it. It has the seal.
  - Clone it at a size that does not boot shirudo, which keeps the whole disk. **The clone runs its
    agents without the seal**: its root can take off the mark that tells its agents' traffic from its
    person's, which is what holds them to what they may reach, and the installation asks for no proof of
    its kernel. Use it to get the files out, or where that is acceptable for what its agents do.

    *Kernel* in `spin workspace sizes` says which sizes do not boot shirudo. Those a new installation
    has all do, so make one first:

    ```
    spin admin size create Plain --cpu 2 --memory 4GB --disk 40GB
    spin workspace clone <workspace> --size Plain
    ```

  Past 8 MB any start from its disk fails: a restart, an update, a drain, a move, and the start after a
  suspend without its memory. Once it has stopped, only a snapshot already taken of it opens its files,
  as a new workspace at a size that does not boot shirudo, with the same loss. A workspace that adds
  thousands of records in a day has something in it loading and unloading patches: ask its owner what.

- ***Its kernel is configured by an image this installation did not sign for it***: a restart, a
  clone and a snapshot keep that image, and fail the same way. Its owner creates it again from its
  image or its project, and moves what they need to the new one.
- **It answers, and what it says does not hold, after that too**: hold it, and escalate as a
  security problem ([quarantine-workspace](quarantine-workspace.md)):

  ```
  spin workspace quarantine <id> --reason "<why>"
  ```

- **Many on one runner**: drain that runner, so that they start on another.
- **Every workspace, after an update**: stop the update and escalate. Restarting them all ends
  what runs in them and does not change what the release signs.

The job asks again on its own. To ask now:

```
spin admin jobs run shirudo-attestations
```

## Verify

The audit has a `workspace_attestation` entry with `holds: true` for the workspace, its owner is
told its agents may run again, and `spin admin health` reads the attestations as fine.

## Escalate

A workspace that answers with something this installation did not sign may have had its kernel
changed from inside: report it privately through
https://github.com/spin-stack/spin/security/policy, with the workspace id, its
`workspace_attestation` entries and `spin admin versions`. For many workspaces that give no
proof with their runners healthy, open an issue at https://github.com/spin-stack/spin/issues
with the job's error from `spin admin jobs list` and `spin admin versions`.
