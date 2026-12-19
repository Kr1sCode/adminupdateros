# Infrastructure: hosts and groups

Infrastructure lists the Proxmox and Hyper-V hosts the panel drives over SSH, groups them by cluster and holds each host's way in and settings.

## Groups

- Hosts are grouped **automatically by Proxmox cluster**: a new host starts in its own group and joins its cluster's group after the first contact (only if the cluster really lists the node — two clusters with the same name are not merged).
- A stand-alone host, and every Hyper-V host, is its own group.
- A group is shown by its cluster name or the host's name (Infrastructure, Machines “Cluster / host”, Schedule).
- Each group keeps its own machine numbers, policies, history and maintenance window.
- **Empty groups are hidden** from the group switcher, Machines and Infrastructure. The first host of any platform takes a fresh install's empty default group (an appliance with only Hyper-V hosts shows no empty “AdminUpdaterOS” group).

## Adding a host

Infrastructure → **Add a Proxmox host** (Hyper-V: [Hyper-V hosts](Hyper-V-hosts.md)).

1. **Address.** The panel fetches the host key (up to 20 s). Compare the fingerprint with the host (Proxmox → node → Shell: `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`) and confirm it **once**. The panel connects to port 22 from its own address — firewalls and VPNs on the way must let panel → host:22 through.
2. **Way in:**

   | Way | When |
   |---|---|
   | **Download and paste a script on the host** (recommended) | Paste in Proxmox → node → Shell as root. The host need not reach the panel. |
   | **Root login and password** | Used once, never stored. Fails when SSH asks for TOTP or takes no password; repeated failures can get the panel banned (CrowdSec, fail2ban) — then use the script. |
   | **Short command** | One-time line (30 min); the host fetches the script from the panel, so it must reach the panel. |
   | **Key already there** | E.g. another node of the same cluster (root's `authorized_keys` is shared); the panel only tests it. |

3. **Add host** → “Done — check the connection”. The first inventory shows up within a minute; other cluster nodes are offered for one-click adding.

## The hosts table

Columns: host, cluster / group, address, node, state, **New machines**, gate, now, host key (☰ chooses columns, drag to resize). **Proxmox hosts** lists all hosts at once; **Hyper-V hosts** is always in the menu.

| Action | What it does |
|---|---|
| **New machines** | Straight into the schedule, monitor only, or as in Settings — for machines appearing on this host. Takes effect at once. |
| **Approve version** | A new panel release may bring a new gate; hosts keep the approved one until you approve the new one. |
| **Settings… → Advanced** | Host settings (below); saving needs the host's approval. |
| **Test**, **Enable / Disable** | Test the connection; pause or resume the host. |
| **New key…** | A changed host key blocks the connection until you accept it. |
| **Let in again…** | The host lost the panel's key entry (e.g. after joining a cluster) or the panel's address changed. |
| **Allow all machines…** | Only for hosts added before 0.4.4 that still carry a machine limit ([Troubleshooting](Troubleshooting.md)). |
| **Remove from the panel** | Takes the panel's key off the host (in a cluster with the last node). A host that does not answer can still be removed — then delete the panel's line from `/root/.ssh/authorized_keys` by hand. |

## Host settings

Kept **on the host**; the panel can only ask. Changing them needs the host's approval (the script prints “before → after”), or `adminupdater host-script --set key=value` over break-glass SSH.

| Setting | Default | Meaning |
|---|---|---|
| `allow_power_on` | `off` | May the panel **start** a stopped machine for its update: `off`, `on` or machine ids. Protects DR replicas and spare domain controllers. |
| `snapshot_prefixes` | `preupd,auto` | Which snapshots the panel may create and delete; others are untouchable. |
| `max_managed_snapshots` | 10 | Per machine and prefix; at the limit the oldest panel snapshot goes first. |
| `snapshot_min_interval_min` | 5 | The host refuses a snapshot (and a purge) sooner than this after the last one. |
| host update / reboot | off | Consent to update and reboot the host itself ([Week plan](Week-plan-and-planner.md#host-updates-and-reboots)). |

Hyper-V hosts have a few more (RAM boost limits, guest reboot wait, Standard checkpoint) — see [Hyper-V hosts](Hyper-V-hosts.md#host-settings).

## How the panel reaches the hosts (advanced)

A folded section at the bottom: the panel's SSH key and fingerprint, **Restrict to the panel address** (required — a new host refuses the install without it) and **the panel address as hosts see it**.

**See also:** [Hyper-V hosts](Hyper-V-hosts.md) · [Machines](Machines.md) · [Security and NIS2](Security.md)

---
[Contents](README.md)
