# Hyper-V hosts

adminupdater also drives **Hyper-V** hosts (Windows Server 2019 or newer), in the same panel as Proxmox. Add a host in **Infrastructure → “Add Hyper-V host”**. A site has one platform, so the first Hyper-V host creates a Hyper-V site (the wizard suggests `hyperv`) and the next ones join it. With the first Hyper-V site the **“Hyper-V hosts”** menu appears by itself: Windows Server version, the host's pending Windows updates, reboot required, number of VMs and the connection. VMs are on the shared “Machines” list.

### What lands on the host — nothing is installed as a program

There is no adminupdater service, agent or program on the host. There are only:

1. **One entry of the panel's key** in `C:\ProgramData\ssh\administrators_authorized_keys` (Windows' built-in OpenSSH server). The entry is restricted to the panel's address (`from=`, required) and has a **forced command**: the key cannot open a console — it can only start the gate. The same entry holds the **host's settings** (whitelist, consents, limits) and the **SHA-256 of the approved gate version**.
2. **A firewall rule** `AdminUpdater-SSH-In` — port 22 from the panel's address only. The built-in OpenSSH rule is left alone; if it allows everyone, the script prints a warning with the exact command to scope it.
3. **A working folder** `C:\ProgramData\AdminUpdater` — owner Administrators, access for SYSTEM and Administrators only, checked before every use (foreign files, links and wrong permissions are removed or fixed). It holds job batches and results, state markers (e.g. a raised RAM), encrypted guest credentials and the **guest-credential script** `adminupdater-guestcred.ps1`.

**The gate** (`adminupdater-gate.ps1`) **does not sit on the host's disk as a program**: the panel sends it with every connection, and a small starter in the key entry hashes it and runs it **only** if the SHA-256 matches the approved one. Changed code (e.g. after the panel was taken over) is refused. A new gate version works only after **“Approve version”**, i.e. the host's administrator running the host script again — it then prints the changes in the settings.

**Why a gate rather than plain administrator commands?** A panel with full administrator access to the hosts would be the key to the whole fleet. The gate is a narrow neck: the **host** decides which VMs may be touched, which checkpoints are made, how much RAM is added, whether VMs are powered on — and runs approved code only. A taken-over panel cannot go past those limits (NIS2: least privilege, change control).

### Adding a host and delivering the host script

1. Infrastructure → **Add Hyper-V host** → site, address, administrator account (default `Administrator`).
2. Compare the host key fingerprint: `ssh-keygen -lf $env:ProgramData\ssh\ssh_host_ed25519_key.pub` — the panel pins it and will not talk to another server.
3. Let the panel in, one of three ways (in each the script is built by the panel from the signed package) — below.

- **Administrator password** — used once, stored nowhere (through a private pipe to `sshpass`, never on a command line). The script goes over standard input as one base64 line; the command line carries only a small receiver, so there is no length limit.
- **Command** — one line for an elevated PowerShell: downloads the script from the panel with a one-time link (30 min, 3 uses), checks its SHA-256 and only then runs it.
- **Script** — a file to download and run yourself.

