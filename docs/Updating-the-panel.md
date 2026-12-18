# Updating the panel

On **[AdminUpdaterOS](AdminUpdaterOS.md)** the panel comes with the whole signed system image, and **the appliance updates itself** (since 0.5.0) — nobody has to press a button:

1. **Every hour** the panel asks GitHub (`https://` only) whether there is a newer system version. The panel's own VM in Machines (badge **appliance**) shows the waiting version in its Pending column.
2. A new version is **installed right away into the other A/B slot**. This changes nothing in the running system; the panel keeps working.
3. The **reboot** into it waits for a **quiet moment**: no job batch running or just handed out on any host, and no machine or host update/reboot slot in the **30 minutes ahead** or the **15 minutes behind**. If no such moment comes for a week, it reboots at the next moment when no batch is running. The panel is off for about 1–2 minutes.
4. After the reboot the new version must pass its **health check**; if it does not, the appliance goes back to the previous version by itself, and **that version is skipped** from then on — the next attempt waits for a newer build. A failed install is retried after 6 hours.
5. Every step goes to Events and to the history of the panel's own VM; with notifications on, an e-mail says when the panel has updated itself.

**Pause everything** (Settings) pauses the self-update too. **Settings → Version** shows the installed and the latest version, the state (installing, installed and what the reboot waits for, rebooting, last attempt failed) and a **“Check now”** button. There is **no install button** any more; the VM console's menu (3 — System update) still lets you check, install, reboot or go back to the previous version by hand.

### What is trusted

- The update's file list (`SHA256SUMS`) is **OpenPGP-signed**; every file is checked against it, and an installed version is verified block by block against its signed hash (dm-verity) before it is booted.
- A power cut in the middle of an update leaves the running version untouched.
- Your data and settings stay on the encrypted data partition.

A new gate version must then be approved on the hosts (Infrastructure → Approve version).

---
← [Technical log](Technical-log.md) · [Contents](README.md) · [Security](Security.md) →
