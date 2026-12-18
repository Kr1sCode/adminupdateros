# How it works

Proxmox has no API to run a command inside a container, so the panel connects to every host over **SSH** and runs `pct`/`qm` there — through one entry in root's `authorized_keys` that can do one thing only:

- run the **gate** — a program the panel sends on every connection, which the host runs **only if** its SHA-256 matches the version the host approved;
- no shell, no forwarding, no other command (`restrict`), optionally only from the panel's address (`from=`);
- the host's settings (consent to start machines and to update and reboot the host, snapshot limits) live in that entry too — **the panel cannot change them on its own**.

The panel sends only an **action name** (e.g. "update", "snapshot"), a guest id and a recipe name; the gate on the host builds the commands. Jobs run on the host as a detached systemd unit (one batch at a time per host) — a dropped link breaks nothing, the panel collects the result on its next visit.

Every minute the panel's **poller** collects results, refreshes the inventory and host status, and hands idle hosts their next jobs.

---
← [What adminupdater is](What-adminupdater-is.md) · [Contents](README.md) · [Getting started](Getting-started.md) →
