# AdminUpdaterOS

**AdminUpdater** runs scheduled updates for a whole Proxmox VE and Hyper-V fleet: a snapshot before each update (on by
default), an optional health check and automatic rollback (off by default — you switch them on), maintenance windows
that avoid vzdump/PBS and Veeam backups, approvals and an audit trail for NIS2.
It ships as a closed appliance VM that updates itself.

**[⬇ Download the newest release (.iso)](https://github.com/Kr1sCode/adminupdateros/releases/latest)** ·
**[Documentation](docs/README.md)** · **[Dokumentacja po polsku](docs/PL-Start.md)**

- **Closed appliance:** read-only, signed system; Secure Boot on Proxmox VE (on Hyper-V the VM runs with Secure Boot off);
  the panel's data encrypted with the VM's TPM 2.0 — which belongs to the hypervisor, so protect access to it.
- **No shell, no SSH:** the console shows a menu (status, panel access, network, system update, diagnostics,
  recovery key, factory reset). Break-glass SSH can be opened from the console for a limited time and is recorded in the audit trail.
- **Only HTTPS** is reachable from the network (port 80 only redirects to it).
- **Free for 1 host and 5 machines**; bigger fleets need a yearly licence (Pro 5, Pro 20, Unlimited) — see
  [Licensing and editions](docs/Licensing.md) · [Licencja](docs/PL-Licencja.md).

## Install

1. Download `AdminUpdaterOS_<version>_x86-64.iso`, `SHA256SUMS`, `SHA256SUMS.gpg` and `updates.pub.gpg` from the
   [newest release](https://github.com/Kr1sCode/adminupdateros/releases/latest).
2. Check the key fingerprint against [Keys](docs/Keys.md), then check the files:

   ```sh
   gpg --import updates.pub.gpg
   gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
   ```

3. Create the VM: UEFI, TPM 2.0, 2 GB RAM, 2 cores, an empty 24 GB disk (16 GB minimum), the ISO as CD/DVD.
   - **Proxmox VE:** machine `q35`, BIOS `OVMF (UEFI)`, an EFI disk **without pre-enrolled keys**, a TPM state disk (v2.0).
   - **Hyper-V:** Generation 2, TPM on, **Secure Boot off**. Do not toggle Secure Boot after installing.
4. Start the VM. The installer (English only) asks which disk to erase, the network settings and the first
   administrator (password + TOTP), then powers off.
5. Detach the ISO and start the VM again.
6. On the console, write down the **disk recovery key** and the **TOTP recovery codes** (shown once). Open the panel
   address shown there, compare the certificate fingerprint and sign in.

**Moving an existing panel?** Export its settings (Settings → Settings backup) and restore the file on the new
appliance in the same place. Settings, hosts, accounts and the panel's SSH key come back.

More: [AdminUpdaterOS: installation and console](docs/AdminUpdaterOS.md) · [Security and NIS2](docs/Security.md)

## Updates

The appliance updates itself from these releases and reboots when no job is running. A version that does not
come up healthy is rolled back automatically. Details: [Updating the panel](docs/Updating-the-panel.md).

## Support

- Bugs and questions: [issues](https://github.com/Kr1sCode/adminupdateros/issues/new/choose)
- Security problems: **privately**, *Security → Report a vulnerability* ([details](docs/Contributing-and-security.md))
- Terms: [Support](docs/Support.md)

## Source code and licenses

The AdminUpdater panel and the appliance build are not public. Use is governed by the
[AdminUpdater License](docs/License.md) (free with 1 host and 5 machines; bigger fleets: a yearly licence).
The image contains Debian packages under their own free licenses; each release's `build.json` names the Debian
snapshot it was built from, so the sources are available from [snapshot.debian.org](https://snapshot.debian.org).
Parts of the image layout are adapted from ParticleOS (LGPL-2.1-or-later, see
[License-ParticleOS](docs/License-ParticleOS.md)).
