# Licensing and editions

| Edition | Hosts | Machines | Validity |
|---|---|---|---|
| **Free** (no licence) | 1 | 5 | — |
| **Pro 5** | 5 | 100 | 1 year |
| **Pro 20** | 20 | 500 | 1 year |
| **Unlimited** | no limit | no limit | 1 year |

- **Host** — a Proxmox VE node or a Hyper-V host. A cluster of 3 nodes is 3 hosts.
- **Machine** — a VM or container with an update or snapshot schedule switched on, or one updated by hand
  ("Update now"). Machines that are only listed (discovered, monitored) do not count.

## Getting a licence

1. Install AdminUpdaterOS and open **Settings → Licence**. Copy the **installation code** (e.g. `7K2M-XQ9D-4HTZ-PA3C`).
2. Send the code with your order. A licence is issued for that one installation.
3. You receive a small `.aulicense` file. In **Settings → Licence** click **Install a licence…** (administrators) —
   the limits are lifted at once, no restart. From the command line: `adminupdater license install FILE`.

The licence is signed with the vendor's key and checked on the appliance itself: AdminUpdater never contacts a
licence server, so it works in networks without internet access.

## IT service providers

One installation may manage the infrastructure of many customers. The hosts and machines of all customers count together against the plan; several installations must not be used to stay below the limits (see the [License](License.md), section 5). Terms are in the [License](License.md); questions and the plan that fits: [Support terms](Support.md).

## Limits, expiry, moving

- **Over a limit nothing is deleted.** The hosts and machines added last are paused and marked *paused: licence*;
  new hosts cannot be added and new schedules cannot be switched on until a place is free.
- **Expiry:** the panel warns 30 days ahead. An expired licence keeps working for another **30 days** with a
  warning, then the free limits apply. Renewing = installing the new file.
- **Moving or reinstalling:** the licence belongs to the installation code. A new installation (also after a
  factory reset) has a new code — ask for the licence to be re-issued for it. The licence file is part of the
  settings backup, but on another installation it shows *issued for another installation*.
- Installing and removing a licence are recorded in the audit trail.

**Polski:** [Licencja i wersje](PL-Licencja.md)

---
[Contents](README.md) · [Spis treści](PL-Start.md)
