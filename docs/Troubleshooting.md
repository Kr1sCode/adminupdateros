# Troubleshooting

Common problems and their fixes, grouped by where they show up; if nothing here helps, [report a bug](Technical-log.md#report-a-bug).

## Installing and the appliance

| Problem | Fix |
|---|---|
| **The installer says the machine has no TPM 2.0** | Add one and start again — Proxmox: Hardware → Add → TPM State v2.0; Hyper-V: Settings → Security → Enable Trusted Platform Module (Secure Boot off). |
| **Hyper-V: “The image's hash and certificate are not allowed”** | Secure Boot is on with a Microsoft template. Turn it off for this VM (Settings → Security, or `Set-VMFirmware -VMName <name> -EnableSecureBoot Off`) and keep the TPM on. |
| **The panel does not answer at its address** | Check the address is not the subnet's network or broadcast address (e.g. `.39` in a `/29`); on Hyper-V check the VM adapter's virtual switch and VLAN. |
| **System update: “Could not resolve hostname”** | DNS: console → 2 Network and certificate → DNS servers. Also allow HTTPS to `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`. |
| **The appliance does not reboot into a new version** | Settings → Version says what the reboot waits for (a running batch, a slot within 30 minutes, “Pause everything”). |

## Signing in

| Problem | Fix |
|---|---|
| **“Invalid credentials” at the first sign-in** | Sign in on the console with the **disk recovery key** → 1 Panel access → set a new password or issue a new TOTP activation code. |
| **The panel has no administrator** (e.g. after a factory reset) | Install again from the `.iso`; the first administrator is created only in the installer. |
| **Login blocked: a different certificate** | If the Proxmox certificate was changed on purpose: `adminupdater pve-cert pin`. |

## Hosts

| Problem | Fix |
|---|---|
| **Add host: the host key cannot be fetched** | The panel connects to host port 22 from its own address; routing and firewalls (e.g. a VPN) must let panel → host:22 through. |
| **Add host: the root password does not work** | SSH asks for TOTP or takes no password — use “Download and paste a script on the host”. Lift any CrowdSec/fail2ban ban on the panel's address. |
| **“the host refused the panel's key”** | The key entry is gone (e.g. the host joined a cluster) or the panel's address changed: Infrastructure → “Let in again…”. |
| **“Rejected by host”** | The snapshot prefix is not allowed on the host, or the host was added before 0.4.4. The **host whitelist was removed in 0.4.4** — machines are chosen in the panel — but such a host may still carry its old machine limit: Infrastructure → “Allow all machines…”, approve once on the host. |

## Updates

| Problem | Fix |
|---|---|
| **A machine waits for a ring** (“⏸ waits for a ring”) | No machine of a lower ring was updated successfully at least N hours ago within the last 7 days, or a lower-ring failure is not yet acknowledged. Acknowledge it, run the lower ring, or use “Update now” ([Update rings](Machines.md#update-rings)). |
| **Slot missed** | The panel or host was unreachable, or a backup was running, past the late-slot limit. The machine waits for its next slot. |
| **“update deferred until the backup ends”** | A Veeam session was working on that machine; the update waits for it ([Backups: Veeam](Backups-Veeam.md)). |
| **Snapshot failed: “snapshot feature is not available”** | The machine has a host-directory mount (`mp0: /path,mp=/…`) or a disk on storage without snapshots; check `pct config <ID>`. Turn “Snapshot before update” off (the backup stays the safety net) or move the data to ZFS, LVM-thin or Ceph. |
| **No QEMU Guest Agent** | Install and start the agent in the VM and set “agent: 1”. |
| **rc=137** | Out of memory: turn on the RAM boost or give the container more RAM. |

## Veeam and e-mail

| Problem | Fix |
|---|---|
| **The Veeam script stopped at `[FAIL]`** | The line says which step failed and why (rights, Veeam module, OpenSSH install, firewall, key entry); fix that and run the script again. |
| **Veeam REST: “License restrictions apply”** | Community Edition closes the REST API — use PowerShell over SSH. |
| **No e-mails** | Settings → Notifications → **Send a test** shows the SMTP answer; check server, port, encryption, login and that job results are not “do not send”. Failed sends are in the [technical log](Technical-log.md). |

## Reporting a bug

Settings → Log → **Report a bug**: “Copy the masked excerpt” masks addresses, names, accounts and domains, and “Report a bug on GitHub” opens a public issue. The panel sends nothing itself — **review the text before sending**.

**See also:** [AdminUpdaterOS](AdminUpdaterOS.md) · [Technical log](Technical-log.md) · [Events and Needs attention](Events-and-needs-attention.md)

---
[Contents](README.md)
