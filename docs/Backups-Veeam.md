# Backups: Veeam

The panel reads the jobs from your **Veeam Backup & Replication** (VBR) server (menu **Backups**) and keeps machine updates and snapshots out of their backup windows. It only reads; it never changes anything in Veeam.

## Choose how to connect

| Way | Works with | What you need |
|---|---|---|
| **PowerShell over SSH** (recommended) | every edition, Community Edition too | Administrator rights on the VBR server once, to run the setup script |
| **REST API** (TCP 9419) | VBR 12/13 (Veeam Software Appliance 13 too) with a paid or trial licence; Community Edition answers “License restrictions apply” | a Veeam account with the **Backup Viewer** role |

## Connect with PowerShell over SSH

Backups → **Add a Veeam server** → *PowerShell over SSH*:

1. **Panel address:** filled in for you. Change it if there is NAT between the panel and the VBR server.
2. Click **“Make the gate script”** and paste it **once** into PowerShell **as Administrator** on the VBR server.
3. Click **“Fetch”** to get the server's SSH host key and compare it with the fingerprint the script printed.

Each step of the script prints `[ OK ]` or `[FAIL]` with the reason. It changes the following on the VBR server:

- installs the **OpenSSH server** if it is missing. Without internet or Windows Update, install the OpenSSH-Win64 MSI from [github.com/PowerShell/Win32-OpenSSH](https://github.com/PowerShell/Win32-OpenSSH) first. An existing OpenSSH server is left as it is;
- puts a read-only collector in `C:\ProgramData\AdminUpdater`;
- adds the firewall rule **`AdminUpdater-Veeam-SSH`** (TCP 22, from the panel address only);
- adds one SSH key entry named `adminupdater-veeam` that can only run the read-only collector, from the panel address only;
- ends with a test read (the number of jobs found) and the host key fingerprint.

**To undo**, in PowerShell as Administrator:

```powershell
Remove-NetFirewallRule -Name AdminUpdater-Veeam-SSH
# delete the 'adminupdater-veeam' line from C:\ProgramData\ssh\administrators_authorized_keys
Remove-Item -Recurse C:\ProgramData\AdminUpdater
```

## Connect with the REST API

1. Enter the server address and the Backup Viewer account.
2. Click **“Fetch”** to get the certificate fingerprint and compare it with the Veeam console (or open `https://<address>:9419` in a browser). The panel trusts only that certificate.

The password is stored only on the appliance, encrypted, and is never shown again in the browser.

## Sources tab

- Shows each Veeam server: state and time of the last read.
- Buttons: **Test**, **Read now**, **Settings…** (how often to read, how much history to keep), **Pause / Resume**, **Remove the source**.
- The **Communication log** tab lists every request with its result and error, without passwords or tokens.

## How jobs affect scheduling

- Each Veeam job becomes a **weekly window** on the [week chart](Week-plan-and-planner.md) (green). Its times come from the job's schedule, from an “after job X” chain, or from past sessions. Its length is based on recent runs, with a safety margin.
- **Scope** (Jobs tab, last column) decides what the window blocks:
  - **the job's machines** (default for backups, replicas, agent jobs);
  - **everything on the site** (no updates in those host groups during the window);
  - **nothing — view only** (default for backup copy jobs).
- Right before an update, if a Veeam session is working on that machine, the update **waits** until the backup ends (Events: “update deferred until the backup ends”). The **Now** tab shows running sessions.

## Matching Veeam objects to machines

- Hyper-V and Proxmox machines are matched by their ID; otherwise by **name** and host.
- A **name-only** match waits for your **“Confirm”**, but protects the machine in the meantime.
- You can **pin** an object to another machine by hand, or mark it **“not one of our machines”**. **“Automatic matching”** undoes that.

## When a backup source fails

A source that stops answering appears in [Needs attention](Events-and-needs-attention.md).

1. Open **Backups → Sources**, click **Test** and read the error.
2. Look at the **Communication log** for the failed request.
3. Check the usual causes:
   - the VBR server or its services are down, or the server was restarted;
   - the firewall rule `AdminUpdater-Veeam-SSH` or TCP 9419 is blocked, or the panel address changed (NAT);
   - the SSH host key or REST certificate changed (fetch and compare again);
   - the REST account's password expired or it lost the Backup Viewer role;
   - Community Edition with REST (use PowerShell over SSH instead).
4. Fix it and click **Read now**. If the setup script itself failed, run it again (see [Troubleshooting](Troubleshooting.md#veeam-and-e-mail)).
5. If you need the source off for a while, use **Pause** instead of removing it.

**See also:** [Week plan and planner](Week-plan-and-planner.md) · [Hyper-V hosts](Hyper-V-hosts.md) · [Troubleshooting](Troubleshooting.md)

---
[Contents](README.md)
