# Notifications and periodic report

The panel sends e-mail **itself** through your SMTP server — job results, events and a periodic PDF report (Settings → **Notifications**, administrators); hosts send nothing.

## Mail server (SMTP)

| Field | Notes |
|---|---|
| Sending | on / off |
| Server, port | name or IP address |
| Encryption | STARTTLS (587), SSL/TLS (465) or none (25); the server's certificate is checked |
| Login, password | empty login = no login; the password stays on the encrypted disk and never goes back to the browser |
| Sender, recipients | recipients separated by commas |

**Send a test** saves and sends at once, showing the SMTP server's answer. Mail goes out in the background; a slow SMTP server never holds up jobs; failed sends go to the [technical log](Technical-log.md). Mail not set up shows in [Needs attention](Events-and-needs-attention.md).

## What to send

- **Job results:** problems only (default), all, or none; **one e-mail per run** or **per machine**; HTML or text.
- **Events** (tick): machine updates · host update and reboot · missed slots · snapshots (off by default) · host lost (15 min without contact, once per outage) and back · the appliance updated itself.

## Periodic report (PDF)

Settings → Notifications → **Periodic report (PDF)**. Administrators only (it carries the audit summary); generated on the appliance.

**Content:**

- fleet summary;
- machines in the period: group, machine, ring, successful / failed updates, last success, pending with the security count;
- what failed or was held back, and why;
- pending security fixes;
- sign-ins, failed sign-ins, access refused, admin changes;
- the audit log's integrity check;
- an **NIS2 art. 21(2)** section with evidence from the period: (e) vulnerability handling, (c) business continuity, (i)(j) access control and authentication, logging.

**Download now:** previous month, this month, previous week, last 30 days, last 7 days.

**Automatic e-mail:**

| Setting | Values |
|---|---|
| Frequency | monthly (day 1–28) or weekly (weekday), at an hour |
| Recipients | own list; empty = the notification recipients |
| Name on the report | company or client |
| Language | Polish or English |

**E-mail it now** tests the whole path.

**See also:** [Events and Needs attention](Events-and-needs-attention.md) · [Settings](Settings.md) · [Security and NIS2](Security.md)

---
[Contents](README.md)
