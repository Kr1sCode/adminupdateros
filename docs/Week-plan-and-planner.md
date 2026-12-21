# Week plan and planner

The **Schedule** page shows the whole week: the maintenance window, backups, host jobs and every machine's update slot. The planner places machine updates so they do not run into backups or host jobs.

## Reading the chart

- **Nights** view (default): one row per night, from evening to noon. A backup that crosses midnight is one bar. **Full day** shows 00:00–24:00.
- Each row has three lanes:
  - **Backups:** Proxmox backup jobs (length based on their past runs) and [Veeam](Backups-Veeam.md) windows in green;
  - **Host:** host updates, host reboots and other host jobs;
  - **Machines:** one block per machine, as long as its update is expected to take. Click a block to open that machine's schedule.
- **Clashes** (a machine update running into a backup or a host reboot) are outlined in red and listed above the chart. A Veeam window clashes only with the machines in that job, unless the job is set to block the whole site.
- Below the chart: the order of updates for each night, the number of machines and the total time.

## Maintenance window and planner

1. Set the window: from–to and which nights (01:30–05:00 by default). Updates run only inside it.
2. Choose how machines follow each other:
   - **Cascade** (default): one after another;
   - **Fixed spacing**: each machine gets its own start time, N minutes apart.
3. Click **“Propose a schedule”**, check the preview, then **“Apply”**.

The planner keeps each machine's whole expected update clear of backup windows and the host jobs you ticked. Machines that do not fit are listed; widen the window or add nights.

The First steps wizard does this for you right after you choose the machines.

## Late and missed slots

- If a slot could not start on time (panel down, backup still running), it may still start later, up to the **late slot** limit (Settings, 180 min by default) or the end of the window. After that it is recorded as **missed** and the machine waits for its next slot.
- Right before an update the panel checks Veeam: if a Veeam session is working on that machine, the update waits for the backup to end.
- [Update rings](Machines.md#update-rings) can hold a scheduled update in a higher ring.

## Host updates and reboots

Host updates (safe or full upgrade) and host reboots have their own schedule in **Infrastructure → Proxmox hosts**. The host must **allow** them in its settings (off by default).

- A host reboots only when it needs to (for example after a new kernel).
- It does not reboot while Proxmox tasks, backups, replication, scrubs or package updates are running; the reboot is moved to the end of its window.
- The reboot is always the last job of the night.

### Rolling cluster reboot

In a cluster the nodes reboot **one after another, never together**. The **Rolling cluster reboot** card shows the plan:

| Setting | Default | What it means |
|---|---|---|
| One node after another | on | The next node starts only when the previous one is back and stable. |
| Time per node | 40 min | Reboot plus time to settle. The window grows to fit all nodes. |
| No later than | — | Nodes that do not fit before this hour wait for the next slot (the card says how many fit). |
| Stop if a node is not back within | 20 min | The rest of the round stops and you get an e-mail alert. |
| Order | fewest machines first | Change it with ↑ ↓. The node the panel runs on is always last. A node with its own reboot day is not part of the round. |

Good to know:

- A node is rebooted only if the cluster **keeps quorum without it** and all other nodes are online. A **two-node cluster without a QDevice is never rebooted** automatically.
- Machines on the rebooting node go down with it and start again after it. HA machines follow your Proxmox HA shutdown policy.

**See also:** [Machines](Machines.md) · [Backups: Veeam](Backups-Veeam.md) · [What one update does](What-one-update-does.md)

---
[Contents](README.md)
