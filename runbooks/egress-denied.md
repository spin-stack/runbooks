---
id: egress-denied
title: A workspace cannot reach something
applies_to:
  alerts: []
  jobs: []
  events: []
  dashboards: [fleet]
severity: info
owner: operator
last_reviewed: 2027-01-01
---

## Symptoms

Someone says their workspace cannot reach a host: a connection hangs or is reset, a name does not
resolve (`REFUSED`), `git` or a package manager fails, or an API that a credential is set for
answers with an error. Or everything the workspace had open was cut at once. Or the workspace was stopped and held in quarantine after a program in it
tried something its guard refused.

## Impact

One workspace, or every workspace under one network policy. Nothing is lost; work that needs
the network waits.

How the network decides, so the diagnosis makes sense:

- A workspace runs under its **network policies** (tags). A workspace with any tag reaches only
  what its tags allow, as a union. One that names none follows its project, its team, the teams
  above it and the installation's `default_network_policies`: the nearest that says any decides,
  and where none does it is `offline`, which allows nothing.
- A site **blocked** at any of those levels is closed whatever its policies allow, and nothing
  below that level opens it. The refusal names the level.
- A policy holds for the whole workspace: its owner's programs and its agents' alike.
- Each workspace has a proxy of its own on its runner, an [Envoy](https://www.envoyproxy.io), and
  every TCP connection of the workspace goes through it. The runner says of each whether it may go.
- A name that no policy allows is answered `REFUSED`. A TCP connection that none allows is refused
  at once, and anything else, as UDP or a ping, is dropped.
- Where a policy sets a credential for a name, the workspace's Envoy adds it to the request. The
  workspace never holds the credential itself.
- What one workspace does to its Envoy ends its own connections, and no other workspace's.
- In every workspace, a plain one too, the **guard** refuses any program control of Spinbox's own
  supervisor, and some calls to the user IDs Spinbox keeps for itself. Its first refusal stops the
  workspace and holds it in quarantine.

## Diagnose

The owner runs these on their workspace:

1. Which policies it runs under, and which exist:

   ```
   spin workspace get <workspace>
   spin workspace policies
   spin workspace site list <workspace>
   ```

2. What it was refused, and why, with what lets each through. It answers after the workspace
   stopped too, and its Traffic page has the same rows:

   ```
   spin workspace egress <workspace> --refused
   ```

3. To see each lookup and each first connection let through or refused as it happens, turn on
   the watch and read it from the workspace's logs:

   ```
   spin workspace watch <workspace>
   spin workspace logs <workspace> 'service_name:network' --since 1h
   spin workspace watch <workspace> --off
   ```

An administrator also checks:

- [Admin → Network](/admin/network): the policies the installation declares, what each allows,
  and how many runners have installed each. A policy declared but not installed on the runner
  is not enforced there. A team's own policies: `spin team policy list <team>`.
- *Containment and DNS*, *Egress proxy* and *Envoys* on [Admin → Metrics](/admin/metrics?dashboard=fleet):
  egress drops, resolver outcomes, requests that were refused, how many Envoys run, and why any was
  ended or started again.
- The runner's page, from [Admin → Runners](/admin/runners): a check `envoys` that fails says what
  the runner's host lacks to run them. Such a runner gets no new workspace.
- On the runner, in a [host shell](host-shell.md), whether each workspace's Envoy runs and what it
  says. Eight warnings each time one starts are no fault:

  ```
  systemctl list-units 'spinenvoy-*'
  journalctl -u 'spinenvoy-*' --since -1h
  ```
- A workspace in quarantine: its machine's guard, not a network policy, refused what is in
  `spin workspace refusals <id>` ([quarantine-workspace](quarantine-workspace.md)).

## Fix

- **The destination is not in any of its policies**: add a rule to the right policy on
  [Admin → Network](/admin/network), or to a team's (`spin team policy set <team> <name> --rule ...`),
  then the owner moves the workspace onto it while it runs (the policies given are the whole set):

  ```
  spin workspace policies set <workspace> <policy> <other-policy>
  ```

- **A level blocks it**: only that level takes it back. `spin workspace site list <workspace>`
  names it; then `spin project site unblock`, `spin team site clear` or `spin admin site clear`.
- **It runs under `offline`** because neither it, its project, its team nor the installation names
  a policy: set its policies with `spin workspace policies set`, and set the default
  on Admin → Network.
- **A request that a credential is set for fails**: the team's secret is missing or not allowed for that hostname
  (`spin team secret list <team>`; `spin team secret set` names the hostnames it may be sent to).
- **Everything it had open was cut at once**: its Envoy ended, and another was there about a second
  later. Its Traffic says why. Trying again is enough. Where it says that the workspace's connections
  held too much memory, the workspace opens too many at once: it has to open fewer.
- **More than 512 connections open at once**: that is a workspace's limit. Past it a request is
  answered 503, and any other connection is reset.
- **Its runner fails the check `envoys`**: its image is not the one of its release. Drain it and let
  another take its place.
- **It is one of the differences below**: the program has to do it another way.
- **Its guard had it held**: follow [quarantine-workspace](quarantine-workspace.md).
- **It reaches far more than expected**: see [workspace-egress-high](workspace-egress-high.md).

What a program may meet that is no fault:

| What a program does | What it meets |
| --- | --- |
| looks whether a port outside is closed (`nc -z`) | it looks open, and then resets |
| ends its side as soon as it asked, over plain HTTP | no answer |
| speaks on port 80 what is neither HTTP nor TLS | a 400 |
| waits on port 443 for a server that speaks first | what the server says, 3 seconds late |
| sends a malformed request, `OPTIONS *`, or a method in small letters | a refusal |
| sends an upload that a site refuses (401, 413) and closes on | most often a 503 |
| asks a site that a credential is set for, and that is down | a 503 for each request, over a TLS connection that opens |
| has connections open while its runner is updated | they may be cut |

## Verify

`spin workspace egress <workspace>` lists the site as allowed, with bytes both ways, and the
owner's command works. Turn the watch off when done.

## Escalate

If the destination is in an installed policy and is still dropped, or a request
that its rule allows is refused, stop and open an issue at https://github.com/spin-stack/spin/issues with the
policy (rules only, no secrets), the `spin workspace egress` output, the watch's log lines, the
runner id from `spin workspace get` and `spin admin versions`. A workspace reaching what its
policy refuses is a security problem: follow https://github.com/spin-stack/spin/security/policy.
