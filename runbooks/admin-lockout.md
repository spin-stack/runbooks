---
id: admin-lockout
title: No administrator can log in
applies_to:
  alerts: []
  jobs: []
  events: []
  dashboards: []
severity: info
owner: security
last_reviewed: 2026-12-29
---

## Symptoms

Nobody can reach the Admin pages: every administrator is disabled, demoted, deleted, or logs in
through an identity provider that is disabled or gone. Or they log in, and *Administration* asks for
a passkey they do not have: a login administers only once its person's passkey has proven it.

The control plane refuses any change that would cause this: the database keeps an administrator
who can log in (an instance admin, not disabled, with a password or whose last login was
through an enabled installation identity provider), and the dashboard greys out such actions on
[Admin → Users](/admin/users) and [Admin → Security](/admin/security) with the reason. A lockout
still happens from outside the API: a database restored from before, or an edit nobody reviewed.

## Impact

Workspaces keep running and people keep working, but nobody can administer the installation:
no runners, settings, users, jobs or approvals. There is no break-glass in the API by design: the
way back is on the control plane's machine.

## Diagnose

1. If somebody is an administrator still, and cannot log in, or has no passkey, or lost every one,
   give them a link to log in with. On the control plane's machine:

   ```
   sudo spin-controlplane bootstrap-password --for <email> --clear-passkeys
   ```

   It prints a link that logs them in once, proven, in any browser, within ten minutes: run it again
   then. Leave `--clear-passkeys` out if they still have their passkeys. The installation's first
   administrator logs in with a password: it stops working and their logins end as the command runs,
   and they choose another with the link. If the link runs out first, only the command lets them back
   in. In that login they add a passkey in [Settings → Passkeys](/settings/keys). Stop here if that
   works.

   A release from before the links made a one-time password with this command. One that nobody had
   used opens nothing after the update, and where it was the first administrator's, their logins
   ended too: run the command for a link.
2. If the installation's first administrator never chose their own password, that account still
   logs in. On the control plane's machine:

   ```
   sudo spin-controlplane bootstrap-password --user
   sudo spin-controlplane bootstrap-password
   ```

3. Otherwise open the database. `controlplane database exec` is what the database's unit runs,
   not a shell; the shell is the machine's psql over the database's own socket, as root:

   ```
   sudo /usr/libexec/postgresql18/psql -h /run/spin-postgres -U spin spin
   ```

   Who is an administrator, and how they log in:

   ```
   SELECT id, email, disabled, identity_provider_id, last_login_at
     FROM users WHERE 'security_admin' = ANY(instance_roles);
   SELECT id, name, provider_type, enabled
     FROM identity_providers;
   ```

## Fix

Change as little as gets one person back in, in one of these ways, then do the rest from the
dashboard:

- **The installation's identity provider was disabled**: enable it again.

  ```
  UPDATE identity_providers SET enabled = true WHERE id = '<provider-id>';
  ```

- **Make an administrator of somebody who logs in through an enabled provider**:

  ```
  UPDATE users SET instance_roles = ARRAY['operator', 'security_admin', 'auditor'] WHERE email = '<email>';
  ```

  Without a passkey of theirs their login administers nothing yet: do step 1 of *Diagnose* for them.

- **An administrator was disabled by mistake**:

  ```
  UPDATE users SET disabled = false, disabled_at = NULL, disabled_reason = NULL
   WHERE email = '<email>';
  ```

These writes are not in the audit log; the making of a link is. Write down what you changed, when
and why, and give it to whoever owns security for the installation.

## Verify

The person logs in, proves the login with their passkey where *Administration* asks for it, and opens
[Admin → Users](/admin/users). The database's own rule holds again:

```
SELECT installation_has_an_admin_way_in(NULL, NULL);
```

answers `t`. Then make a second administrator, so one person's slip cannot do this again.

## Escalate

If none of these gets anyone in, or the database refuses the update, stop. Do not delete users
or providers. Bring the two `SELECT` results (with emails removed if you post them), the
installation's release (`spin version` from any CLI that still reaches it), and open an issue at
https://github.com/spin-stack/spin/issues. If the lockout came from somebody acting on purpose,
treat it as a security incident and follow https://github.com/spin-stack/spin/security/policy.
