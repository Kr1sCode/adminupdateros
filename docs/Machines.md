# Machines

The **Machines** page lists every LXC container and VM the panel sees: its state, pending updates and schedule. Open a machine to see its history and to set its **policy and schedule**.

## The table

- **Columns:** state, last run, pending updates, schedule, next run, backup age, snapshot count. Use **☰** at the end of the header to choose columns; drag a column edge to resize. Both are remembered for you in this browser.
- **States:** **Problem** (last run failed), **Updates pending**, **Up to date**, **Unknown** (not checked yet; the column says why), **Panel replica**.
- **Filter tabs:** all, problems, pending, **Security**, up to date, managed, monitored only, new, no backup, stopped.
- **Bulk actions:** check updates, snapshot, update now, enable/disable updates, set policy (ring included), acknowledge failures, purge snapshots. Machines the action succeeded for are unselected; failed ones stay selected.
- **In each row:** check, update, snapshot and a calendar icon (the machine's schedule).
- **Pending:** e.g. `4 🛡2 ⟳` means 4 updates, 2 of them security fixes, ⟳ a kernel update (a reboot is needed). Hover to see the security packages.
- **Badges:** **Test** / **Pilot** (update ring), **⏸ waits for a ring** (with the reason), **new**, **appliance** (the panel's own VM; it updates itself), **this panel**, **panel replica** ([Updating the panel](Updating-the-panel.md#the-panels-own-machine-and-its-replicas)).

## New machines

A machine created in Proxmox or Hyper-V appears by itself with the badge **new**. What happens next depends on your choice:

- **straight into the schedule** (default): it gets a free slot;
- **monitor only**: it is checked daily but not updated until you click **“Enable updates”**.

Set the default in **Settings → New machines**; the **New machines** column in Infrastructure overrides it per host. Over the licence limit a new machine stays monitored only.

## Policy and schedule

Open a machine → **“Schedule”**, or select several machines → bulk **“Set policy”**.

| Setting | What it means for you |
|---|---|
| Scheduled updates | Off = the machine is only monitored. |
| Mode | **Calendar** (chosen days and times) or **interval** (every N hours). |
| **Update ring** | Test / Pilot / **Production** (default). See [Update rings](#update-rings). |
| OS patches | On/off. Windows: all updates or security only. |
| App update | A recipe you placed on the host in `/etc/proxmox-adminupdater/recipes/` (`<name>.sh` or `.ps1`), or `auto` for community-scripts LXC containers. |
| Snapshots | Take a snapshot before the update; keep the N newest and/or delete older than a given age. |
| Health check | Automatic, a systemd service, or an HTTP address that must answer after the update. |
| Reboot after update | Only when required, or always. |
| When the machine is off | Skip it, start-update-stop, or start and leave it running. |
| RAM boost (LXC) | Temporary extra RAM during the update, for apps that compile. |
| Scheduled snapshots | Snapshots on their own schedule, with retention and a dry-run option. |

If the time you pick falls inside a backup window or on a taken slot, you see a warning. You can still save.

## Update rings

Rings let you update test machines first and production only after they went well.

- **Production** is the default, so nothing changes until you put machines in **Test** or **Pilot**.
- A **scheduled** update in a higher ring runs only if a machine in a lower ring was updated successfully at least **N hours** earlier and within the last 7 days. Set N in **Settings → “Delay between update rings”** (default 24 h).
- A failed update in a lower ring (error, rollback, reboot not confirmed) **holds the higher rings until you acknowledge it**. A missed slot or low disk space does not hold them.
- **“Update now” never waits** for a ring.
- A held machine shows **“⏸ waits for a ring”** with the reason and appears in [Needs attention](Events-and-needs-attention.md).

## Security fixes

The panel marks which pending updates are security fixes. Nothing is sent outside for this.

| System | What counts as a security fix |
|---|---|
| Debian / Ubuntu | packages from the security repository |
| Windows | security and cumulative updates, servicing stack updates; Defender definition updates are counted separately |
| Alpine, Arch, Fedora/RHEL | the system does not mark them, so the panel shows “unknown” |

Kernel updates are marked **⟳** (a reboot is needed). The machine page lists security fixes first.

## Acknowledging a failure

A failed last run (error, rollback, rejected by host, missed slot…) stays a **problem** until a later run succeeds. If you know the cause and accept it:

1. Click **“Acknowledge”** on the machine page (or bulk “Acknowledge failures”, or in Needs attention).
2. Optionally add a note. Tick **“Also turn updates off”** to take the machine off the schedule (ticked by default for “Rejected by host”).

Result:

- the machine leaves Problems and Needs attention; “Last run” keeps the result with ✓ (who, when, note);
- it covers **that one run only**; a new failure brings the problem back;
- it releases the higher [rings](#update-rings);
- it is recorded in the audit trail; **“Undo”** is on the machine page.

## The machine page

Tabs: **Overview** (last run step by step, details, pending updates with security fixes first), **Event history**, **Policy and schedule**.

**See also:** [Events and Needs attention](Events-and-needs-attention.md) · [What one update does](What-one-update-does.md) · [Week plan and planner](Week-plan-and-planner.md)

---
[Contents](README.md)
