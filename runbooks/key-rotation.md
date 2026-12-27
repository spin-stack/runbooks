---
id: key-rotation
title: Rotate or revoke an installation's keys and credentials
applies_to:
  alerts: []
  jobs: []
  events: []
  dashboards: []
severity: info
owner: security
last_reviewed: 2026-12-27
---

## Symptoms

A key or credential is suspected taken (a leaked token, a runner believed compromised, a person
who left), or is due for rotation.

## Impact

A taken credential acts as whoever it belongs to until it is revoked. A runner's keys open the
disks it held for as long as those disks live: a disk's key never turns, and reading what it opens
takes the bucket, which only another runner or the control plane reaches.

## Diagnose

Find what the credential reaches, then pick its section under Fix:

- [Admin → Audit](/admin/audit): what was done with it, from where.
- `spin admin runner list`, `spin admin token list --include-used`: runners and registration
  tokens.
- `spin api-key list` (your own); [Admin → Users](/admin/users) lists each person's API keys.

## Fix

**A runner believed taken** (registered with a token): revoke it. Its credentials are deleted
and its stream is cut:

```
spin admin runner revoke <runner-id>
```

It refuses while workspaces' disks are on it; `--leave-workspaces` revokes anyway, and each of
those runs again only once its owner recovers it ([workspace-held](workspace-held.md)). An
autoscaling group's machine is given back instead ([lost-runner](lost-runner.md)). A runner
someone had a root shell on is revoked this way on its own ([host-shell](host-shell.md)).

**Runner registration tokens**: `spin admin token revoke <token-id>`. A pool's token is
re-minted on the control plane's machine with `sudo spin-controlplane registration-token ...`.

**API keys**: the owner runs `spin api-key revoke <key-id>`; an administrator revokes anyone's
on [Admin → Users](/admin/users). Keys a key delegated go with it.

**Sessions and people**: disable the person's login on [Admin → Users](/admin/users); they run
`spin logout` on a machine they still hold. A person who lost their passkeys: *Clear passkeys* on
the same page ([admin-lockout](admin-lockout.md) if no administrator can log in).

**SSH keys**: the owner runs `spin ssh-key delete <key-id>`; a guest is taken out with
`spin workspace unshare <workspace> <email>`.

**The proxy's token** (an installation whose proxy is not on AWS), on the control plane's
machine:

```
sudo spin-controlplane proxy-token --name <proxy> --revoke
sudo spin-controlplane proxy-token --name <proxy> --expires 720h
```

**The relay's key** (the proxy checks the tokens of sessions into workspaces with it; whoever holds
it can keep tunnels open on the proxy, and enters no workspace), on the control plane's machine:

```
sudo spin-controlplane secrets replace relay-key
```

No session is cut or refused. The key before stops being taken three and a half minutes later. It
refuses while the serving control plane does not seal under the newest version of the
installation's encryption key, as the re-seal below does.

**GitHub App**: its private key is never kept. Its two secrets are replaced one at a time, on
[Admin → Integrations](/admin/integrations) under *Secrets*, or from a file with a line
`clientSecret: <the client secret>` or `webhookSecret: <the webhook secret>`:

```
spin admin forge replace-secrets github --secrets <file>
```

Nobody is disconnected, and each has its order:

1. **Client secret**: make a new one on the app's page on GitHub, give it here, then delete the
   old one there. GitHub takes both until then, and is asked about the new one before it is kept.
2. **Webhook secret**: GitHub holds one, so change it there and give it here at once. What GitHub
   sends in between is refused, and may be for a minute after. Wait that minute, then send it
   again from the app's page, under Advanced > Recent deliveries.

Deleting the app is for one that is out of use: it revokes every connection at GitHub. A person
gives up their own token with `spin git disconnect github`.

**Team secrets**: replace the value at its source, then set it again from standard input:

```
spin team secret set <team> <name> --hostname <hostname>
```

**The installation's encryption key** (seals secrets in the database, and the database's password
and archive keys are derived from it). It has versions: the newest seals, every version still
named opens what was sealed under it. A suspected leak of this key is a security incident:
escalate, and rotate it as below. Check it first, on the control plane's machine:

```
sudo spin-controlplane crypto status
sudo spin-controlplane crypto verify
```

1. **Add the next version where the installation names its key.** On AWS, append it to the
   Terraform module's `encryption_key_versions` (`[1]` becomes `[1, 2]`) and apply. Each version is
   a key of its own agreed with the same KMS key; nothing new is made in KMS. The document changes,
   so the apply replaces the control plane's machine with one that seals under the new version.
   Elsewhere, make a key with `sudo spin-controlplane crypto generate-key` and give the control
   plane `SPIN_CP_ENCRYPTION_KEY="v1:<old key>,v2:<new key>"` where it reads its key, then restart
   it.
2. **Re-seal**, on the control plane's machine that now serves:

   ```
   sudo spin-controlplane crypto rotate --dry-run
   sudo spin-controlplane crypto rotate
   ```

   It refuses while the serving control plane does not seal under the newest version. That
   happens when the replacement has not finished starting, or when you ran it on the old machine.
   Wait for the new machine to serve and run it there. It also refuses a database holding values
   under a version newer than its machine names. Every run ends with *Left under older versions*:
   what is still sealed under each older version, by kind. A run with `FAILED` lines exits
   non-zero: keep the old version and escalate.
3. **Retire the old version** only when both are true:
   - a run reports `v1: none` and no failures;
   - the database's archive keeps no base backup taken before the rotation. Seven are kept, one a
     day, so wait seven days.

   A restore takes only the newest base backup. If the old version must go sooner, first take one
   with `sudo systemctl start spin-postgres-backup.service`. Older base backups then cannot be
   opened ([database-restore](database-restore.md)). Then remove the version (`[2]`) and apply,
   or drop it from `SPIN_CP_ENCRYPTION_KEY` and restart. A version removed while anything is still
   sealed under it is that data lost.

**The installation's identity key** (signs the tokens and certificates workspaces present outside
Spinbox). Rotate it with three steps:

1. Run `sudo spin-controlplane identity rotate` on the control plane's machine.
2. Apply the `identity_keys` list it prints. Old and new keys overlap: both are published, and
   new tokens are signed with the new one.
3. Run `sudo spin-controlplane identity retire <old kid>` and apply the list it prints.

Each step is in [identity-audit-failing](identity-audit-failing.md). It needs a key service: an
installation that keeps its identity key itself, in its database, refuses the rotation.

## Verify

[Admin → Audit](/admin/audit) shows each revoke. `spin admin token list` and
`spin api-key list` no longer show what was revoked. After an encryption key rotation,
`sudo spin-controlplane crypto status` marks the new version `<- current` and says every record
is under it, and `sudo spin-controlplane crypto verify` passes after the old version is retired.

## Escalate

A leaked installation key, or a runner that reconnects after a revoke, is a security problem:
report it privately through https://github.com/spin-stack/spin/security/policy with the audit
entries and `spin admin versions`.
