# AdminUpdaterOS

**AdminUpdater** — scheduled, safe updates for a whole Proxmox VE and Hyper-V fleet (snapshots before every
update, maintenance windows that keep clear of vzdump/PBS and Veeam backups, automatic rollback, approvals, an audit trail for NIS2) — delivered as a closed,
immutable appliance that nobody has to maintain by hand.

**[⬇ Download the newest release (.iso)](https://github.com/Kr1sCode/adminupdateros/releases/latest)** ·
**[Documentation](docs/README.md)** · **[Dokumentacja po polsku](docs/PL-Start.md)**

- **Debian 13**, a read-only signed system: `/usr` protected by dm-verity, the kernel, initrd and command line
  in one signed image, Secure Boot with the AdminUpdaterOS key.
- **Encrypted data**: the panel's data is LUKS2, sealed to the VM's TPM 2.0; a recovery key is shown once on
  the first start.
- **A/B updates** of the whole system from these releases: OpenPGP-signed checksums, the new version goes to
  the second slot and, if it does not come up healthy, the appliance goes back to the previous one by itself.
- **No shell, no SSH**: the console shows a menu (status, panel access, network, system update, diagnostics,
  recovery key, factory reset). Break-glass SSH can be opened from the console for one address, one key and a
  limited time — recorded in the audit trail.
- Only HTTPS is reachable from the network; the panel runs unprivileged and sandboxed.
- **Free for 1 host and 5 machines**; bigger fleets need a yearly licence (Pro 5, Pro 20, Unlimited), checked
  offline on the appliance — see [Licensing and editions](docs/Licensing.md) · [Licencja](docs/PL-Licencja.md).

## Install

Download `AdminUpdaterOS_<version>_x86-64.iso`, `SHA256SUMS`, `SHA256SUMS.gpg` and `updates.pub.gpg` from the
[newest release](https://github.com/Kr1sCode/adminupdateros/releases/latest) and check them:

```sh
gpg --import updates.pub.gpg        # attached to the release; fingerprint: docs/Keys.md
gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
```

The VM needs UEFI, a TPM 2.0, 2 GB RAM, 2 cores and a 24 GB disk (16 GB at least).

- **Proxmox VE**: machine `q35`, BIOS `OVMF (UEFI)`, an EFI disk **without pre-enrolled keys** (the appliance
  enrolls its own Secure Boot key on the first start), a TPM state disk (v2.0), an empty 24 GB disk, the ISO as CD/DVD.
- **Hyper-V**: Generation 2, vTPM on, an empty 24 GB disk, the ISO as DVD. Until a Microsoft-signed shim is
  available, turn Secure Boot off for this VM.

Start the VM: the installer (Polish or English) lists the disks, asks before it erases one, checks the image,
writes it and powers off. Detach the ISO and start the VM again. On the console: write down the disk recovery
key, open the panel address shown there, compare the certificate fingerprint and enter the one-time setup code.

**Moving an existing panel?** Export its settings there (Settings → Settings backup) and restore the file on
the new appliance's first-run page — settings, hosts, accounts and the panel's SSH key come back.

More: [Installation](docs/Installation.md) · [AdminUpdaterOS](docs/AdminUpdaterOS.md) ·
[Security](docs/Security.md) · [NIS2](docs/NIS2-measures-and-risk-analysis.md)

## Updates

The appliance updates itself as a whole signed image: every hour it checks these releases, installs a new version
into the other A/B slot right away and reboots at a quiet moment (no job running, no update slot close by); a
version that fails its health check is rolled back and skipped. Debian's security fixes come every week. Every
release passes a full system test in a virtual machine before it is published: the
installation from the ISO, Secure Boot, verity, TPM, the panel's first run with MFA, the attack surface,
tampered and badly signed updates, power loss during an update, A/B update, automatic rollback and factory reset.

## Support

- Bugs and ideas: [issues](https://github.com/Kr1sCode/adminupdateros/issues/new/choose)
- Security problems: **privately**, *Security → Report a vulnerability* ([details](docs/Contributing-and-security.md))

## Source code and licenses

The AdminUpdater panel and the appliance's build are not public. Use is governed by the
[AdminUpdater License](docs/License.md) (free for any use with 1 host and 5 machines; bigger fleets: a yearly licence). The image contains Debian packages under their own free
licenses; each release's `build.json` names the Debian snapshot it was built from, so the corresponding sources
are available from [snapshot.debian.org](https://snapshot.debian.org). Parts of the image layout are adapted
from ParticleOS (LGPL-2.1-or-later, see [License-ParticleOS](docs/License-ParticleOS.md)).
