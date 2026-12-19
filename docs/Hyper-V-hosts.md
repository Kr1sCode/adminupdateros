# Hyper-V hosts

The panel drives **Hyper-V** hosts (Windows Server 2019 or newer) the same way as Proxmox: over SSH with one restricted key entry, nothing installed as a program; their VMs are on the shared Machines list.

## What lands on the host

- **One entry of the panel's key** for Windows' built-in OpenSSH server, usable only from the panel's address. It can only start the gate — no console. The host's settings (consents and limits) live with it; a new gate version runs only after you **approve** it (Infrastructure → Approve version).
- **A firewall rule** `AdminUpdater-SSH-In`: port 22 from the panel's address only. The built-in OpenSSH rule is left alone; if it allows everyone, the script prints the command to scope it.
- **A working folder** `C:\ProgramData\AdminUpdater` (SYSTEM and Administrators only, checked before every use): job batches, results, encrypted guest credentials and the script `adminupdater-guestcred.ps1`.

Why a gate: a panel with full administrator access would be the key to the whole fleet. Here the **host** decides which checkpoints are made, how much RAM is added and whether VMs are started; a taken-over panel cannot go past that.

## Adding a host

1. Turn on OpenSSH (the wizard shows the PowerShell line, firewall for every profile included).
2. Infrastructure → **Add a Hyper-V host**: address, administrator account (`Administrator` or `DOMAIN\admin`).
3. Compare the host key fingerprint: `ssh-keygen -lf $env:ProgramData\ssh\ssh_host_ed25519_key.pub`.
4. Let the panel in:

| Way | How |
|---|---|
| **Administrator password** | Used once, stored nowhere. |
| **Command** | One line for an elevated PowerShell; downloads the script with a one-time link (30 min, 3 uses), checks it and runs it. |
| **Script** | Download and run it yourself. |

The script checks administrator rights and Hyper-V, refuses to go on without the panel-address restriction, turns OpenSSH on, writes the key entry (keeping the existing settings and printing changes), sets the firewall rule and prints the command for guest credentials.

Every Hyper-V host is its own group. The **Hyper-V hosts** page shows the Windows Server version, the host's pending Windows updates, reboot required, VM count and the connection.

## VMs and checkpoints

- Each VM gets a stable **6-digit number** (the same on every cluster node). Tags are `#tag` words in a VM's **notes** (e.g. `#au`).
- **Production** checkpoints (VSS in Windows, file system freeze in Linux); a **Standard** one only when the host allows it, the guest has no VSS and it is known not to be a domain controller.
- The panel touches only its own checkpoints, within the host's limits ([Host settings](#host-settings)).
- Per batch: up to 50 checkpoint jobs, up to 3 guest updates; one batch at a time per host.

## Updating a Windows guest

1. **Preconditions:** the VM runs, is on this node and the host has its guest credential — otherwise skipped with the reason.
2. **Guest check** over PowerShell Direct (no network needed): boot time, pending reboot, domain controller or not, key services; Heartbeat must be OK. No answer = stop, nothing changed.
3. **Domain controller:** updated, **never** rolled back automatically (USN rollback risk); unknown counts as a DC.
4. **Production checkpoint**; if it fails, the update does not start.
5. **More RAM** (when on): raised within `ram_boost_max_mb`, keeping a host reserve of at least `ram_boost_host_reserve_mb` or 10 % of host RAM; too little room = less or none.
6. A **pending reboot** from an earlier update is done first.
7. **Install** with Windows Update in the guest (all or security only, 6 h limit). No result in time = “unconfirmed” (not rolled back — a human looks).
8. **Reboot** when required and allowed, waiting up to `guest_reboot_wait_min` (60 min); the guest must come back with a new boot time.
9. **Health check:** Heartbeat; optionally a TCP port (e.g. 443, 3389, 5985); no pending reboot; key services (DC: NTDS, Netlogon, KDC, W32Time, SYSVOL/NETLOGON shares; DNS, DHCP when present). Up to 6 tries 30 s apart.
10. **Afterwards:** pending updates checked again; **RAM goes back** (always, after an error too).
11. **On failure:** back to the checkpoint if the policy says so and it is not a DC; result “rolled back”, “failed” or “rollback failed”.

Every step is in the result, the run in Events and the audit trail. **Linux guests on Hyper-V:** checkpoints and inventory work; updates inside the guest come later — until then such jobs are skipped with the reason.

## Guest credentials

PowerShell Direct needs an administrator account **in the guest**. The panel never sees it — the host's administrator stores it on the host:

- `& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Set -VM web01` — the guest's **local** administrator only (`.\Administrator`); domain accounts are refused; for a domain controller add `-DomainController` (a dedicated account, a long password).
- `-Action Test -VM web01`, `-Action List`, `-Action Remove -VM web01`.

The password is encrypted on the host, bound to the VM, readable only by SYSTEM and Administrators, and never passes through command parameters (so it does not reach PowerShell logs or a SIEM).

## Host settings

Besides the [common host settings](Infrastructure-hosts-and-sites.md#host-settings):

| Setting | Default | Meaning |
|---|---|---|
| `allow_standard_checkpoint` | off | Allow Standard checkpoints (see above). |
| `ram_boost_max_mb` | 8192 | Most RAM added for an update; 0 = no RAM boost. |
| `ram_boost_host_reserve_mb` | 2048 | RAM the host always keeps (minimum). |
| `guest_reboot_wait_min` | 60 | How long to wait for a guest reboot. |

Change them in the panel and approve with the host script (it prints “was → will be”), or `adminupdater host-script --set key=value`.

## Disconnecting a host

Infrastructure → remove the host (removes exactly the panel's key entry). Optionally delete `C:\ProgramData\AdminUpdater` and the rule `AdminUpdater-SSH-In` on the host. Nothing else stays.

**See also:** [Infrastructure](Infrastructure-hosts-and-sites.md) · [Backups: Veeam](Backups-Veeam.md) · [What one update does](What-one-update-does.md)

---
[Contents](README.md)
