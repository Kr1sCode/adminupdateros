# Infrastructure: hosts and groups

Infrastructure lists the Proxmox and Hyper-V hosts the panel drives over SSH. There are **no sites to manage** any more (since 0.5.2): the panel groups the hosts by itself.

### Groups

- Hosts are grouped **automatically by their Proxmox cluster**: a new host starts in a group of its own and, after its first contact, joins the group of its cluster's other nodes (only if that cluster really lists the node — two clusters with the same name are not merged).
- A **stand-alone host** (and every Hyper-V host) is its own group.
- A group is shown by its **cluster name** (“cluster …”) or by the **host's name** — in Infrastructure, in Machines (the “Cluster / host” column), on the Schedule page and elsewhere.
- Each group keeps its own machine numbers (two clusters may both have a machine 102), policies, history and maintenance window.

### Adding a host

Infrastructure → **Add a Proxmox host** (or **Add a Hyper-V host**). The wizard asks only for the **address** and the **way in**:

1. **Address.** The panel fetches the host key by itself (up to 20 s) and shows its fingerprint. Compare it with the host (Proxmox → node → Shell: `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`) and tick “the fingerprint matches” — it is confirmed **once**, before anything is sent. If the fetch fails: the panel connects to the host's port 22 from its own address, so routing and firewalls on the way (e.g. over a VPN) must let panel → host:22 through.
2. **Way in:**
   - **Download and paste a script on the host** (recommended) — copy or download the script and paste it in Proxmox → node → Shell, as root. **The host does not need to reach the panel**; afterwards the panel connects to the host over SSH by itself.
   - **Root login and password** — the panel logs in once and does the rest itself; the password is stored nowhere. It **does not work** when the host's SSH asks for a TOTP code or takes no password. Repeated failed logins may get the panel's address **banned** by tools such as CrowdSec or fail2ban — when in doubt, use the script.
   - **Other ways:** a **short command** — the host fetches the script from the panel (one-time, valid 30 min, SHA-256 checked; works only when the host can reach the panel); **the key is already on the host** — e.g. another node of a cluster, where root's `authorized_keys` is shared.
3. **Add host** → “Done — check the connection”. The first inventory and jobs show up within a minute. In a cluster the **other nodes** are offered and added in one click.

Updating and rebooting the host itself, and the other host settings, are under **Advanced** in the wizard (later: Settings… next to the host).

### The hosts table

Columns: host, cluster / group, address, node, state, **New machines**, gate, now, host key. The **☰** button at the end of the header row chooses the columns; drag a column edge to resize it (remembered in this browser, per user). The **Proxmox hosts** page lists every host at once; **Hyper-V hosts** is always in the menu.

- **New machines** — what the panel does with a machine that appears on this host: straight into the schedule, monitor only, or **as in Settings** (Settings → New machines). Takes effect at once, nothing to confirm on the host.
- **Approve version** — a new panel release may bring a new gate; hosts keep the approved one until you approve the new one.
- **Settings… → Advanced** — settings that live on the host: starting powered-off machines for their update, allowed snapshot prefixes and limits (Hyper-V: most RAM for an update, host RAM reserve, guest reboot wait, Standard checkpoint). An empty field keeps the host's value; saving needs the host's approval.
- **Allow all machines…** — only for hosts added before 0.4.4 that still carry a machine limit ([Host whitelist (removed)](Host-whitelist.md)).
- **Test**, **Enable / Disable**, **New key…** (a changed host key blocks the connection until you accept it), **Let in again…** (the host lost its key entry, e.g. after joining a cluster).
- **Remove from the panel** takes the panel's key off the host (in a cluster only with the last node). If the host does not answer it can still be removed from the panel — then delete the entry from `/root/.ssh/authorized_keys` by hand.

### How the panel reaches the hosts (advanced)

A folded section at the bottom: the panel's SSH key and its fingerprint, **Restrict to the panel address** (`from=` in the key entry, e.g. `10.0.0.5`; a new host refuses the install without it) and **the panel address as hosts see it**.

---
← [The panel and its replicas](The-panel-and-its-replicas.md) · [Contents](README.md) · [Accounts, roles and login](Accounts-roles-and-login.md) →
