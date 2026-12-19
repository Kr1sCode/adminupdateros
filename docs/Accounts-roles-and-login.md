# Accounts, roles and login

Settings → **Accounts** holds one list of accounts; each has a **source** (who checks the password) and a **role** (what it may do), and every account signs in with a second factor.

## Account sources

| Source | Password checked by | Second factor |
|---|---|---|
| **Panel account** (local) | the panel (10+ characters) | the panel's **TOTP** (Aegis, Google Authenticator…) with 10 one-time recovery codes — always on |
| **Proxmox account** (e.g. `root@pam`, `anna@pve`) | the Proxmox host set in the login policy; the panel stores no password and pins that host's certificate | Proxmox TFA, or the panel's TOTP if the account has none |

Both work side by side, e.g. `root@pam` daily and a local spare account for when Proxmox is down.

## Roles

| Role | May |
|---|---|
| **Administrator** | everything: settings, accounts, hosts, schedules |
| **Operator** | checks, update now, snapshots, acknowledging failures — no settings, accounts, hosts or snapshot purging |
| **Read only** | look at everything; action buttons hidden |

The server enforces the roles. Everyone changes their own password and TOTP and manages their own sessions. At least one active administrator always remains.

## The first administrator

Created **in the installer only** (name, password, TOTP checked against the app) — see [AdminUpdaterOS](AdminUpdaterOS.md#install). There is no first-run page and no setup code. A panel without an administrator (e.g. after a factory reset) must be installed again from the `.iso`.

## Managing accounts (administrator)

- **Add account:** source, login, role, a password for a panel account. The panel shows a **TOTP activation code** once — give it to the person by another channel than the password.
- In the table: change role, new password, **Reset TOTP** (signs the account out, gives a new activation code), **Activation code** (a new one when expired), disable/enable (disabling signs out at once), delete.
- Every account or policy change asks for **your** password and TOTP code again. Everything is in the audit trail.

## Login policy (administrator)

- **Sign out after idle:** 2–100 minutes, **5** by default; a countdown with “Stay signed in” a minute before. Only your own mouse and keyboard count. A session lasts 12 h at most.
- **TOTP required for administrators and operators** (on by default): an account without a second factor can only set up TOTP until it does. Local accounts always have TOTP.
- **Activation code:** the first TOTP setup needs a one-time code (72 h) besides the password, so a stolen password alone cannot bind a phone. It comes from an administrator, the console (**1 Panel access**) or `adminupdater user enroll NAME`. The app code at sign-in has 3 tries, then the password again.
- **Proxmox host for logins:** address and port; a change shows the certificate fingerprint to confirm before it is pinned. Empty = no Proxmox accounts.
- **Audit trail → syslog / SIEM** and **retention** (12–120 months).

## My account and sessions

- **My account:** change password, set up or move TOTP to a new phone, new recovery codes (shown once). A required TOTP cannot be turned off.
- **Lost phone:** type a recovery code instead of the 6 digits (each works once), or ask an administrator to reset TOTP.
- **Sessions:** where and when you are signed in; end any, or “Sign out my other sessions”. Administrators see all accounts' sessions.

## Audit trail

An append-only log with tamper detection: sign-ins (failed and blocked too), sign-outs and expiries, re-authentication, account and policy changes, refusals, rejected cross-site requests and every panel action. Never trimmed before its retention ends; copied to local syslog and, if set, to a remote server (UDP or TCP). View and integrity: Settings → Accounts → Audit trail, or `adminupdater audit verify`.

## Logging in over HTTP

Passwords are accepted over HTTPS only (directly or through a trusted proxy). Older setups without HTTPS keep working until an administrator switches it in Settings → Connection; in an emergency `adminupdater tls allow-http on` over break-glass SSH.

## Emergency access

- Console → **1 Panel access**: set a new password or issue a new TOTP activation code for an account.
- Over break-glass SSH as root: `adminupdater user list`, `user add NAME [--role …] [--source local|pve]`, `user passwd`, `user totp-off` (prints a new activation code), `user enroll NAME`, `user role NAME admin`, `user enable`, `auth policy --idle 10 --require-totp off`.

When updating to 3.5, the old settings became accounts by themselves (allowed Proxmox users and local accounts → Administrator role); nobody lost access.

**See also:** [AdminUpdaterOS](AdminUpdaterOS.md) · [Security and NIS2](Security.md) · [Troubleshooting](Troubleshooting.md)

---
[Contents](README.md)
