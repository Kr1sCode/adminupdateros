# Technical log

Settings → **Log** (administrators) shows what the panel does: connections to hosts and Veeam servers, jobs and their results, errors and administrators' actions. Use it to find out why something failed and to report a bug. The [audit trail](Accounts-roles-and-login.md#audit-trail) is kept separately.

## What you see in the log

- A message that repeats is shown once per hour with “(×N in the last hour)”. Results of different machines and admin actions are always listed separately.
- Connection and scan problems appear once when they **start** and once when they **end**.
- A re-check with the same result is not logged again.

## Find something in the log

- **View:** “important (errors, warnings, audit)” by default; switch to **“everything”** for full detail.
- **Search** by words (all words must be in the line, case does not matter) or by a regular expression between slashes, e.g. `/rc=1\d\d/`.
- **Level** (all, errors, warnings, admin actions), **from / to** dates and the number of lines (500–20 000). Newest lines are on top; the number of matches and the log size are shown.
- **Export all** downloads the whole log (recorded in the audit trail).

## How long the log is kept

- **Keep** N days (1–3650, default 30) and **at most** N MB (5–5000, default 50); the oldest lines are removed first.
- **“Save and trim now”** applies the new limits at once and says how many lines were removed (recorded in the audit trail).

## Report a bug

1. Set the view and filters so the problem is visible.
2. Click **Copy the masked excerpt**. It copies the latest lines of the current view and shows them. IP addresses, e-mails, host names, account names and domains are replaced with placeholders (host1, user1…).
3. Click **Report a bug on GitHub**. It opens a new issue in [Kr1sCode/adminupdateros](https://github.com/Kr1sCode/adminupdateros/issues) with the panel version, the browser and a template filled in. Paste the excerpt.

The panel sends nothing by itself. **The issue is public — read the text before sending**; masking can miss something, e.g. a client name in a machine name.

**See also:** [Settings](Settings.md) · [Troubleshooting](Troubleshooting.md) · [Events and Needs attention](Events-and-needs-attention.md)

---
[Contents](README.md)
