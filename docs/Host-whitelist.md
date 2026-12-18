# Host whitelist (removed)

The host **whitelist is gone** (since 0.4.4). A host no longer keeps a list of machines the panel may touch: a new host lets the panel reach all of its machines, and **which machines get updated is chosen only in the panel**.

### How machines are chosen now

- **Machines** → tick the machines → **“Enable updates”** / **“Disable updates”** — or the **First steps** wizard (Settings → First steps → “Run the wizard again”).
- Machines without updates are only shown and checked daily; nothing is done to them.
- New machines go straight into the schedule by default; Settings → **New machines** (and the **New machines** column per host in Infrastructure) can say “monitor only” instead — see [Machines](Machines.md).

### Hosts added before 0.4.4

A host added earlier may still carry a machine limit. Infrastructure and the machine's page then show **“Allow all machines…”**: approve it once on the host (a command to paste) and the limit is gone. Until then the host rejects jobs for machines outside its old list (“Rejected by host”).

### What still lives on the host

The gate still runs on the host: it accepts only named actions (snapshot, update, reboot…) and only its own approved version — never arbitrary commands. These settings stay in the host's key entry and need the host's approval to change (Infrastructure → Settings… → Advanced):

- `allow_power_on` — whether the panel may **start** a powered-off machine for its update: `off` (default), `on` or ids. Protects DR replicas and spare domain controllers from an accidental start.
- `max_managed_snapshots` (10 by default, per machine and prefix) — at the limit the host deletes the oldest panel snapshot of that prefix before taking a new one; `snapshot_min_interval_min` (5 by default) — the host refuses a snapshot (and a purge) too soon after the last one; at most 50 snapshot-producing jobs per batch.
- `snapshot_prefixes` — which snapshots the panel may create and delete (`preupd`, `auto` by default); anyone else's snapshots are untouchable.
- consent to update and reboot the host itself ([Updating and rebooting hosts](Updating-and-rebooting-hosts.md)).

The host script prints the **settings changes (before → after)** before writing. The key entry must carry the panel address restriction (`from=`) — without it the host refuses the install.

---
← [A machine's policy and schedule](A-machines-policy-and-schedule.md) · [Contents](README.md) · [Week plan and planner](Week-plan-and-planner.md) →
