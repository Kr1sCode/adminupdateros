# What adminupdater is

**adminupdater** updates a whole **Proxmox VE and Hyper-V** fleet on a schedule — LXC containers, QEMU VMs and Hyper-V VMs, Linux and Windows — from one web panel, for any number of hosts, clusters and sites.

**Updates**
- OS patches (apt, apk, pacman, dnf, Windows Update) and app updates (recipes kept on the host, or the community-scripts `update`).
- A **snapshot / Production checkpoint** before every update, a **health check** after it (system state, a service or an HTTP address; on Hyper-V also the heartbeat and a TCP port) and an optional **rollback** on failure (on Hyper-V never automatically for a domain controller).
- A temporary **RAM boost** for the update, a **disk-space guard**, a daily **pending-updates check**.
- Updating and rebooting **the hosts themselves**, when a host allows it.

**Planning**
- A **week plan** with backup windows (learned durations), the maintenance window and host jobs; the **planner** proposes slots around all of it.
- **Scheduled snapshots** (like autosnap) with retention; **e-mail reports** sent through the host's own mail.
- New machines are found by themselves and only **monitored** until you enable them.

**Security**
- **Nothing is installed on the hosts**: the panel connects over SSH through one restricted key entry; the host runs only the gate version it approved (SHA-256) and keeps its own **whitelist** — the panel can ask, never force.
- **MFA enforced**: panel accounts always have TOTP (first setup needs a one-time activation code), Proxmox accounts use Proxmox's TFA or the panel's TOTP; roles (administrator, operator, read only), idle sign-out.
- An append-only **audit trail** with a SHA-256 chain, forwarded to syslog/SIEM; a chapter on **NIS2** measures and risk analysis.
- **Signed releases** (Ed25519) and a root helper that installs only verified updates; the panel runs unprivileged.

**Where it runs**
- **[AdminUpdaterOS](AdminUpdaterOS.md)** — a closed, self-updating appliance VM for Proxmox and Hyper-V.

---
[Contents](README.md) · [How it works](How-it-works.md) →
