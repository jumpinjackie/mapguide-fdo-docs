# Security advisory: saved MapGuide credentials are recoverable

**Audience:** MapGuide Open Source administrators, and anyone who stores or shares `.mgp` packages.
**Status:** MapGuide Open Source 4.0.1 adds the per-install internal server credential and binds the
server ports to loopback on a default single-host install. The stored-credential encoding is not
fixed yet; this is the interim guidance.
**Date:** 2026-12-16

## TL;DR

**Is this a problem for me?** For a default single-host install where the administrator controls the
files, the practical risk is **low**: nobody outside that boundary can decode the stored values. It
is **high** if a `.mgp`, repository copy or backup leaves the administrator's control. Every
version, including 4.0.1, uses the same public fixed key for the local MapGuide user passwords
(including the administrator) and for any saved feature-source or proxy password, and there is no
setting that turns this off. What varies is who can reach the stored values and what they unlock.

| If this is true of your site | Why it is a problem | Do this first |
|---|---|---|
| A `.mgp` with saved credentials has left your control | The credentials in it are already disclosed | Rotate them now |
| Ports 2810, 2811, 2812 are reachable from another host | The internal transport is plain TCP, so credentials can be captured in transit; before 4.0.1 the public internal server credential also allows maintenance operations | Firewall the ports; a default single-host install in MapGuide Open Source 4.0.1 binds loopback |
| Repository files or backups are readable by more than the MapGuide service account | Every saved credential and local user password, including the administrator, is recoverable from a copy | Restrict access and rotate |
| You save feature-source or proxy passwords for privileged or reused accounts | The password is stored in the resource metadata, encoded with the public key; a repository copy, backup or `.mgp` exposes it | Least privilege and a unique password |
| None of the above | Exposure is limited to a host compromise or a copy of the repository | Apply the actions below |

**Start with:** stop exposing the server ports, treat `.mgp` packages as secrets, protect repository
files and backups, and rotate saved passwords. Quick checks and the full list are below.

## How severe is it?

The key being public means the stored value is not protected by the codec. What decides the severity
is who can reach the stored values:

| Your deployment | Severity |
|---|---|
| Default single-host 4.0.1 install (server ports on loopback, web tier on HTTPS), with `.mgp`, repository files and backups kept to the administrator | **Low** — no path from outside; only the administrator or the host account can decode |
| The same, but a copy of a `.mgp`, repository or backup can leave the administrator's control | **High** — anyone holding the copy can decode it offline |
| Distributed install (a non-loopback `MachineIp`), or an earlier version with reachable ports 2810–2812 | **Medium–High** — plain TCP exposes the session and the credential blob to a network attacker; before 4.0.1 the public internal credential also allows maintenance operations |
| A MapGuide Administrator you do not trust with database passwords | **Medium** — a MapGuide Administrator can export a package (`MakePackage`) or read user resource content and decode the stored passwords with the public key |

Two limits are worth stating plainly:

- The codec does not protect credentials from a MapGuide Administrator or from a host compromise.
  A MapGuide Administrator can export a feature source as a package and read user resources; a host
  compromise reads the repository directly. Neither is fixed by keeping files away from outsiders.
- On a distributed install the plain-TCP transport is the live risk even when every file is
  controlled: the session id travels unencoded and the credential blob is decodable with the public
  key. The 4.0.1 loopback bind removes it for the default single-host install only.

## What the problem is

MapGuide saves feature-source and proxy passwords, and local MapGuide user passwords, using a fixed
key that is present in the public source code and in every shipped binary. It is obfuscation, not
encryption: anyone who has the software and a copy of the stored value can decode the password.

Versions before 4.0.1 also contain a hardcoded internal server-to-server username/password. It is
used for a small set of maintenance operations and is likewise public. MapGuide Open Source 4.0.1
replaces it with a per-install credential file.

## What an attacker needs

Any one of these is enough:

- a `.mgp` package that was exported with saved credentials;
- a copy of the repository files or a backup;
- network access to the MapGuide server ports 2810, 2811 or 2812, if they are reachable (in 4.0.1 a
  default single-host install binds them to loopback).

