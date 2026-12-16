# Troubleshooting

- **The host refused a job** — the machine is not on the host's whitelist, or the snapshot prefix is not allowed. See *Host whitelist*.
- **Slot missed** — the panel or host was unreachable, a backup or other work was running, and the late-slot limit passed. The machine waits for its next slot.
- **"the host refused the panel's key"** — the key entry is gone (e.g. the host joined a cluster) or the panel's address changed: Infrastructure → "Let in again…".
- **No QEMU Guest Agent** — install and start the agent in the VM and enable "agent: 1".
- **rc=137** — out of memory; turn on the temporary RAM boost or give the container more RAM.
- **Login blocked: a different certificate** — if the Proxmox certificate was changed on purpose: `adminupdater pve-cert pin`.

---
← [Command line](Command-line.md) · [Contents](README.md)
