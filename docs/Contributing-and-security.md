# Contributing, security, conduct

Bug reports and suggestions are welcome.

## Reporting a bug

Open an [issue](https://github.com/Kr1sCode/adminupdateros/issues/new/choose) and include:

- the AdminUpdaterOS version (VM console, first screen) and the panel version (Settings → Version);
- what you did, what you expected and what happened instead;
- a log excerpt from **Settings → Log → Report a bug** ([Technical log](Technical-log.md)).

**Remove** host names, addresses, account names and anything else that identifies your network before posting. Security problems are never reported in an issue — see below.

## Suggestions

Open an issue describing the problem you want solved, not only the solution.

## Reporting a vulnerability

**Do not open a public issue.** Use GitHub's private reporting: **Security → Report a vulnerability** in this repository. Include the version, what an attacker needs (network access, a panel account, access to a guest …), the steps to reproduce and the impact.

You get an answer within 2 business days. A fix is released before the details are published; you are credited unless you prefer otherwise. The whole policy, including security updates until 31 December 2031: [Security](Security.md#reporting-vulnerabilities-and-security-updates).

### Supported versions

| Version | Supported |
|---|---|
| the latest AdminUpdaterOS release | yes — fixes and security updates |
| the previous release | questions answered; fixes only in a new release |
| older releases | no — update first (console → System update) |

## Hardening tips

- Add only the hosts whose machines the panel should manage. Allow starting machines on a host only when you need it.
- Restrict the panel's key to the panel's address: Infrastructure → Advanced settings → Restrict to the panel address.
- Keep the panel off the public internet.
- Restrict access to the appliance's console in Proxmox / Hyper-V.

## Accessibility

- Polish and English for the whole interface and the built-in documentation.
- States are never shown by colour alone: every state has a text label (Problem, Updates pending, Up to date …); charts have text tooltips and a text list or table next to them.
- Works in current Firefox, Chrome/Chromium, Edge and Safari; the layout adapts to narrow screens and browser text zoom.

**Known limitations:** dialogs do not trap keyboard focus, some icon-only buttons rely on their tooltip, and charts have no screen-reader description (their content is available as text next to them).

To report a barrier, open an issue with what you tried to do, your browser and assistive technology, and what got in the way. Accessibility problems are treated as bugs.

## Code of conduct

Everyone who takes part in issues, discussions or any other project channel is expected to:

- be respectful and assume good intent;
- keep to the subject: one problem per issue, facts and logs over opinions;
- criticise the work, not the person;
- never post passwords, keys, real addresses or logs from someone else's infrastructure.

Not accepted: insults, harassment, discrimination, sexualised language or imagery, personal attacks, trolling, publishing anyone's private information, spam and advertising.

The maintainer may edit or remove comments, close or lock issues and block accounts that break these rules. Report a problem through a private vulnerability report or via the maintainer's GitHub profile; reports are handled confidentially.

**Polski:** błędy i sugestie zgłaszaj w *Issues* (bez nazw hostów, adresów i kont), podatności wyłącznie prywatnie (*Security → Report a vulnerability*).

---
[Contents](README.md) · [Spis treści](PL-Start.md)
