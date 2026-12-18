# Security

### On the hosts

- Every consent and limit (host update and reboot, starting machines, snapshot prefixes and limits) is kept **on the host**; the panel can only ask. Which machines get updated is chosen in the panel (the host whitelist was removed in 0.4.4).
- The host runs only the approved gate version (SHA-256); no commands cross the network, only action names; unknown job kinds are refused.
- The panel's key entry: forced command, `restrict`, a mandatory address restriction (`from=`), Python in isolated mode.
- Hyper-V: a protected working folder (SYSTEM and Administrators only), the hash checked again when a task starts, the firewall opened for the panel's address only, guest credentials encrypted on the host.

### The panel

- Runs as the ordinary user `adminupdater` with systemd sandboxing (a read-only file system outside its own folders, a system-call filter, no extra kernel privileges); root only in the small update helper. Docker: no root, no kernel capabilities, a read-only file system.
- Data files 0600, folders 0700; passwords PBKDF2-SHA256 (600,000 iterations), recovery codes stored as hashes only.
- The SMTP password and the Veeam account password are kept in their own 0600 files on the encrypted data disk and never sent back to the browser. Veeam over PowerShell uses a **separate** SSH key that can run only the read-only script; Veeam over REST trusts only the pinned certificate.
- Accounts with roles enforced by the server; the password again for account, policy, HTTPS and update changes; MFA optionally required for Proxmox accounts too; a login limit that cannot be reset.
- Logins over HTTPS only (new installs: the own certificate from the start); security headers (CSP, no framing, HSTS); CSRF protection; server-side sessions with an idle sign-out.
- An audit trail with a hash chain, forwarded to syslog/SIEM.
- Pinned host SSH keys and a pinned Proxmox certificate; results from hosts are sanitised (a host cannot overwrite the panel's state).

### Supply chain

- Releases signed with Ed25519 (package, versioned manifest, installer); the installer refuses an unsigned package and builds the host script from the signed package on the host itself.
- **AdminUpdaterOS images** are built in CI from a pinned Debian snapshot and the signed panel package; the system image is signed for Secure Boot and its `/usr` is protected by dm-verity, the update payloads carry SHA-256 sums, CI actions are pinned to commits and every release needs a manual approval.

More: the chapter "NIS2: measures and risk analysis".

---
← [Updating the panel](Updating-the-panel.md) · [Contents](README.md) · [NIS2: measures and risk analysis](NIS2-measures-and-risk-analysis.md) →
