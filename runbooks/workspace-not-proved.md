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
last_reviewed: 2026-12-25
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
  proved.
- **Most Workspaces Do Not Prove Their Kernel** fires when that is more than half of those asked,
  for two rounds.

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
   `holds: true` when it is proved again. The owner's email, `spin workspace status` and the
   workspace's page say the same as a sentence, which is what *Fix* goes by:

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
  machine did not boot what its runner started it with, its proof is signed by another TPM, or its
  runner did not report what it booted. Its owner restarts it, and what runs in it ends:

  ```
  spin workspace restart <workspace>
  ```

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
