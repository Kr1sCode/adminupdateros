# AdminUpdaterOS — the panel as a closed appliance

**[AdminUpdaterOS](https://github.com/Kr1sCode/adminupdateros)** is a ready virtual machine that runs only the adminupdater panel, on a system nobody has to look after by hand. You import one disk, start it and finish the setup in the browser — no Linux administration, no shell, no SSH.

Why this way: nobody patches the system under the panel by hand (the appliance updates itself as a whole signed image, every week with Debian's security fixes), the panel's data is encrypted with the VM's TPM, a bad update goes back by itself, and there is no shell or SSH to attack.

## What is inside

- **Debian 13**, built with mkosi. The system part (`/usr`) is **read-only and signed** (dm-verity); kernel, initrd and command line are **one signed file** (UKI) checked by **Secure Boot** with the AdminUpdaterOS key.
- The panel's data partition is **LUKS2**, unlocked by the VM's **TPM 2.0**; a **recovery key** is shown once on the console at first start.
- **Two copies of the system (A/B).** An update is written into the copy that is not running; after a reboot the new version must pass a **health check** (including the panel answering over HTTPS). If it fails three times in a row, the machine **boots the previous version by itself**.
- Updates come from the release [updates](https://github.com/Kr1sCode/adminupdateros/releases/tag/updates) in this repository (it always holds only the newest version; the version releases hold the `.iso` for new installs): the list of files (`SHA256SUMS`) is **OpenPGP-signed**, every file is checked against it, and an installed version is verified block by block against its signed hash before it is ever booted. A power cut in the middle of an update leaves the running version untouched; a half-written new version is thrown away and installed again next time.
- Only **HTTPS (443)** is reachable from the network; the panel runs as an unprivileged user with systemd sandboxing. The panel is always updated together with the whole system — and **the appliance does it by itself**: an hourly check on GitHub, the new version installed right away into the other A/B slot, the reboot at a quiet moment ([Updating the panel](Updating-the-panel.md)). In Machines the panel's own VM carries the badge **appliance**.
- Every release is **built and tested automatically** (first boot, Secure Boot, TPM, the panel's first run with MFA, attack surface, emergency SSH, tampered and badly signed updates, power loss during an update, A/B update, automatic rollback, factory reset) and published only after the owner's approval. Debian security fixes are picked up **every week**.

## Install

1. Download `AdminUpdaterOS_<version>_x86-64.iso`, `SHA256SUMS` and `SHA256SUMS.gpg` from the [latest release](https://github.com/Kr1sCode/adminupdateros/releases/latest) and check them:
   ```sh
   gpg --import updates.pub.gpg        # attached to the release, see the Keys page
   gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
   ```
2. Create the VM — UEFI, TPM 2.0, 2 GB RAM, 2 cores, an empty 24 GB disk (16 GB at least):
   - **Proxmox VE**: machine `q35`, BIOS `OVMF (UEFI)`, an **EFI disk without pre-enrolled keys** (the appliance enrolls its own Secure Boot key on first start), a **TPM state** disk (v2.0), the `.iso` as CD/DVD. The network card **without** the Proxmox firewall (`firewall=1` adds a second NAT on some hosts and answers get lost) — the appliance has its own firewall (only 443 in).
   - **Hyper-V**: Generation 2, the `.iso` as DVD, **Secure Boot off, the TPM on** (Settings → Security). The image is signed with the project's own Secure Boot key, which the Microsoft templates do not know — with Secure Boot on the VM stops with “The image's hash and certificate are not allowed”. Do not toggle Secure Boot after installing: it changes the TPM measurements and the disk asks for the recovery key.

   **The installer** (Polish or English) lists the disks, shows what is on the one you pick and asks before erasing it (the default answer is *Back*), checks the image's checksum, writes it and powers off. **Detach the ISO** (Proxmox: Hardware → CD/DVD → Do not use any media; Hyper-V: DVD drive → None).

   On thin storage (LVM-thin, ZFS without compression) the first start encrypts the whole data partition, so the disk takes about its full size right away.
**The installer asks** for the network (static IP, gateway, DNS — or DHCP) and the first **administrator**: account name, password and **TOTP** — a QR code on the screen to scan with the app (Aegis, Google Authenticator…), checked against the app's code. With it you sign in to the panel right away (password + code) and to the console; no setup code. "Later" skips it: then the panel's first-run page with the setup code from the console, as before.

3. Start the VM and watch its console: **write down the disk recovery key** (shown once), then open the panel address shown there, compare the certificate fingerprint and enter the **one-time setup code**. The first account gets TOTP with an activation code, exactly as in the [LXC and Docker installs](Installation.md).
4. Add hosts as usual ([Installation → Adding hosts](Installation.md#adding-hosts)) — or, when **moving an existing panel**, export its settings there (Settings → Settings backup) and restore the file on the new panel's first-run page instead of creating an account: settings, hosts, accounts and the panel's SSH key come back and the hosts keep working without being added again.

## The console menu

The VM's console shows a menu instead of a login prompt (Polish or English):

The top of the screen always shows the version, addresses, the panel's health and whether emergency SSH is on. Menu items:

- **Panel access** — the one-time setup code (while the panel waits for its first run), and for an existing account: a new password or a new TOTP activation code.
- **Network and certificate** — DHCP or a static address, host name, a new HTTPS certificate after an address change.
- **System update** — by hand (normally the appliance does it by itself): check for new versions, install the newest into the other copy and reboot, list installed versions, start the previous version.
- **Break-glass SSH** — opens SSH **for one IP address, one key and a limited time**, recorded in the audit trail; it closes by itself.
- **Diagnostics** — this boot's health check, failed services, panel and poller log, system errors, the audit trail (verify and latest records), disks and system versions.
- **Disk recovery key** — create a new one (the old one stops working).
- **Language** (Polish / English), **Reboot / power off**.
- **Factory reset** — wipes the encrypted data partition on the next start (accounts, hosts, schedules, audit); the system stays.

**The console needs a sign-in** once the panel has its first account: the whole menu is behind the administrator's **password + TOTP** (in an emergency the **disk recovery key**); signed out after **5 minutes** idle or with "Sign out"; a pause after 5 failed tries; every sign-in in the audit trail. Still restrict console access in Proxmox/Hyper-V: whoever is root on the hypervisor can do much more than the console.

**Network:** with a static address enter the **DNS servers** too (Network → DNS servers; empty = public 9.9.9.9 and 1.1.1.1) — the gateway is not always a DNS server; after a change the console checks that names resolve, otherwise system updates cannot work. On the first start the console shows what the appliance is doing (preparing the encrypted data disk with a percentage, waiting for the network, the panel's first start).

---
[Contents](README.md) · [Installation](Installation.md) →
