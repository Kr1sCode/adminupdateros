# Notifications and periodic report

The panel sends e-mail through your SMTP server: job results, events and a periodic PDF report. Hosts send nothing. Settings → **Notifications** (administrators).

## Set up the mail server (SMTP)

| Field | Notes |
|---|---|
| Sending | on / off |
| Server, port | name or IP address |
| Encryption | STARTTLS (587), SSL/TLS (465) or none (25); the server's certificate must be valid |
| Login, password | leave the login empty if the server needs no login; the password is stored encrypted on the appliance and is never shown again |
| Sender, recipients | recipients separated by commas |

Click **Send a test**: it saves the settings, sends a message and shows the SMTP server's answer. Sending never holds up update jobs. Failed sends are written to the [technical log](Technical-log.md). If mail is not set up, it shows in [Needs attention](Events-and-needs-attention.md).

## Choose what to send

- **Job results:** problems only (default), all, or none; **one e-mail per run** or **per machine**; HTML or text.
- **Events** (tick the ones you want): machine updates · host update and reboot · missed slots · snapshots (off by default) · host lost (once per outage) and back again · the appliance updated itself.

## Periodic report (PDF)

Settings → Notifications → **Periodic report (PDF)**. Administrators only, because it contains the audit summary.

**What the report contains:**

- fleet summary;
- machines in the period: group, machine, ring, successful / failed updates, last success, pending updates with the security count;
- what failed or was held back, and why;
- pending security fixes;
- sign-ins, failed sign-ins, refused access, admin changes;
- the result of the audit trail integrity check;
- an **NIS2 art. 21(2)** section with evidence from the period: (e) vulnerability handling, (c) business continuity, (i)(j) access control and authentication, logging.

**Download now:** previous month, this month, previous week, last 30 days, last 7 days.

**Send it automatically by e-mail:**

| Setting | Values |
|---|---|
| Frequency | monthly (day 1–28) or weekly (weekday), at a chosen hour |
| Recipients | own list; empty = the notification recipients |
| Name on the report | your company or the client |
| Language | Polish or English |

**E-mail it now** checks that the whole path works.

## If e-mails do not arrive

| Symptom | Likely cause | What to do |
|---|---|---|
| **Send a test** shows an error | wrong server, port, encryption or login | Read the SMTP answer, correct the field it points to and test again. |
| Test works, job e-mails do not come | job results set to “none”, or only problems are sent | Check **Job results**. |
| Nothing arrives, no error | spam filter or wrong recipient | Check the recipient list and the spam folder; look for failed sends in the [technical log](Technical-log.md). |

**See also:** [Events and Needs attention](Events-and-needs-attention.md) · [Settings](Settings.md) · [Security and NIS2](Security.md)

---
[Contents](README.md)
