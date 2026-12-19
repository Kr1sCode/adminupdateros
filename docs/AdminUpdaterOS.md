# AdminUpdaterOS: installation and console

**[AdminUpdaterOS](https://github.com/Kr1sCode/adminupdateros)** is the closed appliance VM that runs only the adminupdater panel: you install it from one `.iso`, create the first administrator in the installer and then work in the browser — no Linux administration, no shell, no SSH.

## What is inside

- A **read-only, signed system** based on Debian 13, started with **Secure Boot** using the AdminUpdaterOS key; Debian security fixes arrive every week.
- An **encrypted data disk sealed to the VM's TPM 2.0**.
- **Two system copies (A/B)**: an update goes into the idle copy and must pass a health check after the reboot, otherwise the previous version starts by itself ([Updating the panel](Updating-the-panel.md)).
- Only **HTTPS (443)** is reachable from the network; no shell, no SSH (except break-glass SSH from the console). In Machines the panel's own VM carries the badge **appliance**.

## Requirements

UEFI, **TPM 2.0**, 2 GB RAM, 2 cores, an empty 24 GB disk (16 GB at least), the `.iso` as CD/DVD.

| Hypervisor | Settings |
|---|---|
| **Proxmox VE** | machine `q35`, BIOS `OVMF (UEFI)`, an EFI disk **without pre-enrolled keys** (the appliance enrolls its own key), a **TPM State v2.0** disk. Network card **without** the Proxmox firewall (`firewall=1` adds a second NAT on some hosts and answers get lost) — the appliance has its own firewall. |
| **Hyper-V** | **Generation 2**, **TPM on, Secure Boot off** (Settings → Security). The image is signed with the project's own key, which Microsoft's templates do not know — with Secure Boot on the VM stops with “The image's hash and certificate are not allowed”. **Do not toggle Secure Boot after installing**: it changes the TPM measurements and the disk asks for the recovery key. The start-up image carries the Hyper-V drivers. |

On thin storage (LVM-thin, ZFS without compression) the first start encrypts the whole data partition, so the disk takes about its full size at once.

## Install

1. Download `AdminUpdaterOS_<version>_x86-64.iso`, `SHA256SUMS` and `SHA256SUMS.gpg` from the [latest release](https://github.com/Kr1sCode/adminupdateros/releases/latest) and check them (key fingerprint: [Keys](Keys.md)):
   ```sh
   gpg --import updates.pub.gpg
   gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
   ```
2. Create the VM (see Requirements) and start it from the `.iso`. The installer is **in English only**, like the console (the console font on Hyper-V has no Polish letters).
3. The installer:
   - **refuses to go on without a TPM 2.0** and says how to add one (Proxmox: Hardware → Add → TPM State v2.0; Hyper-V: Settings → Security → Enable Trusted Platform Module, Secure Boot off);
   - lists the disks, shows what is on the chosen one and asks before erasing it (default answer *Back*), checks the image's checksum and writes it;
   - asks for the network: DHCP or a static address, gateway, DNS. The network and broadcast addresses of the subnet are refused (e.g. `.39` in a `/29`);
   - creates the **first administrator**: account name, password typed twice, **TOTP** (a QR code on screen plus the key as text; the 6-digit code from the app is checked). This step **cannot be skipped** — there is no first-run page in the browser and no setup code;
   - powers off.
4. **Detach the ISO** (Proxmox: Hardware → CD/DVD → Do not use any media; Hyper-V: DVD drive → None) and start the VM.

## First start

1. The encrypted data disk is prepared (progress bar).
2. The **disk recovery key** is shown **once** — write it down. It is not a login: it unlocks the console in an emergency.
3. The **TOTP recovery codes** are shown **once** — keep them.
4. Open the panel address shown on the console, compare the certificate fingerprint and sign in with the installer's account (password + code). The [First steps](Getting-started.md) wizard opens.

If the panel has no administrator (e.g. after a factory reset), the browser and the console say so: install again from the `.iso`.

**Moving an existing panel:** export its settings (Settings → Settings backup), then on the new appliance sign in and restore the file there (“Restore from a file…”): settings, hosts, accounts and the panel's SSH key come back and the hosts keep working ([Settings](Settings.md)).

## HTTPS

- HTTPS on port 443 from the first start, with the appliance's own certificate; the fingerprint is on the console.
- Behind a reverse proxy (e.g. Nginx Proxy Manager): point it at `https://<panel>:443`, then Settings → Connection → **Trust this proxy**.
- A new certificate after an address change: console → 2 Network and certificate.

## The console

The console shows a menu instead of a login prompt: black background, grey dialogs, green selection, the author's site on the right of the top bar. The top always shows the version, addresses, the panel's health and whether break-glass SSH is on.

| Item | What it does |
|---|---|
| **1 Panel access** | Panel address and certificate fingerprint; for an existing account: set a new password or issue a new TOTP activation code (72 h, single use). |
| **2 Network and certificate** | DHCP / static address / DNS servers / host name / new HTTPS certificate. Network and broadcast addresses are refused. |
| **3 System update** | By hand (normally automatic): check, install the newest into the other copy and reboot, list versions, start the previous version. |
| **4 Break-glass SSH** | SSH for **one IP, one key, a limited time**, recorded in the audit trail; closes by itself. |
| **5 Diagnostics** | Boot health check, failed services, panel log, system errors, audit trail (verify, latest records), disks, versions. |
| **6 Disk recovery key** | Create a new one (the old one stops working). |
| **8 Reboot / power off** | Reboot or power off the VM. |
| **9 Factory reset** | Wipes the encrypted data partition on the next start (accounts, hosts, schedules, audit); the system stays. Afterwards install again from the `.iso`. |
| **0 Sign out** | Ends the console session. |

- **Sign-in:** the whole menu needs the administrator's **password + TOTP** (in an emergency the **disk recovery key**). Signed out after **5 minutes** idle; a pause after 5 failed tries; every sign-in is in the audit trail. Still restrict console access in Proxmox/Hyper-V.
- **DNS:** with a static address enter DNS servers too (2 → DNS servers; empty = 9.9.9.9 and 1.1.1.1). The console checks that names resolve — without it system updates fail.

## Break-glass SSH and command line

For support, open break-glass SSH (console → 4) and run `adminupdater …` as root:

| Command | Purpose |
|---|---|
| `status`, `version`, `key` | state, version, the panel's SSH key |
| `host add\|list\|test\|remove`, `host-script [--allowed …] [--from IP] [--set KEY=VALUE]` | hosts; host settings, e.g. `--set allow_power_on=116,118` |
| `site add\|list` | groups |
| `user list\|add NAME [--role admin\|operator\|viewer] [--source local\|pve]\|passwd\|del\|role\|enable\|disable\|totp-off\|recovery\|enroll` | accounts |
| `auth show`, `auth policy [--idle MIN] [--require-totp on\|off]` | login policy |
| `update check\|apply` | updates |
| `pve-cert show\|pin\|off` | the pinned Proxmox certificate |
| `tls off`, `tls allow-http on\|off` | back to HTTP; logins over plain HTTP |
| `audit verify`, `audit tail [N]` | check the audit log's integrity; newest records |
| `settings export FILE`, `settings import FILE [--yes]` | encrypted settings backup |
| `license`, `license install FILE`, `license remove` | licence |

## Removing

Remove each host in the panel (takes the panel's key off it), then delete the VM. Snapshots in guests stay.

**See also:** [Getting started](Getting-started.md) · [Updating the panel](Updating-the-panel.md) · [Accounts and login](Accounts-roles-and-login.md) · [Troubleshooting](Troubleshooting.md)

---
[Contents](README.md)
