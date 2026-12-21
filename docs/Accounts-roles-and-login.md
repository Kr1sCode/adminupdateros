# Accounts, roles and login

Settings → **Accounts** lists everyone who can sign in to the panel. Each account has a **source** (who checks the password) and a **role** (what it may do). Every panel account, and every Proxmox administrator or operator, signs in with a second factor (read-only Proxmox accounts are not required to).

## Account sources

| Source | Password checked by | Second factor |
|---|---|---|
| **Panel account** (local) | the panel (at least 10 characters) | an authenticator app (TOTP, e.g. Aegis, Google Authenticator) plus one-time recovery codes — always on |
| **Proxmox account** (e.g. `root@pam`, `anna@pve`) | the Proxmox host set in the login policy; the panel stores no password | Proxmox TFA, or the panel's TOTP if the account has none — required for administrators and operators while “TOTP required” is on; not required for read-only accounts |

You can use both, e.g. `root@pam` every day and a local spare account for when Proxmox is down.

## Roles

| Role | May |
|---|---|
| **Administrator** | everything: settings, accounts, hosts, schedules |
| **Operator** | checks, update now, snapshots, acknowledging failures — no settings, accounts, hosts or snapshot purging |
| **Read only** | view everything; action buttons are hidden |

Everyone can change their own password and TOTP and manage their own sessions. The panel always keeps at least one active administrator.

## The first administrator

The first administrator is created **in the installer only** — see [AdminUpdaterOS](AdminUpdaterOS.md#install). A panel with no administrator (e.g. after a factory reset) must be installed again from the `.iso`.

## Add or change an account (administrator)

1. Settings → Accounts → **Add account**: choose the source, login and role; for a panel account set a password.
2. The panel shows a **TOTP activation code** once. Give it to the person by a different channel than the password.
3. The person signs in with the password and the activation code, then sets up the authenticator app.

In the accounts table you can also change the role, set a new password, **Reset TOTP** (signs the account out and gives a new activation code), issue a new **Activation code** if the old one expired, disable/enable (disabling signs out at once) and delete.

Every change to accounts or the login policy asks for **your** password and TOTP code again and is recorded in the audit trail.

## Login policy (administrator)

- **Sign out after idle:** 2–100 minutes (default 5). A countdown with “Stay signed in” appears shortly before.
- **TOTP required for administrators and operators** (on by default): an account without a second factor can only set up TOTP until it does.
- **Activation code:** the first TOTP setup needs a one-time code besides the password, so a stolen password alone is not enough. The code expires after 72 hours; issue a new one if needed.
- **Proxmox host for logins:** address and port. When you change it, compare the certificate fingerprint shown with the one on the host before you confirm. Leave empty if you do not use Proxmox accounts.
- **Audit trail → syslog / SIEM** and **retention** (12–120 months).

## My account and sessions

- **My account:** change your password, set up TOTP or move it to a new phone, generate new recovery codes (shown once).
- **Lost phone:** type a recovery code instead of the 6 digits (each code works once), or ask an administrator to reset your TOTP.
- **Sessions:** see where you are signed in, end any session or use “Sign out my other sessions”. Administrators see the sessions of all accounts.

## Audit trail

The audit trail records sign-ins (including failed and blocked ones), sign-outs, account and policy changes, refused actions and every action in the panel. Entries are only ever appended; a hash chain shows when an entry was changed. Someone with full access to the appliance could rewrite the whole file, so forward the trail to your SIEM for evidence that cannot be altered. It is kept for the retention period you set and can be forwarded to your syslog/SIEM server.

View it and check its integrity in Settings → Accounts → **Audit trail**, or with `adminupdater audit verify`.

## Signing in over HTTP

Passwords are accepted over HTTPS only (directly or through a trusted reverse proxy). Older installations without HTTPS keep working until an administrator switches to HTTPS in Settings → Connection. In an emergency: `adminupdater tls allow-http on` over break-glass SSH.

## Emergency access

- Console → **1 Panel access**: set a new password or issue a new TOTP activation code for an account.
- Over break-glass SSH as root: `adminupdater user list`, `user add NAME [--role …] [--source local|pve]`, `user passwd`, `user totp-off` (prints a new activation code), `user enroll NAME`, `user role NAME admin`, `user enable`, `auth policy --idle 10 --require-totp off`.

**See also:** [AdminUpdaterOS](AdminUpdaterOS.md) · [Security and NIS2](Security.md) · [Troubleshooting](Troubleshooting.md)

---
[Contents](README.md)
