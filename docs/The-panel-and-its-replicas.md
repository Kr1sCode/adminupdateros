# The panel and its replicas

The panel recognises **its own container** by MAC address (badge **this panel**) and **copies of it**, e.g. a DR replica on another node (badge **panel replica**).

- A **replica** is never planned, checked or updated and never counts as a problem.
- **The panel itself** updates in its own slot, but **alone**: only when no host is busy; if other work is running it waits; once it starts, the panel hands out nothing else until it has collected its result (3 h at most). Restarting the panel's container interrupts nothing — the job runs on the host.
- **On AdminUpdaterOS** the panel's VM carries the badge **appliance** instead. It gets no package updates and no missing-agent warning, and its schedule does not matter: the appliance updates itself (hourly check, reboot at a quiet moment — see [Updating the panel](Updating-the-panel.md)), and the machine's history shows every such update.

### How the panel tells a replica

1. The panel knows the MAC addresses of its own network cards (read inside its container, `/sys/class/net/*/address`).
2. During the inventory scan the gate reports every machine's MAC from its config in `/etc/pve` (the `net0`, `net1`… lines: `hwaddr=` in LXC, `virtio=`/`e1000=` in VMs).
3. A machine with the same MAC that is **running** is **this panel**; one with the same MAC that is **not running** is its **replica**.

This works because a DR replica is a 1:1 copy of the config and keeps the MAC, while every other machine has its own — Proxmox gives a new one on create and clone.

- **DR failover:** stop the original and start the replica, and the roles swap by themselves — the running panel sees itself as "this panel" and the stopped original as the replica.
- **Both running at once:** both would be "this panel"; the same MAC twice on the network is a conflict anyway — an emergency.
- **A restore that kept the MAC** (without "unique"): such a machine, while stopped, counts as a panel replica. If it is a different service, give it a new MAC.
- **On AdminUpdaterOS** the panel never runs package updates, checks or rollbacks inside its own VM: the appliance updates itself as a whole signed image (see above).

---
← [Hyper-V hosts](Hyper-V-hosts.md) · [Contents](README.md) · [Infrastructure: hosts and groups](Infrastructure-hosts-and-sites.md) →
