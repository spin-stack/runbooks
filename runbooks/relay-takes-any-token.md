---
id: relay-takes-any-token
title: The proxy's relay takes any token
applies_to:
  alerts: [relay-takes-any-token]
  jobs: []
  events: []
  dashboards: [fleet]
severity: warning
owner: operator
last_reviewed: 2026-12-27
---

## Symptoms

**The Proxy's Relay Takes Any Token** fires when a proxy has had no key to check sessions' tokens
with for ten minutes (`relay_tokens_checked` is 0).

Nobody is refused anything: terminals, `spin ssh` and published ports go on.

## Impact

Every session into a workspace crosses the proxy's relay. Without a key, the relay cannot tell a
token the control plane made from one somebody made up, so anybody who reaches the proxy can hold
tunnels open there and fill its memory. They enter no workspace with one. A proxy that runs out of
memory ends every session it carries.

A proxy asks for the key as it starts and goes on asking. Once it has one it keeps it, whatever
happens to the control plane, until the proxy itself starts again.

## Diagnose

1. *Sessions: asked for, opened, and waits* on [Admin → Metrics](/admin/metrics?dashboard=fleet):
   when *tokens checked* went to 0. The proxy started then, or was updated.
2. Is the control plane up? If [api-errors](api-errors.md) or
   [tls-ask-unreachable](tls-ask-unreachable.md) is firing too, start there: the proxy asks the
   same control plane under the same token.
3. Read why it has none. On the proxy's machine, its journal says it as it starts and every hour,
   with the error in the same line:

   ```
   journalctl -u spin-proxy.service --since "2 hours ago" | grep "The relay takes any token"
   ```

## Fix

- **The error is a connection refused or timed out**: the control plane is down, or the way to it
  is. Bring it back, or fix the route, security group or DNS name.
- **The error is `unauthenticated`**: the proxy's token is refused. An AWS installation's proxy
  proves itself and renews its token every half hour; its journal says why it could not. A proxy
  given a token by hand needs a new one, as [tls-ask-unreachable](tls-ask-unreachable.md) says.
- **The error is `unimplemented`**: the control plane is of a release before the key. Update it to
  the proxy's release.
- **There is no error**: the control plane gives no key for the first minute and a half after it
  makes its first one. It lasts no longer than that; past it, escalate.

The proxy asks every second until it is answered, so nothing on it needs a restart.

## Verify

On the same panel *tokens checked* is 1 again, and the alert resolves.

## Escalate

If the control plane answers everything else and the proxy still has no key, open an issue at
https://github.com/spin-stack/spin/issues with the proxy's log lines, the control plane's log lines
for the same minutes, and `spin version`.
