# Backups: Veeam

The panel reads the jobs of a **Veeam Backup & Replication** (VBR) server — menu **Backups** — and keeps updates and snapshots out of their windows.

## Two ways to read a VBR server

| Way | Editions | Account |
|---|---|---|
| **PowerShell over SSH** (recommended) | every edition, Community Edition too | a one-time gate script; afterwards a read-only key |
| **REST API** (port 9419) | VBR 12/13 (Veeam Software Appliance 13 too), paid or trial licence only — Community Edition answers “License restrictions apply” | a Veeam account with the **Backup Viewer** role |

## PowerShell over SSH

Backups → **Add a Veeam server** → *PowerShell over SSH*:

1. **Panel address** — detected from the route to the VBR server; change it if there is NAT on the way.
2. **“Make the gate script”** — paste it **once** into PowerShell **as Administrator** on the VBR server.
3. **“Fetch”** the SSH host key and compare it with the fingerprint the script printed.

What the script does — each step prints `[ OK ]` or `[FAIL]` with the reason:

- checks Administrator rights and the Veeam PowerShell module (Windows PowerShell or PowerShell 7);
- writes the **read-only collector** to `C:\ProgramData\AdminUpdater` (checked; folder for SYSTEM and Administrators only);
- installs the **OpenSSH server** if missing (Windows capability; without Windows Update or internet install the OpenSSH-Win64 MSI from [github.com/PowerShell/Win32-OpenSSH](https://github.com/PowerShell/Win32-OpenSSH)). A freshly installed sshd gets keys only, no passwords, no forwarding; an existing sshd is left as it is;
- adds the firewall rule **`AdminUpdater-Veeam-SSH`**: TCP 22 from the panel address only (the generic OpenSSH rule is turned off only if sshd was installed now);
- adds **one** `authorized_keys` entry `adminupdater-veeam`: it can run only the collector, no shell, forwarding or terminal, from the panel address only;
- ends with a test read (the number of jobs) and the host key fingerprint.

The collector changes nothing in Veeam. **Undo**, in PowerShell as Administrator:

```powershell
Remove-NetFirewallRule -Name AdminUpdater-Veeam-SSH
# delete the 'adminupdater-veeam' line from C:\ProgramData\ssh\administrators_authorized_keys
Remove-Item -Recurse C:\ProgramData\AdminUpdater
```

## REST API

- **“Fetch”** the certificate fingerprint and compare it with the Veeam console (or `https://<address>:9419` in a browser); the panel trusts only that certificate.
- The panel only reads. The password stays on the appliance's encrypted disk and never goes back to the browser.

## Reading

- A full read every **15 minutes** (settable, 5–1440 min; session history 7–120 days, 30 by default); “running now” every **1–2 minutes**.
- **Sources** tab: state, last read; **Test**, **Read now**, **Settings…**, **Pause / Resume**, **Remove the source**. A source that stops answering is in [Needs attention](Events-and-needs-attention.md).
- **Communication log** tab: every request — time, request, code, duration, error. No passwords or tokens.

## Jobs become weekly windows

- From the job's schedule (daily, weekdays, monthly, every N hours or days, continuous), from an **“after job X”** chain, or learned from the session history.
- **Length** = the 90th percentile of the last 30 days' runs **+ 10 minutes**; a job never seen running counts as one hour. Times are converted to the panel's time zone.
- **Scope** (Jobs tab, last column): **the job's machines** (default for backups, replicas, agent jobs) · **everything on the site** (nothing runs in those host groups) · **nothing — view only** (default for backup copies).

## Machine matching

- Hyper-V by VM id, Proxmox by VMID, otherwise by **name** and host.
- A sure match is used at once; a **name-only** match waits for **“Confirm”** but protects the machine meanwhile.
- **Pin** an object to another machine by hand, or mark it **“not one of our machines”**; “Automatic matching” undoes it.

## Right before a run

If a Veeam session is working on the machine right now, the update **waits** (Events: “update deferred until the backup ends”). The **Now** tab shows running sessions. On the [week chart](Week-plan-and-planner.md) Veeam windows are green.

Not yet: **tape jobs**.

**See also:** [Week plan and planner](Week-plan-and-planner.md) · [Hyper-V hosts](Hyper-V-hosts.md) · [Troubleshooting](Troubleshooting.md)

---
[Contents](README.md)
