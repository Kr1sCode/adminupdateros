# Changelog

**Version numbers start with `0.` since 0.3.5.1** (pre-1.0). Earlier releases were renumbered: 3.0.0 → 0.3.0.0, 3.0.1 → 0.3.0.1, 3.1.0 → 0.3.1.0, 3.1.1 → 0.3.1.1, 3.4.2 → 0.3.4.2, 3.4.3 → 0.3.4.3, 3.5.0 → 0.3.5.0.

Full notes and images: [Releases](https://github.com/Kr1sCode/adminupdateros/releases). From 0.4.0 on, releases are AdminUpdaterOS system images (one version number for the system and the panel, OpenPGP-signed checksums); the appliance installs only signed images. Earlier releases (0.4.0.4 and older) were panel packages signed with Ed25519.

## 0.7.4 — 2026-12-19
- **The panel ships compiled**: the appliance image no longer carries the panel in a readable form. Behaviour is unchanged; the whole test suite also runs against the compiled panel on every change.
- **Documentation** restructured: 17 English/Polish page pairs in five categories (Start, Daily work, Administration, Security and compliance, Help), shorter pages, current for this version. The panel's Documentation page links to them and keeps Getting started and Troubleshooting available offline.

## 0.7.3.1 — 2026-12-19
- **Periodic report (PDF)** — Settings → Notifications → Periodic report: what was updated (per machine and ring), what failed or was held back and why, pending security fixes, sign-ins and the audit-log chain, and NIS2 art. 21 evidence. **Download now** for a chosen period (previous/this month, previous week, last 7/30 days), or have it **e-mailed** monthly or weekly on a chosen day and hour, to its own recipients, with the company or client name on it, in Polish or English. Generated on the appliance (reportlab and DejaVu fonts are now part of the image).
- **Notifications** moved under Settings in the menu.
- **Needs attention** moved from the dashboard to **Events** (the menu count follows); the dashboard's latest-events list is gone — Events has everything.
- **Events**: filters by result, node and a date range, “Clear filters”, a column chooser and drag-to-resize columns, a clearer CSV export button.

## 0.7.3 — 2026-12-18
- **Security fixes among pending updates** (offline — no CVE database, nothing leaves the appliance). Debian and Ubuntu: by the *-security origin of each package; Windows: by the update titles (Defender definitions counted apart). Alpine, Arch and Fedora/RHEL do not mark security fixes in their lists: shown as unknown, never guessed. Kernel updates are marked (they need a reboot).
- Machines: a shield count and a kernel mark in the Pending column, a **Security** filter; the machine page lists the security fixes first. Dashboard: the security count on the Pending tile; Needs attention lists monitored-only machines with security fixes and machines whose next update is more than 7 days away.

## 0.7.2 — 2026-12-18
- **Update rings: Test → Pilot → Production.** Each machine's policy (also the bulk edit) has a ring; the default is Production, so nothing changes until you place machines in Test or Pilot. A scheduled update in a higher ring waits until a machine of a lower ring was updated successfully at least N hours ago (Settings → “Delay between update rings”, default 24 h; the success must be from the last 7 days). A failed update in a lower ring holds the higher rings until you acknowledge it. “Update now” never waits. Held-back machines carry a “waits for a ring” tag with the reason, appear in Needs attention and are logged at most every 6 hours.

## 0.7.1 — 2026-12-18
- **First steps wizard** extended: on the appliance a network and clock check (DNS, HTTPS to GitHub, time sync) with the console hint when DNS is missing; **the first test update** of one machine right from the wizard (snapshot before, health test after), followed on the page until it ends; **notifications** with a test e-mail; a progress bar (“4 of 6 steps”) and a closing **self-test**: “everything works” or a list of what is left, including critical items from Needs attention. Steps are read from the panel's data, so the wizard can be left and resumed.
- The dashboard shows **“First steps: N of 5”** to the administrator until the wizard is finished or hidden.

## 0.7.0 — 2026-12-18
- **Needs attention** at the top of the dashboard: one list of what needs a human — failed runs, machines without a successful update for 30 days, failed checks, a missing QEMU Guest Agent, stopped machines with a schedule, no fresh backup, hosts with a changed host key or a refused panel key, Veeam sources that stopped answering, a rolled-back panel update, e-mail not set up, the licence. Each item: **Open**, **Acknowledge** (a failed run), **Check again**, **Ignore for 7 days** (recorded in the audit; hidden items come back with one click).
- **A calmer technical log**: repeats are folded into one line per hour with a count (never results of different machines, never admin actions); connection and scan problems are logged when they start and when they end; the default view shows errors, warnings and admin actions.
- Inventory: a scan that sees the machines but no backups (a backup job of the whole cluster, a slow PBS listing) is no longer thrown away every minute — the last known backup facts are kept.

## 0.6.0 — 2026-12-18
- **Documentation page**: a short overview and links to every chapter of this documentation on GitHub; “Getting started” and “Troubleshooting” stay in the panel for machines without internet.
- **Report a bug** (Technical log): opens a new GitHub issue with the panel version filled in, and copies a log excerpt with IP addresses, host names, accounts, domains and e-mails masked. The panel sends nothing; you review the issue and send it from your own GitHub account.
- Installer and console: the author's site on the right of the top bar.

## 0.5.9 — 2026-12-18
- **Veeam gate script**: pasted once in PowerShell as Administrator on the VBR server. It installs the OpenSSH server if missing, opens port 22 for the panel's address only, saves the read-only reader and one restricted key entry (the reader only, no shell, from the panel only), prints OK or the reason for every step, test-reads the jobs and shows the host key fingerprint. The panel detects its own address from the route to the VBR server.
- Installer and console: black and grey with green highlights instead of blue.
- Technical log: the Retention card is half as wide.

## 0.5.8 — 2026-12-18
- **Empty host groups are hidden.** An appliance that manages only Hyper-V no longer shows an empty “AdminUpdaterOS” group in the host switcher; the first host of any platform takes a fresh install's empty default group.

## 0.5.7 — 2026-12-18
- **The administrator is created in the installer only**: account, password and TOTP (QR code on the screen, the code from the app is checked). It cannot be skipped, and the panel has no first-run page in the browser any more.
- **English only** in the installer and on the console (the console font on Hyper-V has no Polish letters).
- The installer and the console refuse the network and the broadcast address of a subnet (e.g. .39 in a /29).

## 0.5.6 — 2026-12-18
- **Hyper-V: the first start no longer hangs** at “Preparing the encrypted data disk”. The start-up image now carries the Hyper-V drivers (VM bus, SCSI disk, network, keyboard), so the system finds its own disk. Tested end to end on Hyper-V (Generation 2, TPM on, Secure Boot off). A machine without a TPM gets a clear message instead of a bare cursor.

## 0.5.5 — 2026-12-18
- **Hyper-V: Secure Boot off, the TPM on.** The image is signed with the project's own Secure Boot key, which the Hyper-V Microsoft templates reject (“The image's hash and certificate are not allowed”). The installer now says so on its first screen and stops when the machine has no TPM 2.0 (without one the installed system cannot start). See [AdminUpdaterOS](AdminUpdaterOS.md) and [Troubleshooting](Troubleshooting.md).
- **Installer**: English by default; the console font is loaded again once the display driver is up (Polish letters were garbled on Hyper-V).
- **In-panel help** rewritten for 0.5.x: backups (Veeam), e-mail notifications, the technical log, the automatic self-update, groups by cluster, the add-host wizard.
- A rolled-back self-update sends an e-mail alert; leftovers removed (the per-host recipients field, the new-site dialog).

