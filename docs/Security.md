# Security and NIS2

What protects the hosts, the panel and the updates, how adminupdater supports the NIS2 Article 21 measures, and what stays with your organisation — a help for the risk analysis, not a compliance certificate.

## On the hosts

- Every consent and limit (host update and reboot, starting machines, snapshot prefixes and limits) is kept **on the host**; the panel can only ask.
- The host runs only a **gate version it approved**; only named actions cross the network, never commands.
- The panel's key entry is restricted: no shell, no forwarding, only from the panel's address.
- Hyper-V: a protected working folder (SYSTEM and Administrators only), the firewall opened for the panel's address only, guest credentials encrypted on the host.

## The panel

- A read-only, signed appliance with Secure Boot; data on a disk **encrypted and sealed to the VM's TPM**; only HTTPS (443) reachable; no shell or SSH except time-limited break-glass SSH.
- The panel runs unprivileged and sandboxed; passwords stored only as salted hashes; the SMTP and Veeam passwords never go back to the browser. Veeam over PowerShell uses a separate key that can only read.
- Roles enforced by the server; your password again for account, policy, HTTPS and update changes; **MFA for every account**; a login limit that cannot be reset.
- HTTPS-only logins, security headers, CSRF protection, server-side sessions with idle sign-out.
- An **append-only audit log with tamper detection**, forwarded to syslog/SIEM.
- Pinned host SSH keys and Proxmox certificate; results from hosts are sanitised.

## Supply chain

- Releases and appliance updates are **signed**; the appliance installs only verified updates and goes back by itself if a new version fails.
- Every release needs the owner's manual approval. Signing key fingerprints: [Keys](Keys.md).

## NIS2 Article 21(2) — what the panel provides

| Measure | How |
|---|---|
| (a) risk analysis, (e) system security, vulnerability handling | timely patching: schedules, windows around backups, snapshot first, health check and rollback, update rings, pending security fixes, alerts on overdue machines |
| (b) incident handling, Art. 23 reporting | audit log (who, what, when, from where, outcome — refusals and failed logins too), SIEM forwarding, retention 12–120 months, `adminupdater audit verify` |
| (c) business continuity | snapshots before updates, automatic rollback (except domain controllers), DR replicas of the panel left alone |
| (d) supply chain | signed releases; unsigned or older packages refused |
| (i) access control | roles, least privilege, re-authentication for changes, idle sign-out, session list |
| (j) MFA | TOTP with recovery codes for every account; Proxmox TFA accepted |
| (h) cryptography | HTTPS, signed releases, pinned certificates and host keys, encrypted guest credentials |

The [periodic PDF report](Notifications.md#periodic-report-pdf) collects evidence for (e), (c), (i)(j) and logging for each period.

## Risk analysis: what a compromised panel can do

- **It cannot:** run arbitrary code on a host, change the host's consents or limits, reboot a host or start a stopped machine without consent, delete anyone else's snapshots, send mail through a host, connect from outside the allowed address.
- **It can** (on hosts it was let into): update and reboot their machines, create and delete the panel's snapshots within the host's limits, force a rollback through a failed health check. Limit this by which hosts you let the panel into and by the host's limits.
- **Residual risks:** “Approve version” runs a script from the panel — read the printed changes first; an Administrator account is the most valuable target.

## Data protection

The panel runs entirely in your environment: no licence server, no telemetry. The vendor does not receive, store or process your data or the personal data of your users and systems and has no access to your installation, so no data processing agreement is needed. The appliance contacts github.com only to check and download its own updates. What you send to the vendor (a bug report, a log excerpt) is up to you: mask personal data first.

## For the organisation to do

1. Keep “TOTP required” on and give people the lowest roles they need.
2. Forward the audit trail to a SIEM/syslog; retention per your policy (≥ 24 months recommended).
3. Use the panel over HTTPS only; keep HTTP logins blocked.
4. `allow_power_on = off`, sensible snapshot limits, the panel-address restriction on every host; let the panel only into hosts it should manage.
5. Back up the panel VM and keep its **disk recovery key**. On a suspected compromise: stop the panel, remove the hosts in Infrastructure (or the panel's key line on the hosts by hand), check `adminupdater audit verify` and the audit trail in the SIEM.
6. Keep the automatic update running (do not leave “Pause everything” on) and approve new gate versions after reading the changes.

**See also:** [Accounts, roles and login](Accounts-roles-and-login.md) · [Infrastructure](Infrastructure-hosts-and-sites.md) · [Notifications and periodic report](Notifications.md)

---
[Contents](README.md)
