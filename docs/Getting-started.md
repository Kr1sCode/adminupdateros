# Getting started

After an administrator's first sign-in the **First steps** wizard opens (again: Settings → First steps → “Run the wizard again”):

1. **Host** — “Add a host”: the address (the host key is fetched by itself — compare the fingerprint and confirm it once) and the way in: **download and paste a script** on the host (recommended; the host need not reach the panel) or the **root login and password** (only when the host's SSH takes a password without an extra code). See [Infrastructure](Infrastructure-hosts-and-sites.md#adding-a-host). In a cluster the other nodes are added in one click.
2. **Which machines to update** — tick them on the list and “Save the choice”. The others are only shown and checked.
3. **When** — the maintenance window (e.g. 01:30–05:00, every night); “Save and lay out the schedule” spreads the machines by itself, around backups and host jobs.
4. **Licence** — without one, 1 host and 5 machines; the installation code to order a licence, and “Install a licence…”.

Then: e-mail [notifications](Notifications.md) (the panel's own SMTP settings), [Veeam](Backups-Veeam.md) if your backups run there, and, if you like, more accounts (Settings → Accounts; turn TOTP on and keep the recovery codes).

---
← [How it works](How-it-works.md) · [Contents](README.md) · [Machines](Machines.md) →
