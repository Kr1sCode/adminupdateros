# A machine's policy and schedule

- **Scheduled updates** — off = monitoring only.
- **Mode**: calendar (days + times) or interval (every N hours).
- **OS patches**, and for Windows the scope (all or security only).
- **App update**: a recipe name from the host (`/etc/proxmox-adminupdater/recipes/<name>.sh` or `.ps1`) or `auto` (community-scripts, LXC only).
- **Snapshot first**, **keep snapshots**, **delete older than**.
- **Health check**: automatic, a systemd unit or an HTTP address.
- **Reboot after update**: when required or always.
- **When the machine is off**: skip, start-update-stop, or start and keep running.
- **Temporary RAM boost** (LXC) for builds during the app update.
- **Scheduled snapshots** — their own clock, `auto` prefix, retention, dry run.

Saving a time inside a backup window or on a taken slot shows a warning (you can save anyway).

---
← [Machines](Machines.md) · [Contents](README.md) · [Host whitelist (removed)](Host-whitelist.md) →
