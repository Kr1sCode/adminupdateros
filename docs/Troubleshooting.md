# Troubleshooting

- **Hyper-V: “The image's hash and certificate are not allowed”** — Secure Boot is on with a Microsoft template. Turn Secure Boot off for this VM (Settings → Security, or `Set-VMFirmware -VMName <name> -EnableSecureBoot Off`) and keep the TPM on. If the installer says the machine has no TPM 2.0, enable the TPM there and start it again.
- **The host refused a job (“Rejected by host”)** — the snapshot prefix is not allowed on the host, or the host was added before 0.4.4 and still has its old machine limit: Infrastructure → “Allow all machines…” ([Host whitelist (removed)](Host-whitelist.md)).
- **Slot missed** — the panel or host was unreachable, a backup or other work was running, and the late-slot limit passed. The machine waits for its next slot.
- **“update deferred until the backup ends”** — a Veeam session was working on that machine right before its run; the update waits for the backup to end ([Backups: Veeam](Backups-Veeam.md)).
- **Snapshot failed: “snapshot feature is not available”** — Proxmox cannot snapshot this machine: it has a host-directory mount point (bind mount, e.g. `mp0: /path,mp=/…`) or a disk on storage without snapshots (e.g. a directory or NFS with raw files). Check on the host: `pct config <ID>`. Fix: turn **“Snapshot before update”** off in the machine's policy (the backup stays the safety net) or move the data onto a storage volume with snapshots (ZFS, LVM-thin, Ceph).
- **Add host: the host key cannot be fetched** — the panel connects to the host's port 22 from its own address; routing and firewalls on the way (e.g. a VPN) must let panel → host:22 through.
- **Add host: the root password does not work** — the host's SSH asks for a TOTP code or takes no password. Use **“Download and paste a script on the host”**. Repeated failed logins may get the panel's address banned by CrowdSec, fail2ban or similar — lift the ban there.
- **"the host refused the panel's key"** — the key entry is gone (e.g. the host joined a cluster) or the panel's address changed: Infrastructure → "Let in again…".
- **No QEMU Guest Agent** — install and start the agent in the VM and enable "agent: 1".
- **rc=137** — out of memory; turn on the temporary RAM boost or give the container more RAM.
- **No e-mails** — Notifications → **Send a test** shows the SMTP server's answer; check the server, port, encryption, login and that the job results are not set to “do not send”. Failed sends are in the [technical log](Technical-log.md).
- **Veeam REST: “License restrictions apply”** — Community Edition closes the REST API; read the server over **PowerShell over SSH** instead.
- **The appliance does not reboot into a new version** — Settings → Version says what the reboot waits for (a running batch, a slot within 30 minutes, “Pause everything”).
- **Login blocked: a different certificate** — if the Proxmox certificate was changed on purpose: `adminupdater pve-cert pin`.

---
← [Command line](Command-line.md) · [Contents](README.md)
