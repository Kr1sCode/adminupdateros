# Events and Needs attention

The **Events** page is where you see what happened and what needs you: **Needs attention** at the top, the filterable event list below.

## The menu

| Group | Items |
|---|---|
| Monitoring | **Overview** (dashboard), **Events**, **Machines** |
| Management | **Schedule**, **Proxmox hosts**, **Hyper-V hosts**, **Infrastructure**, **Backups** |
| Settings | **Accounts**, **Notifications**, **Log** |
| Help | **Documentation** |

The count of open Needs attention items is shown next to **Events**. The Overview shows tiles (e.g. Pending: “N packages, X of them security (Y machines)”) and, until finished, “First steps: N of 5”; it has no event list.

## Needs attention

Listed at the top of Events. Each item says what is wrong; **Open** takes you where you fix it. Items appear for:

- failed runs;
- machines without a successful update for 30 days;
- failed checks;
- a missing QEMU Guest Agent;
- stopped machines that have a schedule;
- no fresh backup;
- machines whose update waits for a lower [ring](Machines.md#update-rings);
- [security fixes](Machines.md#security-fixes) waiting on monitored-only machines, or on machines whose next update is more than 7 days away;
- hosts with a changed SSH host key, a refused panel key or a gate waiting for approval;
- Veeam sources that stopped answering;
- a rolled-back panel update;
- e-mail not set up;
- the licence expiring within 30 days.

Buttons on each item:

| Button | Effect |
|---|---|
| **Open** | Goes to the machine, host or setting. |
| **Acknowledge** | For a failed run — as on the machine page ([Machines](Machines.md#acknowledging-a-failure)). |
| **Check again** | Runs the check again — use it after you fixed the cause. |
| **Ignore for 7 days** | Hides the item; recorded in the audit trail. Hidden items come back via “hidden: N — show”. |

From three items up, two buttons at the top act on the whole list: **“Acknowledge all”** (every failed run) and **“Ignore all for 7 days”** — one audit record each.

Read-only accounts see the list without buttons.

## The event list

- **Filters:** search text, level, machine, result, node, date range from–to, types, **“hide routine successful checks”**, **“Clear filters”**.
- **Columns:** the **☰** button in the table header chooses them; drag a column edge to resize.
- **Export CSV** exports what the filters show.
- **Events over time** (here and on the dashboard): the **1 d / 3 d / 7 d / 30 d** switch next to the legend sets the period, the same as the selector at the top.

**See also:** [Machines](Machines.md) · [Notifications and periodic report](Notifications.md) · [Technical log](Technical-log.md)

---
[Contents](README.md)
