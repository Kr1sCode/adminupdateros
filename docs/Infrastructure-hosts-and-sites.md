# Infrastructure: hosts and groups

Infrastructure lists the Proxmox and Hyper-V hosts the panel manages over SSH, groups them by cluster and holds each host's access and settings. In the menu: **Infrastructure → Proxmox hosts** (lists all hosts) and **Infrastructure → Hyper-V hosts**.

## Requirements

- TCP port 22 from the panel's address to every host; firewalls and VPNs on the way must let it through.
- Proxmox: root access to the node shell (Proxmox → node → Shell) or the root password.
- Hyper-V: see [Hyper-V hosts](Hyper-V-hosts.md#requirements).

## Groups

- Proxmox hosts are grouped **automatically by cluster**: a new host starts in its own group and joins its cluster's group after the first contact.
- A stand-alone host, and every Hyper-V host, is its own group.
- A group is shown by its cluster name or the host's name (Infrastructure, the Machines column “Cluster / host”, Schedule).
- Each group has its own machine numbers, policies, history and maintenance window.
- Empty groups are hidden.

## Adding a host

Infrastructure → **Add a Proxmox host** (for Hyper-V see [Hyper-V hosts](Hyper-V-hosts.md)).

1. **Address.** The panel fetches the host key. Compare the fingerprint with the one on the host and confirm it **once**. On the host (Proxmox → node → Shell):
   `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`
2. **Way in:**

   | Way | When |
   |---|---|
   | **Download and paste a script on the host** (recommended) | Paste in Proxmox → node → Shell as root. The host does not need to reach the panel. |
   | **Root login and password** | Used once, never stored. Does not work when SSH asks for TOTP or does not accept passwords. Repeated failures can get the panel banned (CrowdSec, fail2ban) — then use the script. |
   | **Short command** | One-time line, valid for a short time; the host downloads the script from the panel, so it must reach the panel. |
   | **Key already there** | E.g. another node of the same cluster (root's `authorized_keys` is shared); the panel only tests it. |

3. **Add host** → “Done — check the connection”. The first inventory appears within about a minute; other nodes of the cluster are offered for one-click adding.

## The hosts table

Columns: host, cluster / group, address, node, state, **New machines**, gate, now, host key (☰ chooses columns, drag to resize).

| Action | What it does |
|---|---|
| **New machines** | What happens with machines that appear on this host: straight into the schedule, monitor only, or as in Settings. Takes effect at once. |
| **Approve version** | Approve a new gate version on a host that does not take new versions automatically (see `gate_auto` below). |
| **Settings… → Advanced** | Host settings (below); saving needs approval on the host. |
| **Test**, **Enable / Disable** | Test the connection; pause or resume the host. |
| **New key…** | Accept a changed host key (the connection is blocked until you do). Check the fingerprint on the host first. |
| **Let in again…** | The host lost the panel's key entry (e.g. after joining a cluster) or the panel's address changed. |
| **Allow all machines…** | Only for hosts added before 0.4.4 that still have a machine limit ([Troubleshooting](Troubleshooting.md)). |
| **Remove from the panel** | Removes the panel's key from the host (in a cluster: with the last node). A host that does not answer can still be removed — then delete the panel's line from `/root/.ssh/authorized_keys` by hand. |

## Host settings

Settings are kept **on the host**; the panel can only request a change. To apply a change, approve it on the host by running the host script again (it prints “before → after”), or over SSH with `adminupdater host-script --set key=value`.

| Setting | Default | Meaning |
|---|---|---|
| `allow_power_on` | `off` | May the panel **start** a stopped machine for its update: `off`, `on` or a list of machine ids. Keep it off for DR replicas and spare domain controllers. |
| `snapshot_prefixes` | `preupd,auto` | Which snapshots the panel may create and delete; other snapshots are never touched. |
| `max_managed_snapshots` | 10 | Per machine and prefix; at the limit the oldest panel snapshot is deleted first. |
| `snapshot_min_interval_min` | 5 | The host refuses a new snapshot (or a cleanup) sooner than this many minutes after the last one. |
| host update / reboot | off | Consent to update and reboot the host itself ([Week plan](Week-plan-and-planner.md#host-updates-and-reboots)). |
| `gate_auto` (New gate versions) | `on` | `on` = the host takes newer gate versions released by the author by itself ([Keys](Keys.md)). `off` = a new version only after you approve it (**Approve version**, then run the host script). Each new version is recorded in syslog (Proxmox) or the Application event log (Hyper-V, source **AdminUpdater**). |

Hyper-V hosts have a few more (RAM boost, guest reboot wait, Standard checkpoints, guest credentials from the panel) — see [Hyper-V hosts](Hyper-V-hosts.md#host-settings).

## How the panel reaches the hosts (advanced)

**Advanced settings** (the button next to the add-host buttons) opens a dialog with the panel's SSH key, its fingerprint and two fields:

- **Restrict to the panel address** — leave empty to use the panel's own detected addresses. Set it only when hosts see the panel under another address (e.g. NAT).
- **The panel address as hosts see it.**

If you change these, use **Let in again…** on the hosts.

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| Add host: the host key cannot be fetched | Port 22 blocked between panel and host, or sshd not running. | Check routing, firewalls and VPN for panel → host:22. |
| Add host: the root password does not work | SSH asks for TOTP or does not accept passwords; or the panel's address is banned. | Use “Download and paste a script on the host”; lift any CrowdSec/fail2ban ban on the panel's address. |
| Short command fails on the host | The host cannot reach the panel. | Use the downloaded script instead. |
| “the host refused the panel's key” | The key entry is gone (e.g. the host joined a cluster) or the panel's address changed. | **Let in again…** |
| Connection blocked, host key column shows a change | The host was reinstalled or its SSH key changed. | Check the fingerprint on the host, then **New key…** |
| “Rejected by host” | The snapshot prefix is not allowed on the host, or an old machine limit (hosts added before 0.4.4). | Check `snapshot_prefixes`; **Allow all machines…** and approve on the host. |
| A setting change does not take effect | Not yet approved on the host. | Run the host script on the host and confirm the change. |
| Gate version waits for approval | `gate_auto` is off on this host. | **Approve version** and run the host script. |
| A stopped machine is not updated | `allow_power_on` is off. | Start the machine yourself, or allow power-on for it. |
| A new cluster node does not appear | It has not been added yet. | Add it from the offer after the first inventory, or with **Add a Proxmox host** → **Key already there**. |

More: [Troubleshooting](Troubleshooting.md).

**See also:** [Hyper-V hosts](Hyper-V-hosts.md) · [Machines](Machines.md) · [Security and NIS2](Security.md)

---
[Contents](README.md)
