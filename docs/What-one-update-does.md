# What one update does

Every machine update goes through the same steps. The snapshot taken at the start is your way back if something goes wrong. You can follow each step on the machine page (**Overview → Last run**).

## Steps

1. **Snapshot.** The panel takes a snapshot named `preupd_<date>_<time>`. This is the rollback point for the whole run.
2. **Pre-checks.** A VM must have the **QEMU Guest Agent** installed and running; the machine must have enough free disk space. If a pre-check fails, the run stops and nothing on the machine is changed.
3. **Update.** OS patches first, then the app recipe (if set in the [policy](Machines.md#policy-and-schedule)).
4. **Restart.** Only when the update requires it, or always if the policy says so. The panel waits for the machine to come back.
5. **Check.** The health check from the policy must pass. A health check that is set up wrong is detected before anything changes.

## When a step fails

- With **“Roll back on failure”** on (Settings), the machine returns to the snapshot and is started again if it was running.
- A **domain controller**, or a machine where this cannot be ruled out, is **never rolled back automatically**. Check it yourself and roll back by hand if needed.
- A machine that was started only for the update is always shut down again.
- The machine shows **Problem** until a later run succeeds or you [acknowledge the failure](Machines.md#acknowledging-a-failure).
- A failure in a lower [ring](Machines.md#update-rings) holds the higher rings until you acknowledge it.

Hyper-V guests follow their own, longer sequence: [Hyper-V hosts](Hyper-V-hosts.md#updating-a-windows-guest).

## Snapshots made by the panel

| Name starts with | Made by | Kept |
|---|---|---|
| `preupd_` | an update | per machine policy: keep the N newest and/or delete older than |
| `auto_` | scheduled snapshots | the same |

- **Purge snapshots** deletes only the panel's own snapshots. Snapshots you made by hand are never touched.
- The host accepts only the snapshot prefixes allowed in its settings and applies its own limits ([Infrastructure](Infrastructure-hosts-and-sites.md#host-settings)).
- If Proxmox says **“snapshot feature is not available”**, see [Troubleshooting](Troubleshooting.md#updates).

**See also:** [Machines](Machines.md) · [Week plan and planner](Week-plan-and-planner.md) · [Hyper-V hosts](Hyper-V-hosts.md)

---
[Contents](README.md)
