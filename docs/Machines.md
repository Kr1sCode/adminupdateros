# Machines

The Machines page lists every LXC and VM the panel sees, with its state, pending updates and schedule; a machine's page holds its history and its **policy and schedule**.

## The table

- **Columns:** state, last run, pending updates, schedule, next run, backup age, snapshot count. **☰** at the end of the header chooses columns (e.g. “Cluster / host”); drag a column edge to resize — both remembered per user in this browser.
- **States:** Problem (last run failed), Updates pending, Up to date, Unknown (not checked yet — the column says why), Panel replica.
- **Filter tabs:** all, problems, pending, **Security**, up to date, managed, monitored only, new, no backup, stopped.
- **Bulk actions:** check updates, snapshot, update now, enable/disable updates, set policy (ring included), acknowledge failures, purge snapshots.
- **In each row:** check, update, snapshot and a calendar icon (the machine's schedule).
- **Pending:** the daily check's result, e.g. `4 🛡2 ⟳` — 4 updates, 2 of them security, ⟳ a kernel update (reboot needed); hover for the security packages. A check that got no answer is retried within the hour; stopped machines are checked daily.
- **Tags and badges:** **Test** / **Pilot** (ring), **⏸ waits for a ring** (with the reason), **new**, **appliance** (the panel's own VM — it updates itself, no package updates, no missing-agent warning), **this panel**, **panel replica** ([Updating the panel](Updating-the-panel.md#the-panels-own-machine-and-its-replicas)).
- **Backups:** an inventory scan that sees the machines but no backups (a cluster-wide backup job, a slow PBS listing) is still taken; the last known backup facts are kept.

## New machines

A machine created in Proxmox or Hyper-V shows up by itself (inventory every few minutes) with the badge **new**:

- **straight into the schedule** (default) — gets a free slot;
- **monitor only** — checked daily, not updated until “Enable updates”.

The default is in Settings → New machines; Infrastructure → **New machines** column overrides it per host. Over the licence limit a new machine stays monitored only.

## Policy and schedule

On the machine page (“Schedule” button) or for many machines at once (bulk “Set policy”):

| Setting | Values |
|---|---|
| Scheduled updates | off = monitoring only |
| Mode | calendar (days + times) or interval (every N hours) |
| **Update ring** | Test / Pilot / **Production** (default) |
| OS patches | on/off; Windows: all or security only |
| App update | recipe name from the host (`/etc/proxmox-adminupdater/recipes/<name>.sh` or `.ps1`) or `auto` (community-scripts, LXC) |
| Snapshots | snapshot first, keep N, delete older than |
| Health check | automatic, a systemd unit or an HTTP address |
| Reboot after update | when required or always |
| When the machine is off | skip, start-update-stop, start and keep running |
| RAM boost (LXC) | temporary extra RAM for builds |
| Scheduled snapshots | own clock, `auto` prefix, retention, dry run |

A time inside a backup window or on a taken slot shows a warning (you can save anyway).

## Update rings

- **Production** is the default, so nothing changes until you place machines in **Test** or **Pilot**.
- A **scheduled** update in a higher ring runs only when a machine in a lower ring was updated successfully **at least N hours earlier** (Settings → “Delay between update rings”, default 24 h, 1–168) and **within the last 7 days**. A nightly pilot works: yesterday's run vouches for tonight.
- A failed update in a lower ring (error, rolled back, unconfirmed reboot) **holds the higher rings until it is acknowledged**. A missed slot or low disk space does not hold them.
- **“Update now” never waits** for a ring.
- A held-back machine shows **“⏸ waits for a ring”** with the reason and is in [Needs attention](Events-and-needs-attention.md); the log says it at most every 6 h.

## Security fixes

Security fixes among pending updates are worked out offline — no CVE numbers, nothing sent anywhere.

| System | How |
|---|---|
| Debian / Ubuntu | by the `*-security` origin of each package |
| Windows | by update titles: Security, Cumulative, Security Monthly Quality Rollup, Servicing Stack = security; Defender “Security Intelligence” definitions counted apart |
| Alpine, Arch, Fedora/RHEL | not marked by the system → shown as unknown, never guessed |

Kernel updates are marked **⟳** (a reboot is needed). The machine page lists security fixes first, with a summary line.

## Acknowledging a failure

A failed last run (error, rollback, rejected by host, missed slot…) is a **problem** until a newer run succeeds. If it is known and accepted, click **“Acknowledge”** on the machine page (or bulk “Acknowledge failures”, or in Needs attention):

- the machine leaves Problems and Needs attention; “Last run” keeps the result with ✓ (who, when, note);
- it covers **that one run** — a new failure brings the problem back; it also releases higher [rings](#update-rings);
- **“Also turn updates off”** takes the machine off the schedule (ticked by default for “Rejected by host”);
- recorded in the audit trail; **“Undo”** on the machine page.

## The machine page

Tabs: **Overview** (last run step by step, details, pending updates — security first), **Event history**, **Policy and schedule**. On the appliance's own VM the page explains that it updates itself.

**See also:** [Events and Needs attention](Events-and-needs-attention.md) · [What one update does](What-one-update-does.md) · [Week plan and planner](Week-plan-and-planner.md)

---
[Contents](README.md)
