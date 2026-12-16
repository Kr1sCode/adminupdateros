# What one update does

1. A **snapshot** `preupd_YYYYMMDD_HHMMSS` — one rollback point for the whole run.
2. (VM) the **QEMU Guest Agent** must answer; if not, the run fails with nothing changed.
3. OS detection, a **free disk space** check (below the floor the update is held).
4. **OS patches**, then the **app recipe**.
5. **Reboot** (if required or "always") and wait for the machine to come back.
6. **Health check.** A health check set up wrong stops the run before anything changes.

When a step fails and "Roll back on failure" is on, the machine returns to the snapshot (and is started if it was running). A **domain controller** (or a machine where that cannot be told) is never rolled back automatically. A machine started only for the update is always stopped again.

---
← [Week plan and planner](Week-plan-and-planner.md) · [Contents](README.md) · [Snapshots](Snapshots.md) →
