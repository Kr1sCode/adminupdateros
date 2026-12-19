# Changelog

Only the latest versions are listed. Releases: [Releases](https://github.com/Kr1sCode/adminupdateros/releases).

## 0.7.5
- **Fix**: version comparison. A four-part version (e.g. 0.7.3.1) is now ordered correctly between its parent and the next release, so an appliance on it sees the next update.
- **System update no longer waits silently**: a newer version already installed in the other slot is taken for a pending reboot, and when nothing could be installed although a newer version is offered, the version card and the technical log say so (with what the system knows) and point to the console (menu 3).

## 0.7.4
- **The panel ships compiled**: the appliance image no longer carries the panel in a readable form. Behaviour is unchanged; the whole test suite also runs against the compiled panel on every change.
- **Documentation** restructured: 17 English/Polish page pairs in five categories (Start, Daily work, Administration, Security and compliance, Help), shorter pages, current for this version. The panel's Documentation page links to them and keeps Getting started and Troubleshooting available offline.

## 0.7.3.1
- **Periodic report (PDF)** — Settings → Notifications → Periodic report: what was updated (per machine and ring), what failed or was held back and why, pending security fixes, sign-ins and the audit-log chain, and NIS2 art. 21 evidence. **Download now** for a chosen period (previous/this month, previous week, last 7/30 days), or have it **e-mailed** monthly or weekly on a chosen day and hour, to its own recipients, with the company or client name on it, in Polish or English. Generated on the appliance (reportlab and DejaVu fonts are now part of the image).
- **Notifications** moved under Settings in the menu.
- **Needs attention** moved from the dashboard to **Events** (the menu count follows); the dashboard's latest-events list is gone — Events has everything.
- **Events**: filters by result, node and a date range, “Clear filters”, a column chooser and drag-to-resize columns, a clearer CSV export button.

## 0.7.3
- **Security fixes among pending updates** (offline — no CVE database, nothing leaves the appliance). Debian and Ubuntu: by the *-security origin of each package; Windows: by the update titles (Defender definitions counted apart). Alpine, Arch and Fedora/RHEL do not mark security fixes in their lists: shown as unknown, never guessed. Kernel updates are marked (they need a reboot).
- Machines: a shield count and a kernel mark in the Pending column, a **Security** filter; the machine page lists the security fixes first. Dashboard: the security count on the Pending tile; Needs attention lists monitored-only machines with security fixes and machines whose next update is more than 7 days away.
