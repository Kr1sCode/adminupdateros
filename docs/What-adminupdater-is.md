# What adminupdater is

adminupdater updates a whole **Proxmox VE and Hyper-V** fleet on a schedule — LXC, QEMU and Hyper-V VMs, Linux and Windows — from one web panel that runs as the closed [AdminUpdaterOS](AdminUpdaterOS.md) appliance.

## Features

| Area | What you get |
|---|---|
| Updates | OS patches (apt, apk, pacman, dnf, Windows Update) and app recipes; a **snapshot / Production checkpoint** first, a **health check** after, optional **rollback** (never automatic for a domain controller); RAM boost, disk-space guard, a daily pending check; host updates and reboots when the host allows them. |
| Rollout | **Update rings** Test → Pilot → Production: a scheduled update in a higher ring waits for a successful one in a lower ring. |
| Security fixes | Pending **security fixes** marked per package (Debian/Ubuntu, Windows), worked out offline; kernel updates marked. |
| Planning | A **week plan** with backup windows (vzdump/PBS, **Veeam**), the maintenance window and host jobs; a **planner** that fits slots around them; scheduled snapshots; new machines go straight into the schedule or are only monitored. |
| Oversight | **Events** with **Needs attention**, e-mail notifications through your SMTP server, a **periodic PDF report** with an NIS2 section. |
| Security | Nothing installed on the hosts; MFA for every account (the first administrator is created in the installer); roles; an append-only audit log with tamper detection, forwarded to syslog/SIEM; signed releases and a signed appliance that updates itself. |

## How it works

- The panel connects to each host over **SSH** with **one restricted key entry**, only from the panel's address. Nothing is installed on the host as a program.
- The host runs only a **gate** version it approved; a new version is approved with one click in Infrastructure (“Approve version”). The panel sends only named actions (e.g. “update”, “snapshot”), never arbitrary commands.
- The host's consents and limits (starting machines, updating and rebooting the host, snapshot limits) are kept **on the host** — the panel can ask, never force.
- Jobs run on the host in the background, one batch at a time per host. A dropped connection breaks nothing; the panel collects the result on its next visit.
- Every minute the panel collects results, refreshes the inventory and host status and hands idle hosts their next jobs.

**See also:** [AdminUpdaterOS](AdminUpdaterOS.md) · [Getting started](Getting-started.md) · [Security and NIS2](Security.md)

---
[Contents](README.md)
