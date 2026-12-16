# Getting started

1. **Sign in.** With a Proxmox account of the host (e.g. `root@pam`, with TOTP) or a panel account with a password — more people and roles in Settings → Accounts. Turn TOTP on and keep the recovery codes (chapter “Accounts, roles and login”).
2. **Add a host** (Infrastructure → “Add a Proxmox host” or “Add a Hyper-V host”): enter the address, compare the host key fingerprint, pick the machines the panel may update and how the panel is let in (root password once, a command to paste, a script, or a key already in place). In a cluster the other nodes are added in one click.
3. The most convenient **whitelist** is "by Proxmox tag" — see *Host whitelist*.
4. **Enable updates** for machines (Machines → select → "Enable updates") and give them a slot, or Schedule → "Propose a schedule".
5. Set up e-mail **notifications**.

---
← [How it works](How-it-works.md) · [Contents](README.md) · [Machines](Machines.md) →
