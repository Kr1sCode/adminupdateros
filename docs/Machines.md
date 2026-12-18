# Machines

One table for LXC and VMs: state, last run, pending updates, schedule, next run, backup age, snapshot count. The **☰** button at the end of the header row chooses the columns (e.g. “Cluster / host”, hidden at first); drag a column edge to resize it — both are remembered in this browser, per user. The list reaches down to the footer.

- **States:** Problem (last run failed), Updates pending, Up to date, Unknown (not checked yet), Panel replica.
- **Filters:** all, problems, pending, up to date, managed (updates enabled), monitored only, new, no backup, stopped.
- **Bulk actions** on selected machines: check updates, snapshot, update now, enable/disable updates, set policy, **acknowledge failures**, purge snapshots.
- In every row: check, update, snapshot and a **calendar icon** — the machine's schedule. The Schedule column is clickable.
- **Pending** column: the daily check's result. A check that got no answer (skipped by the host, failed) is **retried within the hour**, not the next day; stopped machines are checked daily. When the state is unknown, the column says why.
- Badges: **new**, **this panel** (the panel's own container), **appliance** (the panel's own [AdminUpdaterOS](AdminUpdaterOS.md) VM — it updates itself, so it gets no package updates and no missing-agent warning), **panel replica**.

### A new machine

A machine created in Proxmox or on Hyper-V shows up by itself (inventory every few minutes) with a **new** badge. What happens next is the "New machines" setting:

- **straight into the schedule** (default) — it gets a free slot and is updated automatically;
- **monitor only** — checked daily but not updated until you click "Enable updates".

Settings → **New machines** sets the default; Infrastructure → **New machines** column can override it **per host**, for every Proxmox and Hyper-V host (e.g. a production host "monitor only", a test host "straight into the schedule"; "as in Settings" follows the default). The host the machine appeared on decides; the event in the history says whose setting applied. Over the licence limit a new machine stays "monitor only".

### Acknowledging a failure

A failed last run (error, rollback, rejected by the host, missed slot…) is a **problem** until a newer run succeeds. When the failure is known and accepted — e.g. the machine is meant to stay without updates — click **“Acknowledge”** on the machine's page (or select several machines → “Acknowledge failures”):

- the machine leaves the Problems tab, the dashboard and “Needs attention”; the “Last run” column keeps the result with a ✓ (who acknowledged it and when, the note);
- the result stays in the event history and the acknowledgement is logged (audit);
- it covers **that one run** — if the next run fails too, the problem comes back;
- **“Also turn updates off”** takes the machine off the schedule (it stays monitored). For “Rejected by host” it is ticked by default;
- “Undo” on the machine's page shows the problem again.

“Rejected by host” today means a host added before 0.4.4 that still has its old machine limit: Infrastructure → **“Allow all machines…”** ([Host whitelist (removed)](Host-whitelist.md)).

### The machine page

Tabs: Overview (last run step by step, details, pending updates), Event history, **Policy and schedule** (the "Schedule" button in the header). On the panel's own AdminUpdaterOS VM the page explains that it updates itself and shows every such update in its history.

---
← [Getting started](Getting-started.md) · [Contents](README.md) · [A machine's policy and schedule](A-machines-policy-and-schedule.md) →
