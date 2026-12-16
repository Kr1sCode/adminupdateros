# Machines

One table for LXC and VMs: state, last run, pending updates, schedule, next run, backup age, snapshot count.

- **States:** Problem (last run failed), Updates pending, Up to date, Unknown (not checked yet), Panel replica.
- **Filters:** all, problems, pending, up to date, managed (updates enabled), monitored only, new, no backup, stopped.
- **Bulk actions** on selected machines: check updates, snapshot, update now, enable/disable updates, set policy, **acknowledge failures**, purge snapshots.
- In every row: check, update, snapshot and a **calendar icon** — the machine's schedule. The Schedule column is clickable.

### A new machine

A machine created in Proxmox or on Hyper-V shows up by itself (inventory every few minutes) with a **new** badge. What happens next is the "New machines" setting:

- **monitor only** (default) — checked daily but not updated until you click "Enable updates";
- **straight into the schedule** — it gets a free slot and is updated automatically.

You choose it **per host**, for every Proxmox and Hyper-V host: Infrastructure → "New machines" column (e.g. a production host "monitor only", a test host "straight into the schedule"). A host set to "as in Settings" follows Settings → "New machines". The host the machine appeared on decides; the event in the history says whose setting applied. Either way **the host must allow it** on its whitelist.

### Acknowledging a failure

A failed last run (error, rollback, rejected by the host, missed slot…) is a **problem** until a newer run succeeds. When the failure is known and accepted — e.g. the machine is meant to stay without updates — click **“Acknowledge”** on the machine's page (or select several machines → “Acknowledge failures”):

- the machine leaves the Problems tab, the dashboard and “Needs attention”; the “Last run” column keeps the result with a ✓ (who acknowledged it and when, the note);
- the result stays in the event history and the acknowledgement is logged (audit);
- it covers **that one run** — if the next run fails too, the problem comes back;
- **“Also turn updates off”** takes the machine off the schedule (it stays monitored). For “Rejected by host” it is ticked by default — otherwise the host rejects the machine again at the next slot;
- “Undo” on the machine's page shows the problem again.

### The machine page

Tabs: Overview (last run step by step, details, pending updates), Event history, **Policy and schedule** (the "Schedule" button in the header). When the host does not allow the machine, the tab shows a warning with an **"Add to the host's whitelist…"** button.

---
← [Getting started](Getting-started.md) · [Contents](README.md) · [A machine's policy and schedule](A-machines-policy-and-schedule.md) →
