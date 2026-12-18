# What adminupdater is

**adminupdater** updates a whole **Proxmox VE and Hyper-V** fleet on a schedule — LXC containers, QEMU VMs and Hyper-V VMs, Linux and Windows — from one web panel, for any number of hosts and clusters.

**Updates**
- OS patches (apt, apk, pacman, dnf, Windows Update) and app updates (recipes kept on the host, or the community-scripts `update`).
- A **snapshot / Production checkpoint** before every update, a **health check** after it (system state, a service or an HTTP address; on Hyper-V also the heartbeat and a TCP port) and an optional **rollback** on failure (on Hyper-V never automatically for a domain controller).
- A temporary **RAM boost** for the update, a **disk-space guard**, a daily **pending-updates check**.
- Updating and rebooting **the hosts themselves**, when a host allows it.

**Planning**
- A **week plan** with backup windows (vzdump/PBS with learned durations, and **Veeam Backup & Replication** jobs), the maintenance window and host jobs; the **planner** proposes slots around all of it.
- **Scheduled snapshots** (like autosnap) with retention; **e-mail notifications** sent by the panel itself through your SMTP server.
- New machines are found by themselves and go **straight into the schedule** (or are only monitored, if you choose so).

**Security**
- **Nothing is installed on the hosts**: the panel connects over SSH through one restricted key entry; the host runs only the gate version it approved (SHA-256) accepts only named actions and keeps its own consents and limits — the panel can ask, never force.
- **MFA enforced**: panel accounts always have TOTP (first setup needs a one-time activation code), Proxmox accounts use Proxmox's TFA or the panel's TOTP; roles (administrator, operator, read only), idle sign-out.
- An append-only **audit trail** with a SHA-256 chain, forwarded to syslog/SIEM; a chapter on **NIS2** measures and risk analysis.
- **Signed releases** (Ed25519) and a root helper that installs only verified updates; the panel runs unprivileged.

**Where it runs**
- **[AdminUpdaterOS](AdminUpdaterOS.md)** — a closed appliance VM for Proxmox and Hyper-V that updates itself.

---
[Contents](README.md) · [How it works](How-it-works.md) →
