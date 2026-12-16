# Settings

- **Global**: pause everything, roll back on failure, new machines (monitor / schedule — for hosts set to "as in Settings"), late slot, snapshot prefix and retention, backup freshness, RAM boost.
- **Connection to the panel**: shows whether you reach it over HTTPS through a reverse proxy, the panel's own HTTPS or plain HTTP. Mark the proxy (e.g. Nginx Proxy Manager) as **trusted** — the panel then sees real client addresses and HTTPS (secure cookie). Without a proxy: **"Turn on HTTPS (self-signed)"** — the panel makes a certificate and shows its fingerprint (LXC: port 443).
- **Language**: Polish or English — the whole interface, server and host messages and this documentation. The PL/EN button in the menu does the same.
- **Accounts** (a submenu under Settings): panel and Proxmox accounts, roles, sessions, the login policy (idle sign-out, TOTP for administrators and operators) — see “Accounts, roles and login”.
- **Version** and panel update, technical log.
- **Settings backup** (administrators only): **"Export to a file"** saves an encrypted `.aubackup` file with the settings and schedules of every site, the Proxmox and Hyper-V hosts, the accounts (with TOTP), the panel's SSH key (the hosts keep trusting it, no need to add them again) and the approved gate versions. Without history, the audit chain and the HTTPS certificate. The file is encrypted with AES-256-GCM using a key from your passphrase (scrypt, 12+ characters) — nobody opens it without the passphrase, so keep it in a password vault, apart from the file. **"Restore from a file…"** first shows what the file holds; after you confirm (with your password) it replaces the current settings, signs everyone out and restarts the panel; the replaced files are kept in `/var/lib/adminupdater/restore-…`. On a **new panel** (e.g. freshly installed from the .iso) restore the file right on the first-run page: "Moving the panel? Restore from a settings backup", with the setup code from the console. Export and restore are recorded in the audit trail.

---
← [Notifications](Notifications.md) · [Contents](README.md) · [Updating the panel](Updating-the-panel.md) →
