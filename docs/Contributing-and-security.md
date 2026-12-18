# Contributing, security, conduct


Thanks for wanting to help. Bug reports and ideas are welcome.

### Reporting a bug

Open an issue and include:

- the AdminUpdaterOS version (VM console, first screen) and the panel version (Settings → Version);
- what you did, what you expected and what happened instead;
- the matching lines from the panel's audit trail, if any.

**Remove** host names, addresses, account names and anything else that identifies your network before posting. Security problems are never reported in an issue — see *Security* below.

### Ideas

Open an issue describing the problem you want solved, not only the solution. The project's rules: the host decides (the gate on the host has the last word), nothing is installed on the hosts beyond the gate, every text exists in Polish and English, every change comes with a test.

### Source code

The panel and the appliance build are not public; they ship inside the signed images.


adminupdater drives hypervisors as root, so security reports are taken seriously.

### Supported versions

| Version | Supported |
|---|---|
| the latest AdminUpdaterOS release | yes |
| older releases | no — update first (console → System update) |

### Reporting a vulnerability

Please **do not open a public issue**. Use GitHub's private reporting:
**Security → Report a vulnerability** in this repository. Include the version, what an
attacker needs (network position, an account in the panel, access to a guest …), the
steps to reproduce and the impact.

You will get an answer as soon as possible (this is a spare-time project, usually within
a few days). A fix is released before the details are published; you are credited unless
you prefer otherwise.

### What matters most

- Getting a host to run something it did not approve: bypassing the host's consents and limits,
  the gate version pin, or the "action names only" rule.
- Taking over the panel: authentication or session bypass, CSRF, XSS (guest names and
  logs come from guests that may be hostile).
- Installing an unsigned or tampered panel update.
- Leaking secrets (the panel's SSH key, accounts, the Proxmox password at login).

### Hardening tips

- Let the panel only into hosts whose machines it should manage; keep `allow_power_on` off unless needed.
- Restrict the panel's key to the panel's address (Infrastructure → Restrict to the
  panel address).
- Serve the panel over HTTPS (a trusted reverse proxy or the panel's own HTTPS) and keep
  it off the public internet, or behind an authenticating proxy.


adminupdater is a small project maintained in spare time. Everyone who takes part —
in issues, pull requests, discussions or any other channel of the project — is expected
to keep it a friendly, useful place.

### Expected

- Be respectful and assume good intent; people come from different countries,
  languages and levels of experience.
- Keep to the subject: one problem per issue, facts and logs over opinions.
- Give and take criticism of the work, not of the person.
- Protect other people's data: never post passwords, keys, real addresses or logs from
  someone else's infrastructure.

### Not accepted

- Insults, harassment, discrimination, sexualised language or imagery.
- Personal attacks, trolling, deliberate derailing.
- Publishing anyone's private information without their permission.
- Spam and advertising.

### Enforcement

The maintainer may edit or remove comments, close or lock issues and pull requests, and
block accounts that break these rules. Report a problem by opening a private
vulnerability report or by contacting the maintainer
through the GitHub profile; reports are handled confidentially.


The panel aims to be usable by everyone who administers a Proxmox fleet.

### What is supported

- **One dark look** for the whole panel, the login and the setup pages.
- **Polish and English** for the whole interface, server messages and the built-in
  documentation.
- **States are never shown by colour alone**: every state has a text label (Problem,
  Updates pending, Up to date …); charts have text tooltips and a text list next to
  them (the order of each night on the Schedule page, the event log as a table).
- Works in current Firefox, Chrome/Chromium, Edge and Safari; the layout adapts to
  narrow screens.
- Text zoom in the browser keeps the layout usable.

### Known limitations

- Keyboard navigation works for links, buttons and form fields, but dialogs do not trap
  focus yet and some icon-only buttons rely on their tooltip.
- The week chart and the event histogram are SVG graphics; their content is also
  available as text (tooltips, the night order list, the event table), but not as a
  screen-reader-friendly description of the chart itself.

### Reporting a barrier

Open an issue describing what you tried to do, the browser and assistive technology you
use, and what got in the way. Accessibility problems are treated as bugs.

**Polski:** błędy i pomysły zgłaszaj w *Issues* (bez nazw hostów, adresów i kont), podatności wyłącznie prywatnie (*Security → Report a vulnerability*).

---
[Contents](README.md) · [Spis treści](PL-Start.md)
