# Updating and rebooting hosts

Host updates → the Proxmox host update schedule (safe or full — `full-upgrade`) and reboot. The host must **allow** it in its settings (off by default).

A reboot happens only when the host needs one (e.g. a new kernel), no Proxmox task, backup, `zfs send`, scrub or apt is running; in a cluster there is quorum, every node has been up for at least 30 min and **one node reboots at a time**. Always as the last job of a batch. When a condition is not met the reboot is deferred until the end of its window.

---
← [Snapshots](Snapshots.md) · [Contents](README.md) · [Hyper-V hosts](Hyper-V-hosts.md) →
