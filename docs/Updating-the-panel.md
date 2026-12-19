# Updating the panel

The appliance updates itself as a whole signed system image — no install button; this page says when it happens and how to follow it.

## How the self-update runs

1. **Every hour** the panel asks GitHub (HTTPS only) for a newer version. The panel's own VM (badge **appliance**) shows a waiting version in its Pending column.
2. A new version is **installed right away into the other A/B copy**; the running system and the panel are untouched.
3. The **reboot** waits for a **quiet moment**: no job batch running or just handed out, no machine or host slot in the next **30 minutes** or the last **15 minutes**. If none comes for a week, it reboots at the next moment with no batch running. The panel is away for about 1–2 minutes.
4. After the reboot the new version must pass its **health check**; if not, the appliance **goes back** to the previous version and **skips** the failed one until a newer build. A rolled-back update shows in [Needs attention](Events-and-needs-attention.md). A failed install is retried after 6 hours.
5. Every step is in Events and in the panel VM's history; with notifications on, an e-mail says the panel has updated itself.

## Controls

- **Settings → Version:** installed and latest version, state (installing, installed and what the reboot waits for, rebooting, last attempt failed), **“Check now”**.
- **Pause everything** (Settings) pauses the self-update too — do not leave it on.
- Console → **3 System update**: check, install, reboot or start the previous version by hand.
- Updates need DNS and HTTPS to `github.com`, `objects.githubusercontent.com` and `release-assets.githubusercontent.com`.

## What is trusted

- Only **signed** updates are accepted; every file is checked, and the new version is verified before it is ever started.
- A power cut during an update leaves the running version untouched.
- Data and settings stay on the encrypted data disk.

After a panel update with a new gate version, approve it on the hosts (Infrastructure → **Approve version**).

## The panel's own machine and its replicas

- On AdminUpdaterOS the panel's VM has the badge **appliance**: no package updates, checks or rollbacks inside it, no missing-agent warning; its schedule does not matter.
- A panel running in a container is recognised by its network card's MAC address (badge **this panel**); a stopped machine with the same MAC — e.g. a DR replica — is a **panel replica** and is never planned, checked or updated.
- DR failover: stop the original, start the replica — the roles swap by themselves. Two running copies with the same MAC are an emergency. A machine restored with the same MAC counts as a replica while stopped; give it a new MAC if it is a different service.

**See also:** [AdminUpdaterOS](AdminUpdaterOS.md) · [Settings](Settings.md) · [Troubleshooting](Troubleshooting.md)

---
[Contents](README.md)
