# Licensing and editions

| Edition | Hosts | Machines | Validity |
|---|---|---|---|
| **Free** (no licence) | 1 | 5 | — |
| **Pro 5** | 5 | 100 | 1 year |
| **Pro 20** | 20 | 500 | 1 year |
| **Unlimited** | no limit | no limit | 1 year |

- **Host** — a Proxmox VE node or a Hyper-V host. A cluster of 3 nodes is 3 hosts.
- **Machine** — a VM or container with an update or snapshot schedule switched on, or one updated by hand
  (“Update now”). Machines that are only listed (discovered, monitored) do not count.

## Get and install a licence

1. Install AdminUpdaterOS and open **Settings → Licence**. Copy the **installation code** (e.g. `7K2M-XQ9D-4HTZ-PA3C`).
2. Send the code with your order. A licence is issued for that one installation.
3. You receive a `.aulicense` file. In **Settings → Licence** click **Install a licence…** (administrators).
   The limits are lifted at once, without a restart. From the command line: `adminupdater license install FILE`.

The licence is checked on the appliance itself. AdminUpdater never contacts a licence server, so it works in
networks without internet access.

## IT service providers

One installation may manage the infrastructure of many customers. The hosts and machines of all customers count together against the plan; several installations must not be used to stay below the limits (see the [License](License.md), section 5). Terms are in the [License](License.md); questions and choosing a plan: [Support terms](Support.md).

## Move to a larger plan

You can raise the plan at any time (e.g. Pro 5 → Pro 20 → Unlimited). You receive a new licence file for the **same installation code** and install it in **Settings → Licence** like the first one. It replaces the old licence at once; all settings stay, no reinstall or restart is needed.

Hosts and machines marked *paused: licence* **return to their schedules by themselves** once they fit the new plan. A smaller plan applies from renewal.

## What the licence statuses mean

| You see | Meaning | What to do |
|---|---|---|
| *paused: licence* on a host or machine | The plan's limit is reached. The hosts and machines added last are paused; nothing is deleted. New hosts cannot be added and new schedules cannot be switched on. | Free a place (turn off a schedule, remove a host) or move to a larger plan. |
| Expiry warning | The licence expires within 30 days. | Order a renewal and install the new file. |
| Licence expired | It keeps working for another **30 days** with a warning, then the free limits apply. | Install the renewed licence file. |
| *issued for another installation* | The file was issued for a different installation code — e.g. after moving, reinstalling or a factory reset, or when restored from a settings backup on another appliance. | Send the new installation code and ask for the licence to be re-issued. |

Installing and removing a licence are recorded in the audit trail.

**Polski:** [Licencja i wersje](PL-Licencja.md)

---
[Contents](README.md) · [Spis treści](PL-Start.md)
