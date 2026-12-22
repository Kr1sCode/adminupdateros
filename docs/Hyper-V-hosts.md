# Hyper-V hosts

The panel manages **Hyper-V** hosts the same way as Proxmox hosts: over SSH, with nothing installed as a program. Their VMs appear on the shared Machines list. Every Hyper-V host is its own group.

## Requirements

- Windows Server 2019 or newer with the Hyper-V role.
- The built-in **OpenSSH server** turned on.
- TCP port 22 open from the panel's address to the host (firewalls and VPNs on the way included).
- An administrator account on the host (`Administrator` or `DOMAIN\admin`) for adding the host.
- In every guest: Hyper-V integration services (Heartbeat). In Linux guests `hyperv-daemons` (on Ubuntu `linux-cloud-tools`) helps but is not required.

## Adding a host

1. Turn on OpenSSH on the host. The wizard shows the exact PowerShell line (it also opens the firewall for every profile); run it in an elevated PowerShell.
2. Infrastructure → **Add a Hyper-V host**: enter the address and the administrator account.
3. Compare the host key fingerprint shown in the panel with the one on the host, then confirm it:
   `ssh-keygen -lf $env:ProgramData\ssh\ssh_host_ed25519_key.pub`
4. Choose how to let the panel in:

| Way | How |
|---|---|
| **Administrator password** | Used once, stored nowhere. |
| **Command** | One line for an elevated PowerShell; it downloads and runs the host script. The link is short-lived and one-time. |
| **Script** | Download the host script and run it yourself in an elevated PowerShell. |

The script checks administrator rights and Hyper-V, turns OpenSSH on, adds the panel's key entry (usable only from the panel's address), adds the firewall rule and prints the command for guest credentials. It shows every change it makes.

On the host you will then find:

