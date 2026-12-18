# Notifications

The panel sends e-mail **itself**, through an SMTP server you set in the panel (menu **Notifications**, administrators). Hosts send nothing and need no mail configuration (since 0.5.4).

### Mail server (SMTP)

- **Sending** on / off.
- **Server** (name or IP address) and **port**.
- **Encryption**: STARTTLS (587), SSL/TLS (465) or none (25). The server's certificate is checked.
- **Login** (empty = no login) and **password** — the password is kept in its own file on the panel's encrypted disk and never goes back to the browser (“unchanged” when one is set).
- **Sender** (e.g. `adminupdater@example.com`) and **recipients**, separated by commas.

### What to send and when

- **Job results**: problems only (default), all, or do not send.
- **Grouping**: one e-mail per run (a digest of the batch) or one e-mail per machine.
- **Format**: HTML or text.
- **Events** — tick what you want:
  - machine updates;
  - host update and reboot;
  - missed slots;
  - snapshots (off by default);
  - a host lost (no contact for 15 min; once per outage) and back again;
  - the panel's own update (on [AdminUpdaterOS](AdminUpdaterOS.md): a mail when it has updated itself).

**Send a test** saves the settings and sends a test e-mail at once; the SMTP server's answer (e.g. a refused login) is shown. E-mails go out in the background — a slow or dead SMTP server never holds up the jobs; a failed send is written to the [technical log](Technical-log.md).

---
← [Accounts, roles and login](Accounts-roles-and-login.md) · [Contents](README.md) · [Settings](Settings.md) →
