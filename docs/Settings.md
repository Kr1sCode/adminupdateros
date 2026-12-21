# Settings

Settings holds the panel-wide options; its sub-pages are **Accounts**, **Notifications** and **Log**.

## Sections

| Section | What it holds |
|---|---|
| **Global settings** | Pause everything (machine jobs and the appliance's own update), roll back on failure, **new machines** (straight into the schedule or monitor only), late slot, snapshot prefix and retention, backup freshness, RAM boost, **“Delay between update rings”** (default 24 h, 1–168 — see [update rings](Machines.md#update-rings)). |
| **Connection to the panel** | Shows whether you come over a reverse proxy, the panel's own HTTPS or plain HTTP. Mark the proxy **trusted** so the panel sees real client addresses and HTTPS. A new certificate: console → 2 Network and certificate. |
| **Language** | Polish or English for the interface and messages; the Documentation page links to this documentation in that language. The PL/EN button in the menu does the same. |
| **Version** | Installed and latest version, the state of the automatic update, **“Check now”** ([Updating the panel](Updating-the-panel.md)). |
| **First steps** | “Run the wizard again” ([Getting started](Getting-started.md)). |
| **Settings backup** | See below (administrators). |
| **Licence** | Edition, customer, validity, usage, the **installation code**; “Install a licence…” / “Remove the licence” ([Licensing](Licensing.md)). |

Sub-pages: [Accounts](Accounts-roles-and-login.md) · [Notifications](Notifications.md) · [Log](Technical-log.md).

## Settings backup

- **“Export to a file”** saves an encrypted `.aubackup` file: settings and schedules of every host group, the Proxmox and Hyper-V hosts, accounts (with TOTP), the panel's SSH key (hosts keep trusting it) and approved gate versions. Not included: history, the audit log, the HTTPS certificate.
- The file is encrypted with **your passphrase** (12+ characters); without it the file cannot be restored — keep the passphrase in a password vault, apart from the file.
- **“Restore from a file…”** shows what the file holds; after you confirm with your password it replaces the current settings, signs everyone out and restarts the panel. The replaced settings are kept as a copy on the appliance.
- **Moving the panel:** install the new appliance (with its own first administrator), sign in and restore the file there.
- Export and restore are recorded in the audit trail. Command line: `settings export|import` ([AdminUpdaterOS](AdminUpdaterOS.md#break-glass-ssh-and-command-line)).

**See also:** [Accounts, roles and login](Accounts-roles-and-login.md) · [Notifications](Notifications.md) · [Technical log](Technical-log.md)

---
[Contents](README.md)