## 0.5.4 — 2026-12-18
- **E-mail sent by the panel itself** over an SMTP server set in the panel (server, port, STARTTLS / SSL-TLS / none, login, sender, recipients), with what and when to send and **Send a test**. Hosts no longer send mail. New alerts: a host lost and back, the panel's own update. See [Notifications](Notifications.md).
- **Technical log** is its own page (Settings → Log): search by words or `/regex/`, level, dates, export, retention by days and MB, trimmed daily. See [Technical log](Technical-log.md).
- Machine and host tables: **column chooser (☰)** and drag-to-resize; the machine list reaches the footer. The Proxmox hosts page lists every host at once; Hyper-V hosts are always in the menu.
- Groups shown by cluster or host name everywhere; the panel's own VM is tagged **appliance** (no missing-agent warning); the panel's SSH key moved into a folded advanced section; a tidier Settings page; the "Next run" tile opens that machine.
- A failed snapshot "snapshot feature is not available" gets a hint: a host-directory mount point or storage without snapshots ([Troubleshooting](Troubleshooting.md)); Settings → Version: a "rebooting" state left from before the last boot no longer keeps spinning.
- Fixes: the self-update never reinstalls a rolled-back version and reboots only when no batch runs; a host joins its cluster's group only right after being added and only if that cluster lists it; e-mails go out in the background (a dead SMTP server never stalls jobs); the host-down alert fires once per outage; Veeam: one-day schedules over PowerShell, manual matches used by the live check, "everything on the site" limited to the job's own groups.

