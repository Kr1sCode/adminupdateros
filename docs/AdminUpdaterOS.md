# AdminUpdaterOS: installation and console

**[AdminUpdaterOS](https://github.com/Kr1sCode/adminupdateros)** is a ready-made virtual machine that runs only the adminupdater panel. You install it from one `.iso`, create the first administrator in the installer and then work in the browser. There is no Linux to administer and no shell (except break-glass SSH, which you open from the VM console for one address and a limited time).

- From the network only **HTTPS (443)** is reachable; port 80 only redirects to it.
- The system updates itself ([Updating the panel](Updating-the-panel.md)).
- Your data is kept on an encrypted disk inside the VM.
- In Machines the panel's own VM has the badge **appliance**.

## Requirements

UEFI, **TPM 2.0**, 2 GB RAM, 2 cores, an empty 24 GB disk (16 GB minimum), the `.iso` attached as CD/DVD.

| Hypervisor | Settings |
|---|---|
| **Proxmox VE** | Machine `q35`, BIOS `OVMF (UEFI)`, an EFI disk **without pre-enrolled keys**, a **TPM State v2.0** disk. Turn the **Proxmox firewall off on the network card** (otherwise replies can get lost); the appliance has its own firewall. |
| **Hyper-V** | **Generation 2**, **TPM on, Secure Boot off** (Settings → Security). With Secure Boot on, the VM stops with “The image's hash and certificate are not allowed”. **Do not change Secure Boot or TPM after installing**: the disk will then ask for the recovery key. |

On thin storage (LVM-thin, ZFS without compression) the disk takes almost its full size right after the first start.

## Install

1. Download `AdminUpdaterOS_<version>_x86-64.iso`, `SHA256SUMS` and `SHA256SUMS.gpg` from the [latest release](https://github.com/Kr1sCode/adminupdateros/releases/latest) and check them (key fingerprint: [Keys](Keys.md)):
   ```sh
   gpg --import updates.pub.gpg
   gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
   ```
2. Create the VM (see Requirements) and start it from the `.iso`. The installer and the console are in English only.
3. Follow the installer:
   - If it says there is **no TPM 2.0**, add one (Proxmox: Hardware → Add → TPM State v2.0; Hyper-V: Settings → Security → Enable Trusted Platform Module, Secure Boot off).
   - Choose the disk. The installer shows what is on it and asks before erasing it (default answer *Back*).
   - Set the network: DHCP or a static address, gateway and DNS. The subnet's network and broadcast addresses are refused.
   - Create the **first administrator**: account name, password (twice) and **TOTP** (scan the QR code, type the 6-digit code). This step cannot be skipped; there is no setup page in the browser.
   - The VM powers off.
4. **Detach the ISO** (Proxmox: Hardware → CD/DVD → Do not use any media; Hyper-V: DVD drive → None) and start the VM.

## First start

1. The data disk is prepared (progress bar).
2. The **disk recovery key** is shown **once**. Write it down and keep it safe. It is not a login; it unlocks the console in an emergency.
3. The **TOTP recovery codes** are shown **once**. Keep them.
4. Open the panel address shown on the console, compare the certificate fingerprint and sign in with the installer's account. The [First steps](Getting-started.md) wizard opens.

If the panel says it has no administrator (e.g. after a factory reset), install again from the `.iso`.

**Moving an existing panel:** in the old panel export the settings (Settings → Settings backup). On the new appliance sign in and use “Restore from a file…”. Settings, hosts, accounts and the panel's SSH key come back and the hosts keep working ([Settings](Settings.md)).

## HTTPS

- The panel uses HTTPS on port 443 from the first start, with its own certificate. The fingerprint is on the console.
- Behind a reverse proxy (e.g. Nginx Proxy Manager): point it at `https://<panel>:443`, then Settings → Connection → **Trust this proxy**.
- After changing the address, create a new certificate: console → 2 Network and certificate.

## The console

The VM console shows a menu. The top bar shows the version, addresses, the panel's health and whether break-glass SSH is on. To use the menu, sign in with an administrator's **password + TOTP** (in an emergency: the **disk recovery key**). The console signs you out after a few minutes idle. Still restrict who can open the VM console in Proxmox/Hyper-V.

| Item | Use it to |
|---|---|
| **1 Panel access** | See the panel address and certificate fingerprint; set a new password or issue a new TOTP activation code for an account (valid 72 h, single use). |
| **2 Network and certificate** | Change DHCP / static address, DNS servers, host name; create a new HTTPS certificate. |
| **3 System update** | Update by hand (normally automatic): check, install and reboot, list versions, start the previous version. |
| **4 Break-glass SSH** | Open SSH for **one IP address and one key, for a limited time**. It closes by itself and is recorded in the audit trail. |
| **5 Diagnostics** | Health check, failed services, panel log, system errors, audit trail, **network test**, disks, versions. |
| **6 Disk recovery key** | Create a new recovery key (the old one stops working). |
| **8 Reboot / power off** | Reboot or power off the VM. |
| **9 Factory reset** | Erase all panel data (accounts, hosts, schedules, audit) on the next start. Then install again from the `.iso`. |
| **0 Sign out** | End the console session. |

### Common console tasks

- **Static address:** also enter DNS servers (2 → DNS servers; empty = 9.9.9.9 and 1.1.1.1). Without working DNS, system updates fail.
- **Health shows “checking…” (yellow) after a start:** wait a few minutes. Only **problem** means the health check really failed; then look at 5 Diagnostics.
- **Network problems:** run 5 → network test. It checks addresses, gateway, DNS, internet access, the update source and the clock, optionally also one host you type in (address, or address:port). The last line says what to fix first, e.g. *“Internet works, DNS does not: fix the DNS servers (menu 2)”*.

## Break-glass SSH and command line

Use this only when support asks for it. Open break-glass SSH (console → 4), connect as root and run `adminupdater …`:

| Command | Purpose |
|---|---|
| `status`, `version`, `key` | state, version, the panel's SSH key |
| `host add\|list\|test\|remove`, `host-script …` | manage hosts and host settings |
| `site add\|list` | groups |
| `user list\|add\|passwd\|del\|role\|enable\|disable\|totp-off\|recovery\|enroll` | accounts |
| `auth show`, `auth policy …` | login policy |
| `update check\|apply` | updates |
| `pve-cert show\|pin\|off` | the saved Proxmox certificate |
| `tls off`, `tls allow-http on\|off` | back to HTTP; allow logins over plain HTTP |
| `audit verify`, `audit tail [N]` | check the audit trail; show newest records |
| `settings export FILE`, `settings import FILE` | settings backup |
| `license`, `license install FILE`, `license remove` | licence |

## Removing

Remove each host in the panel (this takes the panel's key off the host), then delete the VM. Snapshots in guests stay.

**See also:** [Getting started](Getting-started.md) · [Updating the panel](Updating-the-panel.md) · [Accounts and login](Accounts-roles-and-login.md) · [Troubleshooting](Troubleshooting.md)

---
[Contents](README.md)
