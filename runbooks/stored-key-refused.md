---
id: stored-key-refused
title: After an upgrade, the control plane refuses a key the installation stored
applies_to:
  alerts: []
  jobs: []
  events: []
  dashboards: []
severity: info
owner: operator
last_reviewed: 2026-12-12
---

## Symptoms

After an upgrade the control plane does not start, and every start ends with one of:

- `the workload identity key: identity: the key's public half is not an ECDSA P-384 key`
- `the egress CA: egressca: the root's key is not an ECDSA P-384 key`
- `kms:DeriveSharedSecret` ... `AccessDenied`, from a control plane of the release being
  replaced

The control plane reports one refusal per start. Fixing one can reveal the next. TODO: one
refusal that lists all of them, and a command for each
(https://github.com/spin-stack/spin/issues/3048).

## Impact

Nothing in Spinbox works: no sign-in, no workspace starts. Workspaces that were running keep
running.

## Diagnose

On the control plane's machine (its Session Manager shell):

```
sudo journalctl -u spin-controlplane -n 50 --no-pager
```

Find which machine this is. While an instance refresh runs, the group holds the old release's
control plane next to the new one:

```
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names <control plane group> \
  --query 'AutoScalingGroups[].Instances[].[InstanceId,LaunchTemplate.Version,LifecycleState]'
```

## Fix

Fix the refusals in this order. Run each one on the new release's machine, not on the old one.

**The old release's control plane** (`AccessDenied` on `kms:DeriveSharedSecret`). The key trusts
only the new release's builds, so this machine can no longer open the database. It keeps
restarting and contends for leadership. Take it out:

```
aws autoscaling terminate-instance-in-auto-scaling-group --instance-id <old instance> \
  --no-should-decrement-desired-capacity
```

TODO: the upgrade should not leave it there
(https://github.com/spin-stack/spin-terraform-aws/issues/193).

**The identity key.** The volumes bucket keeps it in `identity/issuer.json` and `identity/keys/`,
under object lock, and its policy denies deleting it to everyone, even from inside the VPC.
Deleting it makes the control plane create a new one. Every token and certificate it signed
stops being trusted, so workspaces must be restarted to get new ones. As the account's
administrator, from outside the VPC:

1. Save the bucket's policy:
   `aws s3api get-bucket-policy --bucket <volumes bucket> --query Policy --output text > policy.json`.
2. Remove it: `aws s3api delete-bucket-policy --bucket <volumes bucket>`.
3. Delete every version under `identity/issuer.json`, `identity/keys/` and `identity/x509-ca/`
   with `aws s3api delete-object --bucket <volumes bucket> --key <key> --version-id <version>
   --bypass-governance-retention`. List them with `aws s3api list-object-versions --prefix`.
   Delete the delete markers as well.
4. Put the policy back:
   `aws s3api put-bucket-policy --bucket <volumes bucket> --policy file://policy.json`.

Do not skip step 4. Without the policy, anything in the account can write the bucket.

**The egress CA.** Delete the stored one in the database. The control plane makes a new one on
its next start:

```
sudo /usr/libexec/postgresql18/psql -h /run/spin-postgres -U spin spin \
  -c "DELETE FROM installation_secrets WHERE name = 'egress_ca'"
```

It must print `DELETE 1`. `DELETE 0` means this is not the machine whose database the control
plane opens. Workspaces trust the new CA from their next start.

Then restart: `sudo systemctl restart spin-controlplane`.

## Verify

`sudo journalctl -u spin-controlplane -f` shows the control plane leading, with no refusal. The
group lists only the new release's instances, `InService`. Signing in works.

## Escalate

If a refusal names a key that is not in this runbook, or the control plane still refuses after
the fixes above, open an issue at https://github.com/spin-stack/spin/issues. Include the
refusal's log line and the release both machines run.
