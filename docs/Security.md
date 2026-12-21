# Security and NIS2

What adminupdater protects, and what you should do yourself. This page helps with your risk analysis; it is not a compliance certificate.

## What is protected

**On the hosts**
- Consents and limits (host updates and reboots, starting machines, snapshot limits) are set **on the host**. The panel cannot change them.
- The panel can only run the actions the host allows, and only from the panel's address.
- Hyper-V: guest credentials are stored only on the host, encrypted.

**The panel**
- AdminUpdaterOS has no shell; only HTTPS (443) is reachable (80 only redirects). Break-glass SSH is opened from the VM console for one address, one key and a limited time, and recorded. The data disk is encrypted with the VM's TPM 2.0 — whoever controls the hypervisor controls that TPM, so restrict access to the VM's console and settings.
- Passwords are never shown again after saving (accounts, SMTP, Veeam).
- Every account signs in with a password and **TOTP**. Account, policy, HTTPS and update changes ask for your password again.
- Every sign-in and change is written to the **audit trail**, with a hash chain that shows a changed entry; forward it to syslog/SIEM, where it cannot be rewritten.

**Updates**
- Panel updates and new gate versions are **signed** by the author; unsigned or older versions are refused. A failed panel update is rolled back by itself. Signing key fingerprints: [Keys](Keys.md).

## Data protection and outgoing connections

The panel runs entirely in your environment: no licence server, no telemetry. The vendor does not receive or process your data and has no access to your installation, so no data processing agreement is needed. Before sending the vendor a bug report or a log excerpt, mask personal data.

What the appliance connects to:

| To | Why | When | Set by |
|---|---|---|---|
| `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com` (HTTPS) | its own system updates | every hour, and when you check in the console | the appliance |
| time servers (NTP, UDP 123) | the clock (TOTP and certificates need it) | continuously | the network settings (DHCP or console); when none are given, the Debian pool `*.debian.pool.ntp.org` |
| name servers (DNS) | names of hosts and of GitHub | when needed | the network settings; when none are given, 9.9.9.9 and 1.1.1.1 |
| your Proxmox / Hyper-V hosts (SSH, Proxmox API) | the updates you schedule | per schedule | you (Infrastructure) |
| your mail server, SIEM / syslog, Veeam server | notifications, the audit trail, backup windows | when configured | you (Settings) |

Nothing else. To keep the appliance off the internet except for its updates, allow only the first row (and your time and DNS servers) in your firewall. An appliance without access to GitHub keeps working; it just does not update until it can reach GitHub again.

## Reporting vulnerabilities and security updates

- **Report a vulnerability privately:** GitHub → this repository → **Security → Report a vulnerability**, or through the contact on [www.krzysztofgawkowski.pl](https://www.krzysztofgawkowski.pl). Never in a public issue.
- **What happens:** the report is acknowledged within 2 business days and assessed; a fix or a mitigation is released, aimed within 14 days for a serious problem, and published with a security advisory and a changelog entry marked **Security**. You are credited unless you prefer otherwise.
- **Actively exploited vulnerabilities and severe incidents** affecting the product are reported to the authorities as the EU Cyber Resilience Act requires (from 11 September 2026), and users are informed through the advisories and the changelog.
- **Security updates** are published through the update channel at least until **31 December 2031** (the end of the support period), also for the base system: each release is built from the then current Debian 13 security updates. Only the newest release is fixed — update first.
- Each release lists its components (SBOM, `SOURCES.txt`) and is signed; see [Keys](Keys.md).

## What you should do

**Accounts and TOTP**
1. Keep **TOTP required** on. Give each person their own account with the lowest role they need ([Accounts, roles and login](Accounts-roles-and-login.md)).
2. Protect Administrator accounts best; they are the most valuable target. Keep TOTP recovery codes and the disk recovery key offline.

**Network exposure**
3. Do not expose the panel to the internet. Use it only over HTTPS and keep HTTP logins blocked.
4. Restrict who can open the panel VM's console in Proxmox/Hyper-V. Open break-glass SSH only when needed.
5. Let the panel into only the hosts it should manage. On each host keep the panel-address restriction, sensible snapshot limits and `allow_power_on = off` unless needed ([Infrastructure](Infrastructure-hosts-and-sites.md)).

**Updates**
6. Keep the automatic update running (do not leave “Pause everything” on). Read the changes before you click **Approve version**.

**Backups and logging**
7. Back up the panel VM and export the settings regularly (Settings → Settings backup). Keep the **disk recovery key** with the backup documentation.
8. Forward the audit trail to SIEM/syslog; keep it as long as your policy says (24 months or more recommended). For NIS2 evidence use the audit trail and the [periodic PDF report](Notifications.md#periodic-report-pdf).

**On a suspected compromise**
9. Stop the panel VM. Remove the hosts in Infrastructure (or remove the panel's key on the hosts by hand). Review the audit trail in your SIEM and contact [Support](Support.md).

**See also:** [Accounts, roles and login](Accounts-roles-and-login.md) · [Infrastructure](Infrastructure-hosts-and-sites.md) · [Notifications and periodic report](Notifications.md)

---
[Contents](README.md)