- the firewall rule **`AdminUpdater-SSH-In`** (port 22 from the panel's address only). The built-in OpenSSH rule is not changed; if it allows everyone, the script prints the command to narrow it;
- the folder **`C:\ProgramData\AdminUpdater`** with the guest credential script `adminupdater-guestcred.ps1`.

The **Hyper-V hosts** page (under Infrastructure) shows the Windows Server version, the host's pending Windows updates, whether a reboot is required, the VM count and the connection state.

## VMs, tags and checkpoints

- Each VM gets a stable machine number, the same on every cluster node.
- Tags are `#tag` words in the VM's **notes** in Hyper-V Manager (e.g. `#au`).
- Before an update the panel takes a **Production** checkpoint. A **Standard** checkpoint is used only if you allow it in the host settings, the guest has no VSS and it is not a domain controller. A Linux guest with SSH access and no Hyper-V integration services gets a Standard one by itself (unless you set `never`).
- The panel touches only its own checkpoints.

## Updating a Windows guest

1. The VM must be running, on this node, with guest credentials stored on the host. Otherwise the job is skipped with the reason.
2. The panel checks the guest (no network needed): Heartbeat, pending reboot, key services, domain controller or not. No answer = stop, nothing changed.
3. It takes a Production checkpoint. If that fails, the update does not start.
4. If RAM boost is on, it adds RAM for the update and always gives it back afterwards.
5. It installs updates with Windows Update in the guest (all, or security only) and reboots if required and allowed.
6. Health check: Heartbeat, no pending reboot, key services running, optionally a TCP port you set (e.g. 443, 3389).
7. On failure it goes back to the checkpoint if the policy says so.

**Domain controllers** are updated but **never rolled back automatically** (risk of USN rollback). A guest whose role cannot be determined is treated as a domain controller.

Every step is in the job result; the run is in Events and the audit trail.

## Updating a Linux guest

The host reaches a Linux guest **over SSH** with a key the host generated itself. Supported: Debian/Ubuntu, RHEL/Rocky/Alma/Fedora, Alpine, Arch and SUSE.

1. The VM must be running and the host must have access to it. Hyper-V reports the guest's address (with `hyperv-daemons` in the guest), the host finds it on its network, or you enter it. Every connection checks that this very machine answers.
2. There must be enough free space on `/` (at least 1 GB by default).
3. Production checkpoint (needs `hyperv-daemons`), optional RAM boost.
4. Packages are updated as root (directly or with `sudo` without a password) and the guest is rebooted if required and allowed.
5. Health check: SSH answers, no pending reboot, no service failed because of the update, optionally a TCP port.
6. On failure: back to the checkpoint if the policy says so.

## Guest credentials

On Hyper-V **every guest needs access stored on its host** — Windows guests too. The credential is stored only on the host, encrypted; the panel keeps nothing.

What the guest account needs:

| Guest | Account |
|---|---|
| Windows | A **local** administrator of the guest (e.g. `.\Administrator`). Domain accounts are refused. For a domain controller use a dedicated account with a long password. |
| Linux | An account with `sudo` (or `root`) and its password — used once, stored nowhere. The host adds its own key and from then on logs in with it only. |

### From the panel

Administrators only; every change is confirmed with your password and TOTP code. The host needs a current gate version (Infrastructure → **Approve version** if asked).

- **One machine:** the machine page → *Access into the guest* → **Set credentials…**
  - Windows: enter account and password. The panel tests the login and stores them only if the account is an administrator of the guest.
  - Linux: choose *Linux — SSH from the host*, enter an account in the guest (with `sudo`, or `root`) and its password. The host logs in once, checks that it is the right machine, adds its key and shows every step. The password is stored nowhere. The address is found automatically; if not, enter it in *IP address*. Without a password the panel shows a command to paste in the guest.
  - If the guest's SSH refuses root, the host stays on the given account and adds a passwordless `sudo` rule for it in `/etc/sudoers.d`.
  - **Test** checks the login; **Remove own** deletes the machine's own entry.
- **Several machines:** Machines → select them → **Hyper-V credentials…** — one account and password for all (Windows or Linux, up to 16 Linux machines at once); each is checked by a login.
- **Global for a host:** *Hyper-V hosts* → the host's card — one local Windows account and one SSH key used for every guest of that host that has no own credential. A machine's own credential always wins. Typical use: a local administrator created on all servers by GPO, and one key added to all Linux guests. Domain accounts are refused here.

Credentials stored with the script on the host are never replaced from the panel. If the host refuses credential changes from the panel, it has `guestcred_panel = off` in its settings — use the script below, or change that setting.

### With the script on the host

Run in an elevated PowerShell **on the host's console or over RDP**. Replace `<VM>` with the VM name in Hyper-V.

Windows guest:

```powershell
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Set -VM <VM>
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Set -VM <VM> -DomainController
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Test -VM <VM>
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action List
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Remove -VM <VM>
```

Linux guest:

```powershell
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action SetSsh -VM <VM> [-UserName root] [-Address <guest address>] [-Port 22]
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Test -VM <VM>
```

- `SetSsh` shows the guest's host key fingerprint. Compare it with `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` run in the guest, then confirm (`-AcceptHostKey` skips the question). It prints the public key and the line to add to `~/.ssh/authorized_keys` of the user.
- `Test` logs in and checks root/sudo.
- `-KeepKey` (with `SetSsh`) accepts a changed guest host key or address without generating a new key.

## Statuses and messages

| You see | Meaning | What to do |
|---|---|---|
| **“no access into the guest”** (machine page, Needs attention) | No credential stored for this guest. | Set credentials ([Guest credentials](#guest-credentials)). |
| **“credential refused by the guest”** | The guest refused the stored login (password changed, account disabled or locked, admin rights removed, key deleted). Nothing was changed in the guest, and the host stops using that credential so retries cannot lock the account. | Fix the account in the guest, then store the credential again or run **Test** successfully. |
| **skipped** (with a reason) | VM not running, not on this node, or no credential. | Fix the stated reason; the machine is taken in its next slot. |
| **low disk** (Linux) | Less free space on `/` than required. Nothing changed. | Free space in the guest. |
| **unconfirmed** | The update started but no final result came back in time (e.g. broken connection). Not rolled back. | Check the guest by hand: installed updates, pending reboot, services. |
| **rolled back** | The update or health check failed and the VM went back to the checkpoint. | See the job result for the failing step. |
| **failed** | The update failed and no rollback was done (policy, or a domain controller). | Check the guest by hand. |
| **rollback failed** | Going back to the checkpoint did not work. | Check the VM in Hyper-V Manager at once. |

## Host settings

Besides the [common host settings](Infrastructure-hosts-and-sites.md#host-settings):

| Setting | Default | Meaning |
|---|---|---|
| `allow_standard_checkpoint` | off | Allow Standard checkpoints (see above): `on`, machine numbers or `never` (not even for Linux guests without integration services). |
| `ram_boost_max_mb` | 8192 | Most RAM added for an update; 0 = no RAM boost. |
| `ram_boost_host_reserve_mb` | 2048 | RAM the host always keeps free; with too little room less or no RAM is added. |
| `guest_reboot_wait_min` | 60 | How long to wait for a guest to come back after a reboot. |
| `guestcred_panel` | on | `off` = guest credentials can be changed only with the script on the host (listing and testing still work). |

Change them in the panel (Infrastructure → **Settings… → Advanced**) and approve on the host by running the host script (it prints “was → will be”), or with `adminupdater host-script --set key=value`.

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| Add host: the host key cannot be fetched | OpenSSH not running, or port 22 blocked between panel and host. | Run the OpenSSH line from the wizard; check firewalls/VPN for panel → host:22. |
| Add host: the administrator password does not work | The host does not accept this login over SSH. | Use the **Command** or **Script** way. |
| The host keeps losing contact every few minutes; “no answer” or exit code 255 | The host still has the receiving part of the key entry from before 0.9.2. | Infrastructure → **Settings…** next to the host → Save on the host → run the script on the host. |
| “the host refused the panel's key” | The key entry was removed, or the panel's address changed. | Infrastructure → **Let in again…** |
| Connection blocked after a host key change | The host's SSH key changed (reinstall, new sshd). | Check the fingerprint on the host (command above), then **New key…** |
| Setting credentials from the panel is not offered or is refused | Old gate version on the host, or `guestcred_panel = off`. | **Approve version**; or use the script on the host. |
| A domain account is refused | Only local guest accounts are accepted. | Create a local administrator in the guest (e.g. by GPO). |
| Windows guest skipped or not answering | VM off, on another node, or Heartbeat not OK. | Start the VM; check integration services in the guest. |
| Linux guest: no address | Hyper-V does not know the address (no `hyperv-daemons`) and the host does not see the guest on its network. | Enter the address in *IP address*, or install `hyperv-daemons` (Ubuntu: `linux-cloud-tools-virtual`). |
| Linux guest: “another machine answers” | Another system than this machine is at the address. | Correct the address and set access again. |
| Linux guest: “refused the password” | Wrong password, or `root` without password login. | Check the password; use an ordinary account with `sudo` instead of `root`. |
| Linux guest: host key changed | The guest was reinstalled or its SSH keys regenerated. | Check the fingerprint in the guest, then `SetSsh -KeepKey`. |
| Linux guest: sudo fails | The account may not use `sudo`. | Add it to the `sudo`/`wheel` group, or use another account. |
| Checkpoint fails, update does not start | VSS or integration services problem in the guest. | Fix VSS in the guest; if appropriate allow Standard checkpoints. |

More: [Troubleshooting](Troubleshooting.md).

## Disconnecting a host

Infrastructure → remove the host (removes the panel's key entry). What else the panel leaves on the host, to delete by hand if you want: the folder `C:\ProgramData\AdminUpdater` (state, job files, guest credentials, the guest-credential script), the firewall rule `AdminUpdater-SSH-In`, the OpenSSH Server feature if it was installed for the panel, and the AdminUpdater entries in the Application event log.

**See also:** [Infrastructure](Infrastructure-hosts-and-sites.md) · [Backups: Veeam](Backups-Veeam.md) · [What one update does](What-one-update-does.md)

---
[Contents](README.md)