## 0.5.3 — 2026-12-18
- **No sites to manage**: the add-host wizard asks only for the address and the way in; hosts are grouped by their Proxmox cluster automatically and shown by the cluster name (or the host's name). See [Infrastructure: hosts and groups](Infrastructure-hosts-and-sites.md).

## 0.5.2 — 2026-12-18
- **One dark look**; the colour templates and the light / dark / system switch are gone; the login and setup pages match.
- Add host: two ways in sight — **download and paste a script on the host** (recommended; the host need not reach the panel) or the root login and password; the short fetch-from-panel command moved under "Other ways"; the ways in are shown right away and the host key is fetched by itself and confirmed once.
- "Fetch the host key" shows that it is connecting (up to 20 s) and keeps the error in the wizard with what to check.
- **New machines go straight into the schedule** by default (Settings and each host can still say "monitor only").
- Pending column: a check without an answer is retried within the hour, not the next day.

## 0.5.1 — 2026-12-18
- **AdminUpdaterOS updates itself**: an hourly check on GitHub, the new version installed right away into the other A/B slot, the reboot at a quiet moment (no host batch, no slot 30 min ahead / 15 min behind); "Pause everything" pauses it. The install and reboot buttons are gone; Settings → Version shows the state. See [Updating the panel](Updating-the-panel.md).

## 0.5.0 — 2026-12-18
- **Veeam over PowerShell / SSH** — every edition, Community Edition included: a one-time install command on the VBR server, a separate panel SSH key that can run only a read-only script.
- Veeam REST checked against VBR 13.2: "after job" chains, Proxmox jobs' machines read from their backups, Hyper-V objects matched by VMId, "every N days" schedules, the Backup Viewer role is enough; Community Edition's "License restrictions apply" gets a clear message.

## 0.4.6 — 2026-12-17
- Fix: after visiting Settings, a click anywhere could jump back to Settings.

## 0.4.5 — 2026-12-17
- **Backups page — Veeam Backup & Replication** over REST (VBR 12/13, Backup Viewer role, pinned certificate): jobs become weekly windows (schedule, "after job" chains, else learned; length p90 + 10 min), machine matching (confirm / pin / not ours), scope per job, the live check that defers an update while Veeam works on the machine, the communication log, Veeam windows in green on the week chart. See [Backups: Veeam](Backups-Veeam.md).
- Planner: the **whole expected run** must clear every backup window and host job; **cascade is the default** pacing; machines found in one scan no longer share one slot; the First steps wizard lays the schedule out right after "Save the choice".
- AdminUpdaterOS: system updates are recorded in the history of the panel's own VM, and its Pending column shows the waiting version.
- The Pending column says why it is unknown.
- Settings → Version: installing a new system version from the panel (until 0.5.0; automatic from 0.5.1).

## 0.4.4 — 2026-12-17
- **No host whitelist**: a new host lets the panel reach all of its machines; which ones get updated is chosen only in the panel. Older hosts show a one-time "Allow all machines…". See [Troubleshooting](Troubleshooting.md).
- **First steps** wizard after the first sign-in (host, machines, maintenance window with a laid-out schedule, licence); "Run the wizard again" in Settings.
- Add host: a clear "added and connected" confirmation; a host that asks for a TOTP code fails at once with a clear message.
- Installer: network (static or DHCP) and the first administrator with TOTP shown as a QR code. Console: locked behind the administrator's password + TOTP (or the disk recovery key), signed out after 5 minutes idle; its own DNS servers entry.
- First start: the data partition is no longer written in full (much faster on slow disks), with progress on the console.
- One version number: the panel inside AdminUpdaterOS carries the system's version.

## 0.4.0 — 2026-12-17 (first AdminUpdaterOS release)
- **[AdminUpdaterOS](AdminUpdaterOS.md)**, a closed appliance VM for Proxmox VE and Hyper-V that runs this panel, with its own releases: [Kr1sCode/adminupdateros](https://github.com/Kr1sCode/adminupdateros/releases).
- **Appliance mode**: the panel never installs its own packages — the whole signed system image is updated instead (A/B, automatic rollback).
- **[Licensing](Licensing.md)**: free for 1 host and 5 machines; yearly licences (Pro 5, Pro 20, Unlimited) checked offline.

## 0.4.0.4 — 2026-12-15 (Docker hardening)
- **No root process in the running container**: volumes are prepared as root, then `setpriv` switches to `adminupdater` and only then `tini` starts as PID 1 (before: PID 1 stayed root with 5 capabilities).
- Lab test of the CI image: cosign signature, hardened compose (read-only, `cap_drop: ALL`), HTTPS + fingerprint in the log, first account → TOTP activation code, data across a restart, stop in 1 s, 6/6 processes as `adminupdater`.

## 0.4.0.3 — 2026-12-15 (Hyper-V, tested on a real Windows guest)
- **Guest-credential script fixed**: no UTF-8 BOM → Windows PowerShell 5.1 could not parse it. Now with a BOM, guarded by a test.
- **The host script delivers `adminupdater-guestcred.ps1`** into `C:\ProgramData\AdminUpdater\` (SHA-256 checked, Administrators/SYSTEM only), refreshed with every "Approve version".
- **Password delivery over standard input** — no 32 767-character command line limit.
- Docs: the [Hyper-V hosts](Hyper-V-hosts.md) chapter describes the whole mechanism.
- Lab on a real Windows Server 2025 guest: full update with checkpoint, runtime RAM boost, cumulative update, reboot, health check and RAM restore — 10/10.

## 0.4.0.2 — 2026-12-15 (login security fixes)
After an independent review of 0.4.0.1's login changes:
- **The first TOTP needs a one-time activation code** besides the password (from the admin who creates/resets the account, the installer, the first-run page or `adminupdater user enroll NAME`; 72 h, single use) — a password alone can no longer bind someone else's phone.
- The TOTP secret being enrolled stays on the server; the session id is rotated after enrolment.
- A session that still owes its TOTP can only set it up; login challenges are single-use (3 code attempts); the password step is audited.
- **Reset TOTP** and **Activation code** in Settings → Accounts; the installer prints `https://` and the activation code; the panel reloads after the first enrolment.
- Upgrading: an account that must have TOTP and has none yet needs `adminupdater user enroll NAME`.

## 0.4.0.1 — 2026-12-15 (MFA enforced)
- **Local accounts** (e.g. a Hyper-V-only fleet) **always** have TOTP — any role, whatever the policy says; the first sign-in ends with the TOTP setup and 10 recovery codes. A mandatory TOTP cannot be turned off, only moved to a new phone (or reset by an administrator).
- **Proxmox accounts**: with TFA in Proxmox they use it; without it, administrators and operators must set up the panel's TOTP (with recovery codes), asked for after the Proxmox password.
- The "TOTP required" policy is **on by default**; TOTP changes need re-authentication.

## 0.4.0.0 — 2026-12-15 (hardened, NIS2)
After two independent security reviews of every part (panel, installer, supply chain, both gates), all findings fixed and tested in a lab (Proxmox cluster + Windows Server 2025 with Hyper-V).
- **Least privilege**: the panel runs as the unprivileged user `adminupdater` with systemd sandboxing; a root helper only installs verified updates. Docker: non-root, no capabilities, read-only root file system.
- **Supply chain**: a signed manifest binds the version to the package (no downgrade); the installer verifies signatures (no unsigned fallback) and builds the host script from the signed package on the host; signed `install.sh`; Docker image built only from the signed package, with SBOM, provenance and a cosign signature; CI actions pinned.
- **Access**: logins over HTTPS only (HTTPS by default for new installs), security headers, a login limit that cannot be reset, the Proxmox TFA step sealed to the account, MFA policy also for Proxmox administrators, re-authentication for TOTP and policy changes.
- **Audit trail** with a SHA-256 chain, never trimmed, retention 12–120 months, forwarded to syslog/SIEM (`adminupdater audit verify`).
- **Proxmox gate 0.3.3**: closed job kinds, snapshot prefixes enforced everywhere, snapshot rotation and interval limits, bounded output, power-on only with host consent (`allow_power_on`), no mail relay, safe cluster reboot lock, `from=` mandatory, settings diff before approval.
- **Hyper-V gate 0.2.1**: protected working folder and hash-checked worker (fixes a local-user-to-SYSTEM path), exact revoke, GUID binding, Production checkpoints, RAM boost, health check, in-guest Windows updates over PowerShell Direct with credentials stored on the host (never logged).
- New built-in chapter **NIS2: measures and risk analysis**.

## 0.3.5.1 — 2026-12-15
- Security hotfix: re-authentication on the server for the login policy, HTTPS/proxy trust and the panel update; Proxmox host certificate confirmed before pinning.

## 3.5.0 — 2026-12-15
- **One account model**: panel accounts and Proxmox accounts (e.g. `root@pam`) side by side, each with a role — **Administrator**, **Operator**, **Read only** — enforced by the server. Settings → **Accounts**: my account, sessions, accounts, login policy.
- **Idle sign-out** (2–100 min, 5 by default) counted on the server, with a countdown window a minute before; optional **TOTP required for administrators**.
- Upgrading turns the old single login mode into accounts by itself — nobody loses access.

## 3.4.3 — 2026-12-15
- The panel's logo as the browser tab icon on every page; page title *AdminUpdater - Scheduled updates for a whole Proxmox and Hyper-V fleet*.

## 3.4.2 — 2026-12-15
- **Hyper-V hosts (preview)** next to Proxmox, over Windows Server's built-in OpenSSH, with the same model: a pinned gate version, host-side whitelist, no stored passwords. Inventory, tags from VM notes, checkpoints. Menu **Hyper-V hosts**; Infrastructure → **Add a Hyper-V host**.
- **Login:** the LXC installer offers the panel's own account (password set in the installer); TOTP with **10 one-time recovery codes**; `adminupdater auth local|pve`.
- **Acknowledge a failure** so it stops being a problem (optionally turning the machine's updates off).
- The panel recognises **its own container and its replicas** and updates itself alone.
- New **week plan**, whitelist **by Proxmox tag**, built-in **documentation** (PL/EN).

## 3.1.1 — 2026-12-14
- The whole panel in **English or Polish** (Settings → Language), server and gate messages included.
- Schedule easy to find on every machine; warning when the host whitelist does not include a machine.

## 3.1.0 — 2026-12-14
- Security hardening: server-side sessions, re-authentication for account changes, CSRF protection, shared login throttle, pinned Proxmox certificate, **signed releases**.
- **Settings → Connection**: trust a reverse proxy in one click or turn on the panel's own **self-signed HTTPS**.
- Gate 2.9: safer health checks, no rollback before any change, host reboot as the last job with a cluster-wide lock.

## 3.0.1 — 2026-12-13
- Long Windows updates: no re-install loop, patient reboots (never hard-stopped), patient guest agent.
- Domain controllers are never rolled back automatically; the `auto` health check knows the DC role.
- Running jobs show their phase and duration.

## 3.0.0 — 2026-12-13
- First SSH-only release: one panel for any number of Proxmox hosts and clusters, **nothing installed on the hosts**.
- LXC installer and Docker image; four ways to let a host in; self-update with automatic rollback.

---
[Contents](README.md)
