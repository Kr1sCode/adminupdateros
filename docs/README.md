# adminupdater documentation

**Scheduled updates for a whole Proxmox and Hyper-V fleet** — LXC and QEMU (Linux and Windows), Hyper-V VMs — from one web panel on the closed AdminUpdaterOS appliance: snapshot first, an optional health check and rollback, update rings, a planner that works around backups. No program is installed on the hosts (see the host pages for what the panel leaves there).

> Polska wersja: **[Spis treści po polsku](PL-Start.md)**

The panel's **Help → Documentation** page links to these chapters; **Getting started** and **Troubleshooting** are also kept in the panel, available offline.

## 1. Start

- [What adminupdater is](What-adminupdater-is.md) — features and how it works
- [AdminUpdaterOS: installation and console](AdminUpdaterOS.md) — requirements, installer, first start, console menu, command line
- [Getting started](Getting-started.md) — the First steps wizard

## 2. Daily work

- [Events and Needs attention](Events-and-needs-attention.md) — the menu, what needs you, the event list
- [Machines](Machines.md) — the table, policy and schedule, update rings, security fixes
- [Week plan and planner](Week-plan-and-planner.md) — maintenance window, planner, host reboots
- [What one update does](What-one-update-does.md) — the steps, rollback, snapshots
- [Infrastructure: hosts and groups](Infrastructure-hosts-and-sites.md) — adding Proxmox hosts, host settings
- [Hyper-V hosts](Hyper-V-hosts.md) — adding hosts, Windows guest updates, guest credentials
- [Backups: Veeam](Backups-Veeam.md) — reading VBR jobs as backup windows
- [Notifications and periodic report](Notifications.md) — e-mail and the PDF report

## 3. Administration

- [Settings](Settings.md) — global options, settings backup
- [Accounts, roles and login](Accounts-roles-and-login.md) — MFA, roles, sessions, audit trail
- [Technical log](Technical-log.md) — searching, retention, reporting a bug
- [Updating the panel](Updating-the-panel.md) — the self-updating appliance
- [Licensing and editions](Licensing.md) — plans, limits, service providers

## 4. Security and compliance

- [Security and NIS2](Security.md) — protections, NIS2 Article 21, risk analysis

## 5. Help

- [Troubleshooting](Troubleshooting.md)
- [Support terms](Support.md) — channels, reply times, what is covered
- [Changelog](Changelog.md)
- [Keys](Keys.md) · [License](License.md) · [Contributing, security, conduct](Contributing-and-security.md)
- [Releases](https://github.com/Kr1sCode/adminupdateros/releases) · [README](../README.md)
