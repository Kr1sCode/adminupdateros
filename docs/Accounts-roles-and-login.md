# Accounts, roles and login

The panel has **one list of accounts** (Settings → **Accounts**). Each account has a **source** — who checks the password — and a **role** — what it may do.

### Account source

- **Panel account** (local): a password (10+ characters, PBKDF2) and TOTP from any app (Aegis, Google Authenticator…) with 10 one-time recovery codes. The only source without Proxmox — e.g. Hyper-V hosts only and the panel in Docker.
- **Proxmox account**: the name with its realm exactly as in Proxmox (e.g. `root@pam`, `anna@pve`). The password (and TFA, if set in Proxmox) is checked by the Proxmox host set in the Login policy; the panel stores no password, and that host's certificate is pinned (a password never goes to another server). An account without TFA in Proxmox can have the **panel's TOTP** (with recovery codes) — after the Proxmox password the panel then asks for its code.

Both sources work side by side — e.g. `root@pam` for daily work and a local spare account for when Proxmox is unreachable.

### Roles

- **Administrator** — everything: settings, accounts, host access, schedules.
- **Operator** — update checks, update now, snapshots, acknowledging failures; no settings, accounts, hosts or snapshot purging.
- **Read only** — the whole panel to look at, no changes (action buttons are hidden).

Permissions are checked by the server, not just the interface. Everyone, whatever the role, changes their own password and TOTP and manages their own sessions. At least one active administrator always remains.

### Managing accounts (administrator)

- **Add account**: source, login, role, and a password for a panel account. The panel shows a **TOTP activation code** once — give it to the person by another channel than the password (in person, by phone). They enter it when setting up TOTP for the first time.
- In the table: change the role, a new password (panel account), **Reset TOTP** (e.g. after a lost phone — the account is signed out and you get a new activation code), **Activation code** (a new one when the old one expired), disable/enable, delete. A disabled account is signed out at once.
- Every change of accounts and policy asks for **your** password (and TOTP code) again — a taken-over open session is not enough. Everything is logged (audit).

### Login policy (administrator)

- **Sign out after idle**: 2 to 100 minutes, **5** by default. A minute before, a countdown window appears in the middle of the screen with a “Stay signed in” button. Only your activity counts (mouse, keyboard) — the panel's automatic refresh does not keep the session, and the session also ends on the server. Working in one tab keeps the other tabs. A session lasts 12 h at most.
- **TOTP required for administrators and operators**: an account without a second factor can only set up the panel's TOTP (with 10 recovery codes) after signing in — the rest of the panel is locked until then. A Proxmox account with TFA in Proxmox meets the policy with it; a Proxmox account without TFA gets the panel's TOTP. Local accounts (e.g. a Hyper-V-only fleet) **always** have TOTP — any role, whatever this policy says; the first sign-in ends with setting up TOTP and saving the recovery codes. The policy is on by default.
- **Activation code**: the first setup of a required TOTP needs a one-time activation code (valid 72 h) besides the password — a password alone, e.g. a stolen root@pam password, is not enough to bind someone's phone. The code comes from a panel administrator (when creating the account, resetting its TOTP or with the “Activation code” button), the installer (at the end), the first-run page or the panel console: `adminupdater user enroll NAME`. Before TOTP is set, a session can only set it up (no password change, no sessions list); afterwards it gets a new session id. The app code at sign-in has 3 attempts, then the password again.
- **Proxmox host for logins**: address and port; when it changes the panel shows the certificate fingerprint to confirm and only then pins it. Empty = no Proxmox accounts.
- **Audit trail → syslog / SIEM** and **retention** (12–120 months) — see below.

### My account and sessions

- Settings → Accounts → **My account**: change the password, turn TOTP on (you get 10 recovery codes — shown once), new codes, move TOTP to a new phone (a mandatory TOTP cannot be turned off; after losing the phone use a recovery code or ask an administrator to reset it — you then set it up at the next sign-in).
- Lost phone: at login type a recovery code instead of 6 digits; each works once.
- **Sessions**: where and when you are signed in (address, browser, last activity); end any of them or “Sign out my other sessions”. An administrator sees every account's sessions.

### Audit trail

A separate, append-only file; each record holds the hash of the previous one, so changing, inserting or deleting a record breaks the chain. It records: logins (failed and blocked ones too), sign-outs and session expiries, re-authentication, account and policy changes, refusals for missing rights, cross-site requests turned away and every action in the panel. Never trimmed (gzip archives, removed after the retention period); a copy goes to the local syslog and — when set — to a remote server (UDP or TCP). View and chain state: Settings → Accounts → Audit trail; in the container `adminupdater audit verify`.

### Logging in over HTTP

Passwords are accepted over HTTPS only (directly or through a trusted proxy); the exception is the appliance itself. Older panels without HTTPS and without a proxy keep working after the update until an administrator switches it in Settings → Connection. Emergency, in the container: `adminupdater tls allow-http on`.

### Installing and upgrading

- The first administrator is created on the first-run page with the one-time setup code from the VM console (Panel access); TOTP is required from the start.
- When updating to 3.5 the old settings become accounts by themselves: allowed Proxmox users (e.g. `root@pam`) → Proxmox accounts with the Administrator role, local accounts → panel accounts with the Administrator role. Nobody loses access.
- In an emergency: VM console → Panel access (a new password or a new TOTP activation code for an account); with break-glass SSH, as root: `adminupdater user list`, `user add NAME [--role …] [--source local|pve]`, `user passwd`, `user totp-off` (prints a new activation code), `user enroll NAME`, `user role NAME admin`, `user enable`, `auth policy --idle 10 --require-totp off`.

---
← [Infrastructure: hosts and groups](Infrastructure-hosts-and-sites.md) · [Contents](README.md) · [Notifications](Notifications.md) →
