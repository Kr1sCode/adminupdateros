# Backups: Veeam

Hyper-V has no backup scheduler of its own, and on Proxmox the backups are often made by Veeam, not vzdump. So the panel reads the jobs straight from the **Veeam Backup & Replication** (VBR) server — menu **Backups** — and keeps updates and snapshots out of their windows.

### Two ways to read a VBR server

**PowerShell over SSH** (recommended) — works with **every edition, Community Edition included**.

- Backups → “Add a Veeam server” → *PowerShell over SSH*: the address, the Windows account (an administrator of the Veeam server), “Fetch” the SSH host key and compare its fingerprint with the server (`ssh-keygen -lf C:\ProgramData\ssh\ssh_host_ed25519_key.pub`).
- “Show the command to paste” and run it **once** on the VBR server, in PowerShell **as an administrator**. It turns on the built-in OpenSSH server if needed, saves a read-only script in `C:\ProgramData\AdminUpdater` (SHA-256 checked, Administrators and SYSTEM only) and adds **one** entry for the panel's **separate Veeam SSH key**: that key can run the read-only script and nothing else (no shell, no forwarding), and only from the panel's address when one is set in Infrastructure → “Restrict to the panel address” (without it the dialog warns that the key would work from any address).
- The script prints jobs, schedules, “after job” chains, objects, sessions and running tasks; it changes nothing in Veeam.

**REST API** (port 9419) — VBR 12 or 13 (Veeam Software Appliance 13 too), with a **paid or trial licence** only. Community Edition closes the REST API and answers “License restrictions apply”.

- A Veeam account with the **Backup Viewer** role is enough — it can read, not change anything. Besides the sign-in the panel sends only GET requests.
- “Fetch” the certificate fingerprint (SHA-256) and compare it with the certificate in the Veeam console (or in a browser at `https://<address>:9419`). The panel trusts that pinned fingerprint only.
- The password stays on the appliance's encrypted data disk and never goes back to the browser.

### Reading

A full read every 15 minutes (adjustable, 5–1440 min; session history 7–120 days, 30 by default); “what is running now” every 1–2 minutes. On the Sources tab: state, last read and the actions **Test**, **Read now**, **Settings…**, **Pause / Resume**, **Remove the source**.

The **Communication log** tab lists every request to the Veeam servers: time, request, HTTP code, how long it took, error. No passwords or tokens are logged.

### Jobs become weekly windows

- From the job's **schedule** (daily, weekdays, monthly, every N hours or days, continuous).
- From an **“after job X”** chain: the window starts where X's runs end.
- When no schedule can be read: **learned from the session history**.
- **Length** = the 90th percentile (p90) of the real runs of the last 30 days **+ 10 minutes**; a job never seen running counts as one hour.
- Times are converted from the VBR server's time zone to the panel's.

### What a window blocks (scope per job)

Jobs tab, last column:

- **the job's machines** — default for backups, replicas and agent jobs: only those machines' updates and snapshots wait;
- **everything on the site** — nothing runs in the host groups of the job's machines during the window (like a vzdump window);
- **nothing — view only** — default for backup copies, which only read the repository.

### Machine matching

Machine matching tab: Veeam objects are matched to the panel's machines — **Hyper-V** by the machine id (VMId), **Proxmox** by the VMID, otherwise by **name** and host.

- A sure match is used at once. A **name-only** match waits for **“Confirm”** — until then it still protects the machine (deferring an update is safer than colliding with a backup).
- You can **pin** an object to another machine by hand, or mark it **“not one of our machines”**. “Automatic matching” undoes a manual choice.

### Right before a run

The panel checks the live state: if a Veeam session is working on that machine right now (say a backup runs longer than usual), the update **waits**, and Events get “update deferred until the backup ends”. The **Now** tab shows the running sessions and the machines being processed.

### On the week chart

Schedule shows Veeam windows **in green**. A planned update that collides with its own machine's window is listed above the chart; the planner keeps new slots out of these windows.

### Not yet

**Tape jobs** are not read yet.

---
← [Week plan and planner](Week-plan-and-planner.md) · [Contents](README.md) · [What one update does](What-one-update-does.md) →
