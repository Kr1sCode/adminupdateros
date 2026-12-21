# What adminupdater is

adminupdater updates a whole **Proxmox VE and Hyper-V** fleet on a schedule — LXC, QEMU and Hyper-V VMs, Linux and Windows — from one web panel that runs as the closed [AdminUpdaterOS](AdminUpdaterOS.md) appliance.

## Features

| Area | What you get |
|---|---|
| Updates | OS patches (apt, apk, pacman, dnf, Windows Update) and app updates; a **snapshot / Production checkpoint** first (on by default), an optional **health check** after and optional **rollback** (both off by default) (never automatic for a domain controller); extra RAM during the update, a disk-space check, a daily check for pending updates; host updates and reboots when the host allows them. |
| Rollout | **Update rings** Test → Pilot → Production: a scheduled update in a higher ring waits for a successful one in a lower ring. |
| Security fixes | Pending **security fixes** marked per package (Debian/Ubuntu, Windows); kernel updates marked. |
| Planning | A **week plan** with backup windows (vzdump/PBS, **Veeam**), the maintenance window and host jobs; a **planner** that fits update slots around them; scheduled snapshots; new machines go straight into the schedule or are only monitored. |
| Oversight | **Events** with **Needs attention**, e-mail notifications through your SMTP server, a **periodic PDF report** with an NIS2 section. |
| Security | Nothing installed on the hosts as a program; MFA for every panel account and for Proxmox administrators and operators; roles; an audit log with a hash chain that shows a changed entry, to be forwarded to syslog/SIEM; signed releases. |

## What you need to know

- The panel reaches each host over **SSH** with **one restricted key entry**, allowed only from the panel's address. You add it when you [add a host](Infrastructure-hosts-and-sites.md).
- The panel can only run the actions the host allows. Consents such as starting machines or updating and rebooting the host are set **on the host**; the panel cannot override them.
- A panel release may bring a new version of the host-side component (the **gate**). By default hosts take it by themselves; a host with **New gate versions: automatic** turned off waits until you click Infrastructure → **Approve version**.
- A dropped connection does not break a running update; the result shows up in the panel when the host is reachable again.

**See also:** [AdminUpdaterOS](AdminUpdaterOS.md) · [Getting started](Getting-started.md) · [Security and NIS2](Security.md)

---
[Contents](README.md)
