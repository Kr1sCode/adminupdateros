# Snapshots

- `preupd_` — before an update; `auto_` — from the snapshot schedule. Retention: number of newest and/or maximum age.
- **Purge snapshots** deletes only the panel's snapshots (exact pattern `prefix_YYYYMMDD_HHMMSS`); manual snapshots are safe.
- The host accepts only the prefixes in its `snapshot_prefixes` setting (default `preupd,auto`).

---
← [What one update does](What-one-update-does.md) · [Contents](README.md) · [Updating and rebooting hosts](Updating-and-rebooting-hosts.md) →
