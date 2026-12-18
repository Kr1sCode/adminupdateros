# Week plan and planner

The Schedule page shows the whole week: the maintenance window, backups (durations learned from the vzdump/PBS history, and [Veeam](Backups-Veeam.md) windows in green), host update and reboot, other host jobs and every machine's slot.

- **Nights view** (default): one row per night, from the evening to noon the next day, zoomed to the hours that hold something — a backup crossing midnight is one bar. **Full day** shows 00:00–24:00.
- Every row has its own lanes: **backups**, **host**, **machines**. A machine is a block as long as its expected update (last run, or an estimate from its pending packages), with its id and name; click it to open its schedule.
- **Clashes** (a machine running into a backup or the host reboot) are outlined red and listed above the chart. A Veeam window clashes only with the machines of its own job (unless the job blocks everything — see [Backups: Veeam](Backups-Veeam.md)).
- Below the chart: **the order of each night**, with the number of machines and the total time.

### Maintenance window and planner

The window (from–to, nights; 01:30–05:00 by default) says when updates may run. **"Propose a schedule"** spreads machines over the window's nights. Preview, then "Apply".

- **Cascade** (default): one lane — the machines run one after another, the next one starts as soon as the previous one ends. **Fixed spacing**: every machine gets its own clock time, N minutes apart.
- The **whole expected run** of a machine (not just its start) must clear every backup window (vzdump/PBS and Veeam) and the ticked host jobs; what does not fit is listed — widen the window.
- Machines found in the same scan no longer share one slot.
- The First steps wizard lays the schedule out by itself right after the machines are chosen.

A slot that could not start on time (panel down, a backup running) may still start until the *late slot* limit (180 min by default) or the end of the window — later it is recorded as missed. Right before a run the panel also checks Veeam live: a machine a Veeam session is working on waits for the backup to end.

---
← [Host whitelist (removed)](Host-whitelist.md) · [Contents](README.md) · [Backups: Veeam](Backups-Veeam.md) →
