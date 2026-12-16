# Host whitelist

The whitelist is the **main safeguard**: kept on the host, it decides which machines the panel may touch. If someone took over the panel, it could only **ask** — the host refuses every job for a machine outside the list. Changing the list needs the host's approval (root password or a command on the host).

Modes (Infrastructure → "Settings…" next to the host):

- **none** — view only;
- **selected** — specific ids; every new machine is added by hand;
- **by Proxmox tag** (recommended) — e.g. tag `au`: let a new machine in by giving it that tag in Proxmox (machine → Options → Tags). The gate reads the tag from the config in `/etc/pve`; the panel has no way to set it. Ticked ids are allowed as well;
- **all (*)** — the host trusts the panel; a compromised panel could touch every machine.

The quickest way to add a machine is from its page: Policy and schedule → "Add to the host's whitelist…". In a cluster the list is shared by all nodes.

### Other host settings (also kept on the host)

- `allow_power_on` — whether the panel may **start** a powered-off machine for its update: `off` (default), `on` or ids. Protects DR replicas and spare domain controllers from an accidental start.
- `max_managed_snapshots` (10 by default, per machine and prefix) — at the limit the host deletes the oldest panel snapshot of that prefix before taking a new one; `snapshot_min_interval_min` (5 by default) — the host refuses a snapshot (and a purge) too soon after the last one, remembering the time even after they are deleted; at most 50 snapshot-producing jobs per batch.
- `snapshot_prefixes` — which snapshots the panel may create and delete (`preupd`, `auto` by default); anyone else's snapshots are untouchable.
- `notify_recipients` — allowed report recipients; without them the host only mails the address set in Proxmox (at most 30 messages an hour).

The host script prints the **settings changes (before → after)** before writing; approving a new gate version alone does not change them. The key entry must carry the panel address restriction (`from=`) — without it the host refuses the install.

---
← [A machine's policy and schedule](A-machines-policy-and-schedule.md) · [Contents](README.md) · [Week plan and planner](Week-plan-and-planner.md) →
