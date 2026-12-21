# Getting started

The **First steps** wizard takes you from an empty panel to a first tested update. It opens by itself at an administrator's first sign-in until it is finished. To run it again: Settings → First steps → “Run the wizard again”.

## Using the wizard

- You can leave at any time; the wizard continues where you stopped.
- The progress bar shows **“N of M steps”**. The closing **Self-test** says “everything works” or lists what is left, including critical [Needs attention](Events-and-needs-attention.md) items.
- The dashboard shows **“First steps: N of 5”** (host · machines · schedule · test update · notifications) with **Continue** and **Hide until finished**.

## Steps

| Step | What to do |
|---|---|
| **Network and clock** (appliance) | Checks DNS, HTTPS access to github.com and clock synchronisation. |
| **Host** | “Add a host”: enter the address, compare the host key fingerprint once, then choose how to get in — **download and paste a script** (recommended) or the **root password** once. Other cluster nodes are added in one click. Details: [Infrastructure](Infrastructure-hosts-and-sites.md). |
| **Which machines to update** | Tick them and click “Save the choice”. The others are only shown and checked. |
| **When** | Set the maintenance window (e.g. 01:30–05:00), the nights and the pacing, then “Save and lay out the schedule”. Machines are placed around backups and host jobs. |
| **The first test update** | Pick a running machine and click **“Update now”**: snapshot before, health check after. The page shows the progress. |
| **Notifications** | Set up SMTP and send a test e-mail ([Notifications](Notifications.md)). |
| **Licence** | Without one: 1 host, 5 machines. Copy the installation code, order a licence, then “Install a licence…” ([Licensing](Licensing.md)). |

## If a step fails

| Symptom | What to do |
|---|---|
| DNS check fails | Console → 2 Network and certificate → DNS servers. |
| HTTPS to github.com fails | Allow outgoing HTTPS (443) from the appliance in your firewall or proxy. |
| Clock not synchronised | Run the network test on the console (menu 5); its last line says what to fix first. |
| The host cannot be added | See [Troubleshooting](Troubleshooting.md) and [Infrastructure](Infrastructure-hosts-and-sites.md). |
| The test update fails | Open the event in [Events](Events-and-needs-attention.md); see [What one update does](What-one-update-does.md). |

Later, if needed: a [Veeam](Backups-Veeam.md) server, [update rings](Machines.md), more [accounts](Accounts-roles-and-login.md).

**See also:** [AdminUpdaterOS](AdminUpdaterOS.md) · [Machines](Machines.md) · [Week plan and planner](Week-plan-and-planner.md)

---
[Contents](README.md)
