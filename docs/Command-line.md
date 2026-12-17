# Command line

On AdminUpdaterOS there is no shell: most of this is in the panel or on the VM console (Panel access: setup code, new password, new TOTP activation code). For support, open **break-glass SSH** on the console (one IP, one key, limited time, recorded in the audit trail) and run, as root:

- `status`, `version`, `key`
- `host add|list|test|remove`, `host-script [--allowed …] [--from IP] [--set KEY=VALUE]` (e.g. `--set allow_power_on=116,118`)
- `site add|list`, `setup-code`
- `user list|add NAME [--role admin|operator|viewer] [--source local|pve]|passwd|del|role|enable|disable|totp-off|recovery|enroll` — accounts
- `auth show`, `auth policy [--idle MIN] [--require-totp on|off]` — the login policy
- `update check|apply`
- `pve-cert show|pin|off` — the pinned Proxmox certificate
- `tls off` — back to HTTP when the panel's own HTTPS is in the way; `tls allow-http on|off` — logins over plain HTTP
- `audit verify` — check the audit trail's hash chain; `audit tail [N]` — the newest records
- `settings export FILE` / `settings import FILE [--yes]` — the encrypted settings backup (as Settings → Settings backup; the file passphrase from the terminal or stdin)
- `license` / `license install FILE` / `license remove` — edition, limits, usage and the installation code; install or remove a licence

---
← [NIS2: measures and risk analysis](NIS2-measures-and-risk-analysis.md) · [Contents](README.md) · [Troubleshooting](Troubleshooting.md) →
