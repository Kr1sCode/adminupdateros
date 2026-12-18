# NIS2: measures and risk analysis

adminupdater may update and reboot servers, so it is itself part of the infrastructure's security. Below: how it supports the measures of Article 21 of the NIS2 directive and what remains with the organisation. A help for the risk analysis, not a compliance certificate.

### Article 21(2) measures — what the panel provides

- **(a) risk analysis, (e) system security** — timely patching of the fleet: schedules, maintenance windows around backups, a snapshot before the change, a health check and rollback, reports and alerts about overdue machines.
- **(b) incident handling, Art. 23 reporting** — an audit trail with a hash chain (who, what, when, from where, the outcome — refusals and failed logins included), forwarding to a SIEM, retention 12–120 months; `adminupdater audit verify` proves it is untouched.
- **(c) business continuity** — snapshots before updates, automatic rollback (except domain controllers), the panel recognises its own DR replicas and never touches them.
- **(d) supply chain** — signed releases with a versioned manifest, the installer and the updater refuse unsigned and older packages, the Docker image with an SBOM and a cosign signature.
- **(i) access control** — roles, least privilege (Operator, Read only), re-authentication for changes, sessions with an idle sign-out, a list of sessions that can be ended.
- **(j) MFA** — TOTP with recovery codes; the "TOTP required" policy covers administrators and operators, Proxmox accounts too (Proxmox TFA or the panel's TOTP).
- **(h) cryptography** — HTTPS, Ed25519 for releases and SSH keys, pinned certificates and host keys, DPAPI for guest credentials.

### Risk analysis: what a compromised panel can do

- **It cannot**: run arbitrary code on a host (the host runs only the approved gate), change the host's consents or limits, reboot a host without consent, start a powered-off machine without consent, delete anyone else's snapshots, use a host to send mail around, connect to a host from outside the address in `from=`.
- **It can** (on the hosts it was let into): update and reboot their machines, create and delete the panel's snapshots (within the host's limits), force a rollback through a failed health check (losing the changes of the update window). This risk is accepted on purpose — the host whitelist was removed in 0.4.4, so limit it by which hosts you let the panel into and with the host's limits (`allow_power_on`, snapshot limits, `from=`).
- **Residual risks**: "Approve version" is a script from the panel — read the printed changes before running it; a panel account with the Administrator role is the most valuable target — require TOTP.

### For the organisation to do

1. Turn "TOTP required for administrators and operators" on and give people the lowest roles they need.
2. Forward the audit trail to a SIEM/syslog and set retention per your policy (≥ 24 months recommended).
3. The panel over HTTPS only (a proxy with a certificate or the own certificate); logins over HTTP blocked.
4. `allow_power_on = off`, sensible snapshot limits; `from=` on every host; let the panel only into hosts whose machines it should manage.
5. Back up the panel VM (keep its disk recovery key — the data is encrypted with the VM's TPM); a response plan: on a suspected compromise — stop the panel, "Remove host" in Infrastructure or remove the key entry from the hosts' `authorized_keys` by hand, check `adminupdater audit verify` and the audit trail in the SIEM.
6. Keep the automatic update of the appliance running (do not leave “Pause everything” on; Settings → Version shows its state) and approve new gate versions after reading the changes.

---
← [Security](Security.md) · [Contents](README.md) · [Command line](Command-line.md) →