The host script: checks administrator rights and Hyper-V; checks the address restriction **first** (no `from=` — it refuses before installing anything); turns OpenSSH on; writes the key entry (keeping the existing `from=` and the host's settings, printing the changes); sets the firewall rule; writes `adminupdater-guestcred.ps1` into the working folder (after checking its SHA-256) and prints the command for storing guest credentials.

### How the panel talks to the host

- Every call is a separate SSH connection with the panel's key to the pinned host key. The starter in the entry reads the gate it was sent, checks the hash and runs it with the settings from the entry (the panel cannot change them).
- Short calls (`hello`, inventory, results) answer at once. **Job batches** (checkpoints, checks, updates — may take hours) are saved in the working folder and run as a one-time **Task Scheduler task** (SYSTEM, 24 h limit); the task's starter checks the code hash again. A dropped connection breaks nothing.
- The panel collects the results and acknowledges them (`ack`) — only the batches it sent itself. Results have a size limit; text from guests is trimmed.
- Per batch: up to 50 checkpoint-making jobs, up to 3 guest updates; one batch at a time per host.

### VMs, numbers and tags

- Hyper-V VMs have GUIDs; the panel gives each a stable **6-digit number** derived from the GUID (the same on every cluster node). Every job also carries the GUID — the host refuses a job whose number would point at another VM; VMs with colliding numbers never match a numeric whitelist entry (use a tag).
- Tags are `#tag` words in a VM's **notes** (e.g. `#au`); the whitelist may contain `tag:au`.
- The panel recognises its own container and replicas by MAC address.

### Checkpoints

- **Production** — consistent (VSS in Windows, file system freeze in Linux) or none. A Standard one only when the host allows it (`allow_standard_checkpoint`), the guest has no VSS and it is known not to be a domain controller.
- The panel touches only its own checkpoints (prefixes `snapshot_prefixes`, default `preupd,auto`). Rotation: at `max_managed_snapshots` (default 10) the oldest own checkpoint is removed. Between two checkpoints of one VM at least `snapshot_min_interval_min` (default 5 min) must pass — the host refuses earlier jobs (flood protection).

### Updating a Windows guest — step by step

1. **Preconditions**: the VM runs, is on this node (PowerShell Direct works locally) and the host has its credential — otherwise the job is skipped with the reason.
2. **Guest check** over PowerShell Direct (no network, through the Hyper-V bus): boot time, pending reboot, domain controller or not, key services. No answer = stop, nothing changed. The Heartbeat service must report OK.
3. **Domain controller**: updated, but **never** rolled back automatically (USN rollback risk); an unknown state counts as a DC.
4. **Checkpoint before the update** (Production). If it fails — the update does not start.
5. **More RAM** for the update (when on): Dynamic Memory — the maximum is raised; static memory — added at runtime (generation 2). The host keeps a reserve of `max(ram_boost_host_reserve_mb, 10% of host RAM)` and never exceeds `ram_boost_max_mb`; not enough room = less or none. A marker is written first — after a crash the next batch puts the RAM back.
6. **A pending reboot** from an earlier update first (otherwise the same update would install forever).
7. **Install**: a one-time Task Scheduler task in the guest (SYSTEM, 6 h limit) runs the Windows Update agent; the host asks for the result every 20 s over PowerShell Direct. Scope: all or security only. No result in time = “unconfirmed” (nothing is rolled back — a human looks).
8. **Reboot** when required (and allowed by the VM's policy) — patiently, up to `guest_reboot_wait_min` (default 60 min), as Windows spends long “working on updates” after a big update. The guest must come back with a **new boot time**.
9. **Health check**: Heartbeat within the time limit; optionally a TCP port (e.g. 443, 3389, 5985); no pending reboot; key services running (DC: NTDS, Netlogon, KDC, W32Time and the SYSVOL/NETLOGON shares; DNS, DHCP when present). Up to 6 tries 30 s apart — services need a moment after a boot.
10. **Afterwards**: a new check of what is still pending; **RAM goes back** to the earlier value (always, after an error too).
11. **On failure**: back to the checkpoint if the VM's policy says so and it is not a DC; result: “rolled back”, “failed” or “rollback failed”.

Every step lands in the result (with the log tail), and the whole run in the panel's events and audit trail.

### Guest credentials (Windows)

For PowerShell Direct the host needs an administrator account **in the guest**. The panel never sees it — the host's administrator stores it, **on the host**, with the script the host script put into the working folder:

- `& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Set -VM web01` — asks for the account: the guest's **local** administrator only (`.\Administrator`); domain accounts are refused, for a domain controller the `-DomainController` switch (a dedicated account, a long password).
- `-Action Test -VM web01` (a PowerShell Direct sign-in), `-Action List`, `-Action Remove -VM web01`.

The password is encrypted with **DPAPI, machine key**, separately from the account name, bound to the VM's GUID; the file is readable by SYSTEM and Administrators only. The password never passes through command parameters, so it does not reach PowerShell logs or a SIEM. The script is UTF-8 with a BOM (Windows PowerShell 5.1 reads it correctly) and is refreshed with every “Approve version”.

### Host settings (in its key entry)

- `allowed_ctids` — the whitelist: numbers, `tag:name`, `*`.
- `snapshot_prefixes` (preupd,auto), `max_managed_snapshots` (10), `snapshot_min_interval_min` (5), `allow_standard_checkpoint` (off).
- `ram_boost_max_mb` (8192; 0 = no RAM boost), `ram_boost_host_reserve_mb` (2048, the minimum), `guest_reboot_wait_min` (60).

Change them in the panel and approve with the host script (it prints “was → will be”) or from the panel console: `adminupdater host-script --set key=value`.

### Disconnecting a host

Infrastructure → remove the host (the `revoke` call removes exactly the panel's entry); on the host, optionally the folder `C:\ProgramData\AdminUpdater` and the rule `AdminUpdater-SSH-In`. Nothing else stays.

### Linux on Hyper-V

Checkpoints and inventory work; updating inside a Linux guest (over SSH in the guest) comes in a later version — until then such jobs are skipped with the reason.

---
← [Updating and rebooting hosts](Updating-and-rebooting-hosts.md) · [Contents](README.md) · [The panel and its replicas](The-panel-and-its-replicas.md) →
