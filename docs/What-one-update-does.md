# What one update does

Every machine update follows the same steps, with a snapshot as its single way back; this page also covers the panel's snapshots.

## Steps

1. **Snapshot** `preupd_YYYYMMDD_HHMMSS` — one rollback point for the whole run.
2. (VM) the **QEMU Guest Agent** must answer; if not, the run fails with nothing changed.
3. OS detection and a **free disk space** check (below the floor the update is held).
4. **OS patches**, then the **app recipe**.
5. **Reboot** (when required or “always”) and wait for the machine to come back.
6. **Health check.** A health check set up wrong stops the run before anything changes.

## When a step fails

- With “Roll back on failure” on, the machine returns to the snapshot (and is started if it was running).
- A **domain controller** (or a machine where that cannot be told) is never rolled back automatically.
- A machine started only for the update is always stopped again.
- In a lower [ring](Machines.md#update-rings) a failure holds the higher rings until acknowledged.

Hyper-V guests follow their own, longer sequence: [Hyper-V hosts](Hyper-V-hosts.md#updating-a-windows-guest).

## Snapshots

| Prefix | Made by | Retention |
|---|---|---|
| `preupd_` | an update | per machine policy: keep N newest and/or delete older than |
| `auto_` | the snapshot schedule | the same |

- **Purge snapshots** deletes only the panel's snapshots (exact pattern `prefix_YYYYMMDD_HHMMSS`); manual snapshots are never touched.
- The host accepts only the prefixes allowed in its settings (`preupd,auto` by default) and keeps its own limits ([Infrastructure](Infrastructure-hosts-and-sites.md#host-settings)).
- If Proxmox says “snapshot feature is not available”, see [Troubleshooting](Troubleshooting.md).

**See also:** [Machines](Machines.md) · [Week plan and planner](Week-plan-and-planner.md) · [Hyper-V hosts](Hyper-V-hosts.md)

---
[Contents](README.md)
