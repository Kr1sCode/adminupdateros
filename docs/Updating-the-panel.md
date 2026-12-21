# Updating the panel

The appliance updates itself. There is no install button; you only follow it and step in if something fails.

## What happens

1. The panel checks regularly for a newer version. A waiting version shows in the Pending column of the panel's own VM (badge **appliance**).
2. The new version is installed in the background; the panel keeps working.
3. The panel **reboots at a quiet moment**, when no updates are running or planned shortly. The panel is unavailable for about 1–2 minutes.
4. After the reboot the new version is checked. If it does not work, the appliance **goes back to the previous version by itself** and skips the failed one until a newer release.
5. Every step is in [Events](Events-and-needs-attention.md) and in the panel VM's history. With notifications on, you get an e-mail when the panel has updated itself.

Your data and settings are kept. A power cut during an update does not damage the running version. Only signed updates from the author are installed.

## Where to see and control it

- **Settings → Version:** installed and latest version, current state (installing, waiting for reboot and why, rebooting, last attempt failed) and **“Check now”**.
- **Pause everything** (Settings) also pauses the self-update. Do not leave it on.
- Console → **3 System update**: check, install, reboot or start the previous version by hand.

**Requirements:** working DNS and outgoing HTTPS to `github.com`, `objects.githubusercontent.com` and `release-assets.githubusercontent.com`.

## After an update

If the update brings a new gate version, approve it on the hosts: Infrastructure → **Approve version** (read the listed changes first). See [Infrastructure](Infrastructure-hosts-and-sites.md).

## When an update fails

| What you see | What to do |
|---|---|
| Settings → Version: **last attempt failed** | Check the network: console → 5 Diagnostics → network test. Fix DNS or the firewall (see Requirements), then click **Check now**. |
| No new version appears for a long time | Check that **Pause everything** is off and that DNS works (static address: console → 2 → DNS servers). |
| Update installed but not rebooted | The panel waits for a quiet moment; the state says what it waits for. To reboot now: console → 3 System update. |
| **Needs attention**: the update was rolled back | The panel runs the previous version and works normally. Nothing to do; a newer release will be installed when available. If it repeats, contact [Support](Support.md) with console → 5 Diagnostics output. |
| Panel unreachable after an update | Wait a few minutes. Then open the VM console: if the health shows **problem**, use 3 System update → start the previous version, and contact [Support](Support.md). |

## The panel's own machine and its replicas

- The panel's VM (badge **appliance**) is not updated, checked or rolled back like other machines; its schedule does not matter.
- A panel in a container has the badge **this panel**. A stopped copy of it, e.g. a DR replica, is shown as a **panel replica** and is never planned or updated.
- DR failover: stop the original, then start the replica; the roles swap by themselves. Never run both at the same time. If you restore the panel machine as a different service, give it a new MAC address.

**See also:** [AdminUpdaterOS](AdminUpdaterOS.md) · [Settings](Settings.md) · [Troubleshooting](Troubleshooting.md)

---
[Contents](README.md)
