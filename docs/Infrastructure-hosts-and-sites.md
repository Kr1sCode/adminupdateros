# Infrastructure: hosts and sites

- A **site** is a standalone host or a cluster, with its own policies, history, backup windows and maintenance window. The switch at the top shows one site or all.
- **Approve version** — a new panel release may bring a new gate; hosts keep the approved one until you approve the new one.
- **Settings… → Advanced** — host settings that live on the host: e-mail recipients, starting powered-off machines for their update, allowed snapshot prefixes and limits (Hyper-V: RAM for updates, host reserve, guest reboot wait, Standard checkpoint). An empty field keeps the host's value; saving needs the host's approval like the rest of its settings.
- **New machines** (column) — what the panel does with a machine that appears on this host: straight into the schedule, monitor only, or as in Settings. Takes effect at once, nothing to confirm on the host.
- **Let in again** — when a host lost its key entry (e.g. after joining a cluster).
- **Remove** takes the panel's key off the host (in a cluster only with the last node).
- **Restrict to the panel address** (`from=`) and **the panel address as hosts see it**.
- A changed host key blocks the connection until you accept it.

---
← [The panel and its replicas](The-panel-and-its-replicas.md) · [Contents](README.md) · [Accounts, roles and login](Accounts-roles-and-login.md) →