They do **not** need a MapGuide login, administrator access, or the server itself.

## What an attacker can do

- Recover the database or remote-service username and password behind a feature source, and connect
  to it directly.
- Recover local MapGuide user passwords, including the administrator password, from a site-repository
  copy, and log in.
- On versions before 4.0.1, with the public internal server credential, invoke a few maintenance
  operations (deregister servers, change service flags, clear caches), mainly causing outages or
  tampering. This one does not by itself expose data.

## Do this now

**Today**

1. **Do not expose the MapGuide server ports.** In MapGuide Open Source 4.0.1, a default single-host
   install binds them to loopback when `MachineIp` is `127.0.0.1` or `::1`; verify with the check
   below. On earlier versions, or when the server still listens on `0.0.0.0`/`::` (a distributed
   install, or a non-loopback `MachineIp`), use a host firewall or container network so that 2810,
   2811 and 2812 are reachable only from the web tier and other MapGuide servers. In Docker/Podman,
   keep the server on a private network and publish only the web tier's HTTPS port.
2. **Treat every `.mgp` as a secret.** Do not email, post, or commit packages that contain saved
   credentials. If you must share one, re-export it from a resource that has no saved credentials.
3. **Protect repositories and backups.** Use a dedicated service account, restrict directory
   permissions, and encrypt backups. Do not put them on shared or world-readable storage.

**This week**

4. **Rotate the affected passwords.** Change saved feature-source/proxy passwords and local MapGuide
   user passwords. Give the saved accounts only the access they need, and do not reuse those
   passwords for operating-system or database administration.
5. **Limit where the saved accounts can be used.** If possible, allow database connections only from
   the MapGuide host. A stolen password is much less useful if it cannot be used from elsewhere.
6. **Save less.** Prefer prompting for credentials at runtime or using integrated authentication,
   and avoid saving credentials in feature sources where you can.

**Ongoing**

7. **Watch for the signs.** Alert on access to repository files or backups, `.mgp` files leaving your
   environment, and unexpected database logins. In the server's admin/authentication logs, alert on
   the internal username `2ACd2Gh2N2OqU` in versions before 4.0.1, on repeated
   internal-authentication failures in 4.0.1 and later, and on `RegisterServicesOnServers`,
   `UnregisterServicesOnServers`, and `NotifyResourcesChanged`.
8. **Apply vendor updates when available.** MapGuide Open Source 4.0.1 already replaces the internal
   server credential and binds loopback on a default single-host install. If you run multiple
   MapGuide servers, the replacement internal credential must be identical on every server; copy
   the generated credential file to each one.

## Do not do this

- Do not rely on the "encrypted" label in logs, UI, or documentation. Treat saved credentials as
  plaintext secrets.
- Do not assume the encoding separates duties: a MapGuide Administrator can export a feature source
  as a package and decode the stored password with the public key.
- Do not expose the server ports "because the traffic is encrypted". The internal connection is
  plain TCP; the credential encoding does not protect it.

## Quick checks

Linux commands are shown; use the equivalent on Windows (for example `netstat -ano | findstr :2811`
and PowerShell `Select-String`).

- Do any packages contain saved credentials?
  `unzip -l package.mgp | grep -E 'MG_USER_CREDENTIALS|MG_PROXY_CREDENTIALS'`
- Are the server ports listening on all interfaces?
  `ss -ltn | grep -E ':(2810|2811|2812)\b'`
  (`127.0.0.1` or `::1` means loopback-only, which is what 4.0.1 does for a default single-host
  install; `0.0.0.0` or `::` means they are reachable on every interface and you still need the
  firewall/network rule.)
- Is the old internal username in the logs (versions before 4.0.1)?
  `grep -R '2ACd2Gh2N2OqU' <server-install>/Logs`

## If you think you were exposed

Rotate the affected database, proxy and MapGuide user passwords immediately, invalidate sessions,
and review the logs and load-balancer configuration for changes. Assume any password stored in an
exposed package or backup is compromised.

