# Getting started

The **First steps** wizard takes you from an empty panel to a first tested update; it opens by itself at an administrator's first sign-in until it is finished (again: Settings → First steps → “Run the wizard again”).

## How the wizard works

- Each step reads the panel's own data, so you can leave at any time and come back where you were.
- A progress bar shows **“N of M steps”**; the closing **Self-test** says “everything works” or lists what is left, including critical [Needs attention](Events-and-needs-attention.md) items.
- The dashboard shows **“First steps: N of 5”** (host · machines · schedule · test update · notifications) with **Continue** and **Hide until finished**.

## Steps

| Step | What to do |
|---|---|
| **Network and clock** (appliance) | Checks that DNS works, HTTPS to github.com gets through and the clock is synchronised. DNS fails: console → 2 Network and certificate → DNS servers. |
| **Host** | “Add a host”: the address (compare the fetched key fingerprint once) and the way in — **download and paste a script** (recommended) or the **root password** once. Other cluster nodes in one click. Details: [Infrastructure](Infrastructure-hosts-and-sites.md#adding-a-host). |
| **Which machines to update** | Tick them and “Save the choice”; the others are only shown and checked. |
| **When** | Maintenance window (e.g. 01:30–05:00), nights and pacing; “Save and lay out the schedule” fits machines around backups and host jobs. |
| **The first test update** | Pick a running machine and click **“Update now”**: snapshot before, health test after; the page follows the run every 15 s. |
| **Notifications** | Set up SMTP and send a test e-mail ([Notifications](Notifications.md)). |
| **Licence** | Without one: 1 host, 5 machines. Copy the installation code to order one, then “Install a licence…” ([Licensing](Licensing.md)). |

Later, if needed: a [Veeam](Backups-Veeam.md) server, [update rings](Machines.md#update-rings), more [accounts](Accounts-roles-and-login.md).

**See also:** [AdminUpdaterOS](AdminUpdaterOS.md) · [Machines](Machines.md) · [Week plan and planner](Week-plan-and-planner.md)

---
[Contents](README.md)
