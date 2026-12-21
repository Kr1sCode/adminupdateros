# Troubleshooting

Common problems, grouped by where they show up: symptom → likely cause → what to do. If nothing here helps, check the [technical log](Technical-log.md) and [report a bug](Technical-log.md#report-a-bug).

## Installing and the appliance

| Symptom | Likely cause | What to do |
|---|---|---|
| The installer says the machine has no TPM 2.0 | The VM has no virtual TPM. | Add one and start again. Proxmox: Hardware → Add → TPM State v2.0. Hyper-V: Settings → Security → Enable Trusted Platform Module (Secure Boot off). |
| Hyper-V: “The image's hash and certificate are not allowed” | Secure Boot is on with a Microsoft template. | Turn Secure Boot off for this VM (Settings → Security, or `Set-VMFirmware -VMName <name> -EnableSecureBoot Off`); keep the TPM on. |
| The panel does not answer at its address | The address is the subnet's network or broadcast address (e.g. `.39` in a `/29`), or the VM is on the wrong switch/VLAN. | Use a valid host address; on Hyper-V check the VM adapter's virtual switch and VLAN. |
| System update: “Could not resolve hostname” | No working DNS, or outbound HTTPS is blocked. | Console → 2 Network and certificate → DNS servers. Allow HTTPS to `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`. |
| The appliance does not reboot into a new version | The reboot waits for a running batch, an upcoming slot or “Pause everything”. | Settings → Version shows what it waits for. Let it finish or lift the pause. |

## Signing in

| Symptom | Likely cause | What to do |
|---|---|---|
| “Invalid credentials” at the first sign-in | Wrong password or TOTP set up during installation. | On the console, sign in with the **disk recovery key** → 1 Panel access → set a new password or issue a new TOTP activation code. |
| The panel has no administrator | A factory reset was done. | Install again from the `.iso`; the first administrator is created only in the installer. |
| Login blocked: a different certificate | The Proxmox login host's certificate changed. | If it was changed on purpose, run `adminupdater pve-cert pin` over break-glass SSH. If not, find out why before you accept it. |
| Lost phone with the authenticator app | — | Use a recovery code, or ask an administrator to reset TOTP ([Accounts](Accounts-roles-and-login.md#my-account-and-sessions)). |

## Hosts

| Symptom | Likely cause | What to do |
|---|---|---|
| Add host: the host key cannot be fetched | The panel cannot reach host port 22 (routing, firewall, VPN). | Allow panel → host:22 from the panel's own address. |
| Add host: the root password does not work | SSH asks for TOTP or does not accept passwords, or the panel's address is banned. | Use “Download and paste a script on the host”. Lift any CrowdSec/fail2ban ban on the panel's address. |
| “the host refused the panel's key” | The panel's key entry was removed from the host (e.g. the host joined a cluster), or the panel's address changed. | Infrastructure → “Let in again…”. |
| “Rejected by host” | The snapshot prefix is not allowed on the host, or a host added with an older version still limits which machines the panel may touch. | Infrastructure → “Allow all machines…” and approve once on the host. |

## Updates

| Symptom | Likely cause | What to do |
|---|---|---|
| “⏸ waits for a ring” | No machine in a lower ring has updated successfully long enough ago (the “Delay between update rings” setting), or a lower-ring failure is not acknowledged. | Acknowledge the failure, run the lower ring, or use “Update now” ([Update rings](Machines.md#update-rings)). |
| Slot missed | The panel or host was unreachable, or a backup was running, until the late-slot limit passed. | Nothing to do; the machine waits for its next slot. Check the host if it repeats. |
| “update deferred until the backup ends” | A Veeam session was working on that machine. | Nothing to do; the update runs after the backup ([Backups: Veeam](Backups-Veeam.md)). |
| Snapshot failed: “snapshot feature is not available” | The container has a host-directory mount (`mp0: /path,mp=/…`) or a disk on storage without snapshots. | Check `pct config <ID>`. Turn “Snapshot before update” off (the backup stays the safety net) or move the data to ZFS, LVM-thin or Ceph. |
| No QEMU Guest Agent | The agent is not installed, not running or not enabled for the VM. | Install and start the agent in the VM and set “agent: 1”. |
| Update failed with rc=137 | Out of memory. | Turn on the RAM boost or give the container more RAM. |

## Veeam and e-mail

| Symptom | Likely cause | What to do |
|---|---|---|
| The Veeam script stopped at `[FAIL]` | One preparation step failed (rights, Veeam module, OpenSSH install, firewall, key entry). | The line says which step and why; fix it and run the script again. |
| Veeam REST: “License restrictions apply” | Veeam Community Edition does not allow the REST API. | Use the PowerShell-over-SSH connection instead. |
| No e-mails | Wrong SMTP settings, or job results set to “none”. | Settings → Notifications → **Send a test** shows the SMTP answer; check server, port, encryption, login and the job results option. Failed sends are in the [technical log](Technical-log.md). See also [Notifications](Notifications.md). |

## Reporting a bug

Settings → Log → **Report a bug**: “Copy the masked excerpt” masks addresses, names, accounts and domains, and “Report a bug on GitHub” opens a public issue. The panel sends nothing itself — **review the text before sending**.

**See also:** [AdminUpdaterOS](AdminUpdaterOS.md) · [Technical log](Technical-log.md) · [Events and Needs attention](Events-and-needs-attention.md)

---
[Contents](README.md)
