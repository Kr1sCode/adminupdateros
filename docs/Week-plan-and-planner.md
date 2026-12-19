# Week plan and planner

The **Schedule** page shows the whole week — maintenance window, backups, host jobs and every machine's slot — and the planner fits the machines' updates around them.

## The chart

- **Nights** view (default): one row per night, evening to noon, zoomed to the busy hours; a backup crossing midnight is one bar. **Full day** shows 00:00–24:00.
- Each row has lanes for **backups** (vzdump/PBS durations learned from history, [Veeam](Backups-Veeam.md) windows in green), **host** (host update and reboot, other host jobs) and **machines** (a block as long as the expected update; click it to open the machine's schedule).
- **Clashes** (a machine running into a backup or a host reboot) are outlined red and listed above the chart. A Veeam window clashes only with its own job's machines, unless the job blocks everything.
- Below the chart: the order of each night, with the number of machines and the total time.

## Maintenance window and planner

- The window (from–to, nights; 01:30–05:00 by default) says when updates may run.
- **“Propose a schedule”** spreads the machines over the window's nights; preview, then **“Apply”**.
- **Cascade** (default): machines run one after another. **Fixed spacing**: each machine gets its own time, N minutes apart.
- A machine's **whole expected run** must clear every backup window and the ticked host jobs; what does not fit is listed — widen the window.
- The First steps wizard lays out the schedule right after the machines are chosen.

## Late and missed slots

- A slot that could not start on time (panel down, backup running) may still start until the *late slot* limit (180 min by default) or the end of the window; later it is recorded as **missed**.
- Right before a run the panel checks Veeam live: a machine a Veeam session is working on waits for the backup to end.
- [Update rings](Machines.md#update-rings) may hold a scheduled update in a higher ring.

## Host updates and reboots

Host updates (safe or full upgrade) and reboots have their own schedule; the host must **allow** them in its settings (off by default). A host reboots only when it needs to (e.g. a new kernel), with no Proxmox task, backup, `zfs send`, scrub or apt running; in a cluster only with quorum, every node up for 30 min or more, **one node at a time**, always as the last job of a batch. Otherwise the reboot is deferred to the end of its window.

**See also:** [Machines](Machines.md) · [Backups: Veeam](Backups-Veeam.md) · [What one update does](What-one-update-does.md)

---
[Contents](README.md)
