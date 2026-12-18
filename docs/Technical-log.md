# Technical log

Settings → **Log** (its own page in the menu, administrators only): everything the panel does — connections to hosts and Veeam servers, jobs and their results, errors, administrators' actions. It is meant for finding out what happened; the [audit trail](Accounts-roles-and-login.md) stays separate and is never trimmed.

### Searching

- **Search** by words (every word must be in the line, case does not matter) or by a regular expression written between slashes, e.g. `/rc=1\d\d/`.
- **Level**: all levels, errors, warnings, or administrators' actions.
- **From / to** dates, and how many lines to show (500 to 20 000).
- The newest lines are on top; above the list: how many lines match and the size of the whole log.
- **Export all** downloads the whole log as a text file (the export is recorded in the audit trail).

### Retention

- **Keep** N days (1–3650, 30 by default) and **at most** N MB (5–5000, 50 by default).
- The log is trimmed **once a day**: lines older than the limit go first, then the oldest lines until the file is under the size limit.
- **“Save and trim now”** applies a new retention at once and says how many old lines were removed (recorded in the audit trail).

---
← [Settings](Settings.md) · [Contents](README.md) · [Updating the panel](Updating-the-panel.md) →
