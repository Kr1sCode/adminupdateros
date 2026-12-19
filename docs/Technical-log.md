# Technical log

Settings → **Log** (administrators) shows everything the panel does — connections to hosts and Veeam servers, jobs and results, errors, administrators' actions — and lets you report a bug with a masked excerpt; the [audit trail](Accounts-roles-and-login.md#audit-trail) stays separate.

## What gets logged

- **Repeats are folded** into one line per hour with “(×N in the last hour)” — never results of different machines, never admin actions.
- Connection and scan problems are logged when they **start** and when they **end**.
- A re-check with the same result is not logged again.

## Searching

- **View:** “important (errors, warnings, audit)” by default; **“everything”** is one click away.
- **Search** by words (all must be in the line, any case) or a regular expression between slashes, e.g. `/rc=1\d\d/`.
- **Level** (all, errors, warnings, admin actions), **from / to** dates, how many lines (500–20 000). Newest on top; the number of matches and the log size are shown.
- **Export all** downloads the whole log (recorded in the audit trail).

## Retention

- **Keep** N days (1–3650, default 30) and **at most** N MB (5–5000, default 50); trimmed once a day, oldest lines first.
- **“Save and trim now”** applies it at once and says how many lines went (recorded in the audit trail).

## Report a bug

| Button | What it does |
|---|---|
| **Copy the masked excerpt** | Copies the last 60 lines of the current view and shows them. Masked: IP addresses, IPv6, e-mails, host names (→ host1, host2…), accounts (→ user1 / `<user>`) and domains. |
| **Report a bug on GitHub** | Opens a new issue in [Kr1sCode/adminupdateros](https://github.com/Kr1sCode/adminupdateros/issues) with the panel version, the browser and a template filled in. |

The panel sends nothing itself. **The issue is public — read the text before sending**; masking can miss something.

**See also:** [Settings](Settings.md) · [Troubleshooting](Troubleshooting.md) · [Events and Needs attention](Events-and-needs-attention.md)

---
[Contents](README.md)
