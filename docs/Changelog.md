# Changelog

Only the latest versions are listed. Releases: [Releases](https://github.com/Kr1sCode/adminupdateros/releases).

## 0.9.22
**Monitoring**
- Spot software that will never be patched: AdminUpdater now flags packages on a Linux machine that have no update source — a `.deb` or `.rpm` installed by hand, or one from a repository that later went away. The package manager silently skips these on every update, so a vulnerable version can sit there unnoticed; now each such machine shows up under "Needs attention" with the exact list, and you decide (add a repository, replace it with a maintained package, or accept the risk). Packages you have deliberately held back are shown too, separately, as the intended state they are. On by default, per machine, for containers and Linux VMs.

## 0.9.21
**Monitoring**
- The update performance timeline moved onto the machine it belongs to: open a machine → "Event history", and under its event list you now get the CPU / memory / disk chart for each container update, with a dropdown to pick which run to view. The separate top-level "Event history" menu entry is gone — a machine's performance lives with everything else about that machine. The chart follows the panel's theme (dark on the dark theme); a PNG/PDF export stays light so it prints cleanly in a report.

## 0.9.20
**Monitoring**
- Send the log to an external collector / SIEM: AdminUpdater can now forward its activity to Wazuh, OpenObserve or a plain syslog server. Two streams, each turned on separately — the operational events (update results, out-of-memory, disk-fill, missed windows, newly found machines, host updates) and the audit trail (who did what, when). Messages are standard syslog (RFC 5424) with a JSON body, over UDP, TCP or TLS, so a SIEM parses them straight away. You set the destination under Settings → SIEM / external log, with a "Test" button and a minimum-severity filter so a busy fleet only sends what matters; events carry no secrets. This consolidates the old "audit trail → syslog" field (existing setups keep working).

## 0.9.19
**Monitoring**
- New "Event history" tab: after each LXC container update, AdminUpdater shows how hard it taxed the machine — a CPU, memory and disk timeline from just before the snapshot to after the health check, with markers for each stage (snapshot, update, health check). It makes a memory spike or a long burst of disk writes during patching easy to spot, so a machine that is "barely coping" stands out. The panel keeps the last 10 runs per machine, and the chart can be downloaded as PNG or PDF (e.g. for a report). The reading is taken host-side, so nothing runs inside the container.

**Updates**
- Recognising when the repositories can't be reached: if a machine cannot download its package lists (no internet/DNS, a mirror down), the update now ends with a clear "no access to the repositories / internet — update held" instead of a confusing error. Importantly the update itself does not even start (nothing is installed or rolled back), so it does not tax the machine for nothing. Covers apt/dnf/zypper/apk on Linux and Windows Update.

## 0.9.18
**Proxmox / LXC**
- New disk-fill watch for LXC containers: AdminUpdater checks how full each container's root filesystem is and warns under "Needs attention" before it fills up — at 90% (more urgently at 95%). A slowly filling disk (logs, a growing database, an app writing more than expected) is caught before it wedges services or an update. The reading is taken host-side from the Proxmox API, so nothing runs inside the container. On by default for every LXC, and can be turned off per machine in its settings.

## 0.9.17
**Proxmox / LXC**
- New out-of-memory (OOM) detection for LXC containers: after an update and on an ongoing basis between updates, AdminUpdater checks whether the kernel is killing processes in a container for lack of memory — e.g. after a faulty app update that started leaking (a classic cause of a service that dies every so often). It shows up under "Needs attention" with a short hint (raise the RAM limit or look for a leak). On by default for every LXC, and can be turned off per machine in its settings.

**Appearance**
- Layout fixes on wide monitors (2K/4K) and at a larger font scale ("Aaa"): the My account and Sessions cards fill the full width, the schedule's weekday buttons wrap instead of spilling onto the next panel, and the machine list reaches the footer at any scale. In Settings, no card splits across columns any more.

## 0.9.16
**Settings**
- New "Change history" (under Settings): every settings save — global settings, notifications and the login policy — is logged: what, who and when, with a one-click restore to a chosen point in time. A restore is itself recorded and reversible. The Proxmox login host (with its certificate fingerprint) and the SMTP password are deliberately kept out of the history and the restore.

## 0.9.15
**Clock / NTP (new)**
- You can now set the time server (NTP) and the time zone — during installation, on the machine's console (Network → Clock / NTP) and in the panel (Settings → Clock / NTP). A correct clock is needed for TOTP and the certificate. In a network without access to the public NTP pool, enter your own server; automatic (DHCP / the pool) stays the default.

**Panel**
- The top bar and the footer (www.krzysztofgawkowski.pl) now stay in place — only the content area scrolls — so the footer no longer runs off the bottom of a long page and is always visible, also when the interface scale is turned up.

## 0.9.14
**Panel**
- The panel now fills the whole width of the screen (wide monitors and 4K included) instead of hugging the left edge; the cards reflow responsively from a phone to a 4K screen.
- A new A− / A+ control in the top bar changes the size of the whole interface (kept per account; double-click restores the default).
- The dashboard is now yours to arrange: "Edit layout" lets you drag the widgets, stretch them to a wider or narrower column and hide the ones you do not need; "Default" restores the original layout. The layout and the interface size are saved to your account and follow you to any device.
- The login field no longer briefly shows "root@pam" when you refresh the page.

## 0.9.13
**Windows guests on Hyper-V**
- Added Windows LAPS support: a Windows machine can now be reached with the account whose password LAPS manages in Active Directory, instead of a static password stored on the host — the gate reads the current password at the moment of a job, so a LAPS rotation never cuts off access. Choose it in the "Access into the guest" dialog on the machine page (or as the host's default).
- LAPS can be read with a dedicated AD reader account (recommended — the Hyper-V host then needs no extra rights) or with the host's own rights. The existing static-password method keeps working unchanged. No guest password is stored.
- Needs Windows LAPS (Windows Server 2019 or newer) and its PowerShell module on the host.

## 0.9.12
**Panel**
- A save confirmation or an error now flashes across the full-width footer bar (green for saved, red for an error) instead of a corner message that was easy to miss.
- A machine whose patches installed and stayed, but whose post-update health check did not pass, is shown amber as "Up to date · check HC" instead of a red problem — the update succeeded, only the health check needs a look. A machine that was rolled back, or where a patch itself failed, stays a real problem.
- The machine OS label shows "Windows" again, without the "· domain controller" suffix (the domain-controller protection itself is unchanged).

## 0.9.11
**Hyper-V**
- A powered-off machine is started for its update when the host allows it (“Starting powered-off machines”) and the machine's “When the machine is off” setting asks for it; with *start, update, stop* it is shut down again afterwards, also when the update fails. A Windows machine is never switched off hard.
- Windows guests are checked for free disk space before an update, like Linux guests.
- The checkpoint limit accepts the same range as the panel (up to 1000; Hyper-V itself keeps at most 50 checkpoints per machine).
- Host update, host restart and notifications are not offered for Hyper-V hosts (they are not supported there).

**Panel**
- Removing snapshots is offered to administrators only.
- The advanced host settings are the same on Proxmox and Hyper-V; the host memory reserve for the temporary RAM raise now works on Proxmox too.
- Missing English messages added.

**Security**
- The appliance firewall opens only port 443.
- The installer never puts the administrator password on a command line.
- Hyper-V gate 0.2.13, Proxmox gate 0.3.8.

## 0.9.10
**Linux guests**
- Debian and Ubuntu guests on Hyper-V get a new kernel too; before, an update left the kernel packages pending and the same number of updates stayed visible.
- New per-machine choice **Linux patches**: *full* (including a new kernel, usually followed by a restart) or *without a new kernel*. Available in the machine's policy and in the bulk change.
- More distributions recognised and shown by name: Red Hat, Rocky Linux, AlmaLinux, Oracle Linux, Amazon Linux, SUSE / openSUSE and Debian derivatives.

**Windows**
- A domain controller is marked as such in the Machines list and on its page.
- Hyper-V gate 0.2.12, Proxmox gate 0.3.7.

## 0.9.9
**Hyper-V**
- A Linux guest without Hyper-V integration services gets a regular (Standard) checkpoint before an update when a consistent (Production) one is impossible. Nothing to install in the guest, no host setting to change. To turn it off, set the host's “Standard checkpoint” to `never`.
- Such a guest is shown as Linux, not Windows.

**System update**
- The appliance installs a new version only once all of its files can be downloaded; before, it could catch a release still being uploaded and wait hours for the retry.
- Hyper-V gate 0.2.11.

## 0.9.8
**Fixes**
- Hyper-V: setting access into a Linux guest with an account and its password works (in 0.9.7 it ended with “the guest refused the gate key”).
- Hyper-V: **Test** and update checks of Linux guests work again (in 0.9.7 they ended with an error).
- When the host’s key does not get saved in the guest, the panel says so plainly.
- Hyper-V gate 0.2.10 (installs itself on hosts with automatic gate updates).

## 0.9.7
**Hyper-V: Linux guests without effort**
- Access into a Linux guest is set with an account and its password: the host logs in once, checks that it is the right machine, adds its own key and from then on uses the key only. The password is stored nowhere. Nothing has to be pasted in the guest.
- Hyper-V integration services (`hyperv-daemons`) are no longer required in a Linux guest: the address is found on the host's network or entered in the panel, and every connection checks the machine's identity.
- Several Linux machines at once: select them in the Machines list and set access with one account.
- Setting access again removes the host's previous key from the guest.

**Fixes**
- **Test** for a Linux guest on Hyper-V no longer hangs on Windows Server hosts.
- Hyper-V gate 0.2.9 (installs itself on hosts with automatic gate updates).

## 0.9.6
**Security**
- Hosts refuse an older gate once they have taken a newer one; the Windows key entry leaves more room for the host's settings. **Run the host script once more on each host** (Infrastructure → **Settings…** next to the host → Save on the host → script) to get this protection; the host's settings stay as they are.
- Hyper-V: an SSH key for a Linux guest can be set from the panel only for a VM that Hyper-V itself reports as Linux, at its own address; credentials stored on the host are never replaced from the panel.
- The panel shows values reported by hosts only as text; a restored settings backup is checked like hosts added by hand; the Veeam collector's folder is secured before the collector is written.
- The VM console stays locked when the account list cannot be read; switching break-glass SSH off also ends sessions that are still open.

**Fixes**
- Debian and Ubuntu guests also get new kernel packages (until now they were held back and the update still showed as pending).
- A machine started only for its update is shut down cleanly afterwards instead of being stopped.
- A snapshot lock is no longer cleared while Proxmox is still deleting the snapshot.
- An unreadable configuration file stops the scheduler with an error instead of being replaced by defaults.
- One host with an odd answer no longer stops planning for the others.
- System updates are installed only by the panel's own update or from the console, always with their integrity checks; a second, unchecked way that could install them at night is switched off.
- The PDF report's NIS2 section states what is actually configured (snapshots, rollback, health checks, TOTP).
- Gates: Proxmox 0.3.6, Hyper-V 0.2.8 (install themselves on hosts with automatic gate updates).

**Licence and documentation**
- Licence terms 2.2, also in Polish; the installer records the version accepted, and Settings → Licence asks an administrator to accept the new terms once.
- Each release lists its components (SBOM, SOURCES.txt) with a written offer for the GPL/LGPL sources.
- New: outgoing connections and the vulnerability policy on the Security page; security updates at least until 31 December 2031.

## 0.9.5
- Domain controllers on Hyper-V: after the update's restart the health check waits up to 15 minutes for SYSVOL and NETLOGON (they come up late after a cumulative update) instead of reporting them missing after 3 minutes.
- Hyper-V gate 0.2.7 (installs itself on hosts with automatic gate updates).

## 0.9.4
- Hyper-V hosts: after the host script from 0.9.2 or newer, the panel connects again by itself; until now it could keep losing contact for several hours, and the panel itself slowed down meanwhile.
- Removing a Hyper-V host that does not answer points to the right key file on Windows.

## 0.9.3
- **Fix for 0.9.2**: after running the Hyper-V host script from 0.9.2 the host read none of its settings (“the host still has an old machine limit”, automatic gate updates off). Run the host script once more from 0.9.3 (Infrastructure → **Settings…** → Save on the host → script). The earlier settings come back by themselves.

## 0.9.2
- **Hyper-V hosts losing contact every few minutes** (“no answer”, exit code 255): fixed. Run the host script once more on each Hyper-V host: Infrastructure → **Settings…** next to the host → Save on the host → script, pasted into PowerShell as administrator. The host's settings stay as they are.
- A refused Hyper-V key now points to Infrastructure → Advanced settings for the address restriction.
- Hyper-V gate 0.2.6.
