# Installation and deployment

AdminUpdater runs as **AdminUpdaterOS** — a closed appliance VM on **Proxmox VE or Hyper-V** that runs only the panel: a read-only, signed system (Secure Boot, dm-verity), the panel's data encrypted with the VM's TPM, A/B system updates that go back by themselves, and no shell or SSH (a console menu instead). The panel drives any number of Proxmox and Hyper-V hosts and clusters over SSH; nothing is installed on them.

## Install

1. Download `AdminUpdaterOS_<version>_x86-64.iso`, `SHA256SUMS` and `SHA256SUMS.gpg` from the [latest release](https://github.com/Kr1sCode/adminupdateros/releases/latest) and check them (`gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS`, key: `updates.pub.gpg` attached to the release, see [Keys](Keys.md)).
2. Create a VM: UEFI, TPM 2.0, 2 GB RAM, 2 cores, an empty 24 GB disk (16 GB at least), the ISO as CD/DVD.
   - **Proxmox VE**: machine `q35`, BIOS `OVMF (UEFI)`, an EFI disk **without pre-enrolled keys**, a TPM state disk (v2.0). The network card **without** the Proxmox firewall (`firewall=1` adds a second NAT on some hosts and answers get lost) — the appliance has its own firewall (only 443 in).
   - **Hyper-V**: Generation 2, **Secure Boot off, the TPM on** (Settings → Security). The image is signed with the project's own Secure Boot key, which the Microsoft templates do not know — with Secure Boot on the VM stops with “The image's hash and certificate are not allowed”. Do not toggle Secure Boot after installing: it changes the TPM measurements and the disk asks for the recovery key.
3. Start the VM: the installer (Polish or English) lists the disks, asks before it erases one (the default answer is *Back*), checks the image's checksum, writes it and powers off. Detach the ISO and start the VM again.
4. On the console of the first start: write down the **disk recovery key**, then open the panel address shown there, compare the certificate fingerprint and enter the one-time **setup code**. Create the first administrator; TOTP is required (an activation code is shown once, 10 recovery codes follow).

Step by step, with the console menu: **[AdminUpdaterOS](AdminUpdaterOS.md)**.

## Adding hosts

Infrastructure → **Add a Proxmox host** (or **Add a Hyper-V host**, see below). The wizard asks only for the **address** and the **way in**; the host key is fetched by itself — compare its fingerprint with the host's own (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`) and confirm it once. Hosts are grouped by their Proxmox cluster automatically; there are no sites to create.

| Way in | When |
|---|---|
| **Download and paste a script on the host** (recommended) | copy or download the script and paste it in Proxmox → node → Shell as root; the host does not need to reach the panel. |
| **Root login and password** | the panel logs in once and writes its key entry; the password is never stored. Not possible when SSH asks for TOTP or password login is off; repeated failures may get the panel banned by tools such as CrowdSec — then use the script. |
| *Other ways:* **short command** | a one-time line (valid 30 min): the host fetches the script from the panel and runs it only if its SHA-256 matches; needs the host to reach the panel. |
| *Other ways:* **key already there** | e.g. another cluster node; the panel just tests it. |

In a cluster root's `authorized_keys` is shared, so letting the panel into one node lets it into all; the other nodes are added in one click. Details: [Infrastructure: hosts and groups](Infrastructure-hosts-and-sites.md).

### Hyper-V hosts

Windows Server 2019 or later with its built-in OpenSSH server (the wizard shows the PowerShell line that turns it on, firewall for every profile included). Infrastructure → **Add a Hyper-V host**: the address, an administrator account (`Administrator` or `DOMAIN\admin`), the key fingerprint (`ssh-keygen -lf $env:ProgramData\ssh\ssh_host_ed25519_key.pub`) and the same ways in (the script or a command for an elevated PowerShell, or the administrator password once). Every Hyper-V host is its own group. Details: [Hyper-V hosts](Hyper-V-hosts.md).

## HTTPS

- The panel serves **HTTPS on port 443 from the first start**, with its own certificate; the fingerprint is on the VM console. Only 443 is open on the appliance.
- Behind a reverse proxy (e.g. Nginx Proxy Manager): point it at `https://<panel>:443`, then in **Settings → Connection** click **Trust this proxy**.
- A new certificate after an address change: VM console → Network and certificate.


## After installing

The **First steps** wizard opens after the first sign-in ([Getting started](Getting-started.md)):

1. Choose the machines to update (Machines → “Enable updates”); new machines go straight into the schedule unless you choose “monitor only” (Settings → New machines).
2. Set the maintenance window and lay out the schedule ([Week plan and planner](Week-plan-and-planner.md)); add a [Veeam](Backups-Veeam.md) server if your backups run there.
3. Set up [notifications](Notifications.md) (the panel's own SMTP settings).

## Updating and removing

- **Updating**: the panel comes with the whole system image, and **the appliance updates itself** — hourly check, install into the other A/B slot, reboot at a quiet moment, back by itself if the new version fails ([Updating the panel](Updating-the-panel.md)). A new gate version must then be approved on the hosts (Infrastructure → Approve version).
- **Removing**: remove each host in the panel (takes the panel's key off it), then delete the VM. Pre-update snapshots in guests are left untouched.

---
[Contents](README.md)
