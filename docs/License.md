# License

AdminUpdaterOS and the AdminUpdater panel are distributed under the license below — **free for any use, commercial included, for 1 host and 5 machines**; bigger fleets: a yearly licence, see [Licensing and editions](Licensing.md) · [Licencja i wersje](PL-Licencja.md). The image also contains Debian packages under their own free licenses; each release's `build.json` names the Debian snapshot it was built from, so the corresponding sources are available from [snapshot.debian.org](https://snapshot.debian.org). Parts of the image layout are adapted from ParticleOS — see [License-ParticleOS](License-ParticleOS.md).

```
AdminUpdater License
Version 2.1 — 2026

Copyright (c) 2026 Kr1sCode (www.krzysztofgawkowski.pl)
All rights reserved, except as expressly granted below.

------------------------------------------------------------------------
Summary (non-binding)
------------------------------------------------------------------------
AdminUpdater (delivered as the AdminUpdaterOS appliance) is free for any use —
personal, homelab, education and COMMERCIAL — for 1 host and 5 machines (the
Free edition). Bigger fleets need a yearly licence (Pro 5, Pro 20, Unlimited)
for one installation; it may be used for any purpose as well, commercial
included. One installation may manage the infrastructure of many customers of
an IT service provider; the plan's limits count all of it together. By
installing or using the software You accept these terms. The software is not
open source: no reselling, no modified copies, no getting around the licence
check or the limits (also not by splitting use over several installations).
The author is not liable for damage resulting from installing or using it.
The author does not process Your personal data. The binding terms are below.

------------------------------------------------------------------------
Terms
------------------------------------------------------------------------

1. Definitions.
   "Software" means AdminUpdater and the AdminUpdaterOS appliance images
   (installer ISO, system updates) published by the copyright holder, and
   their documentation. "You" means the individual or entity using the
   Software. "Organization" means a legal entity together with the entities
   it controls or is controlled by. "Service Provider" means an Organization
   that provides IT services to third parties ("Customers"). "Installation"
   means one AdminUpdaterOS appliance, identified by the installation code it
   shows (Settings → Licence). "Host" means one Proxmox VE node or one Hyper-V
   host. "Machine" means a virtual machine or container with an update or
   snapshot schedule switched on, or one updated through the Software by
   hand. "Licence File" means a licence issued and signed by the copyright
   holder for one Installation. "Copyright holder" means Kr1sCode, the author
   of the Software.

2. Acceptance.
   By installing, starting or using the Software — including by ticking the
   acceptance box in the installer — You agree to these terms. If You do not
   agree, do not install or use the Software. If You accept on behalf of an
   Organization, You confirm that You are authorised to bind it.

3. Free edition.
   The copyright holder grants You a worldwide, royalty-free, non-exclusive,
   non-transferable licence to install and use the Software, for any purpose
   including commercial use, with up to 1 Host and 5 Machines per
   Installation. The Free edition is meant for one Organization (or, for a
   Service Provider, for one Customer's infrastructure): see section 5(e).

4. Paid licence.
   (a) Use beyond the limits of section 3 requires a Licence File. A Licence
       File names a plan (Pro 5: 5 Hosts / 100 Machines; Pro 20: 20 Hosts /
       500 Machines; Unlimited: no limit), is valid for the period it states
       (normally one year) and for the one Installation whose code it names.
   (b) Within its plan and period, a Licence File grants You a worldwide,
       non-exclusive, non-transferable licence to use the Software on that
       Installation for any purpose, including commercial use.
   (c) A Service Provider may use one Installation to manage the
       infrastructure of many Customers. The Hosts and Machines of all
       Customers count together against the limits of the plan; the Service
       Provider is responsible for its Customers' use and for informing them
       of these terms where they interact with the Software.
   (d) After a Licence File expires the Software keeps working for a grace
       period of 30 days and then returns to the limits of section 3. No
       data is deleted.
   (e) When an Installation is replaced (a new appliance, a reinstall, a
       factory reset), the copyright holder re-issues the Licence File for
       the new installation code for the remaining period, on request.
   (f) Prices, payment and invoicing are agreed separately.

5. Restrictions. You must not:
   (a) sell, rent, lease, sublicense or otherwise provide the Software or a
       Licence File to third parties as a product of Your own, except
       running the Software as part of IT services You provide to Your own
       customers on Installations licensed under these terms;
   (b) distribute modified copies of the Software, or remove or alter its
       authorship, copyright or licence information;
   (c) circumvent, disable or tamper with the licence check, the Licence
       File, the signature of the system image or the limits of sections 3
       and 4, or help anyone else to do so;
   (d) reverse engineer, decompile or disassemble the Software, except to
       the extent that applicable law expressly permits it notwithstanding
       this restriction;
   (e) install several Installations side by side, or divide the Hosts and
       Machines of one Organization (or of one Customer) among several
       Installations, in order to stay within the limits of the Free edition
       or of a plan. Separate Installations that are not used to get around
       the limits — a test lab, a standby kept for recovery, or Installations
       of different Customers of a Service Provider — are allowed.
   Sharing the official download link, and keeping copies of the official,
   unmodified installer ISO for Your own Installations, is permitted.

6. Ownership.
   The copyright and all other intellectual property rights in the Software,
   its documentation, the appliance images, the licensing tools and the name
   "AdminUpdater" belong solely and exclusively to the copyright holder. No
   ownership is transferred to You: You receive only the licence granted
   here, and all rights not expressly granted are reserved. Suggestions and
   bug reports You send may be used by the copyright holder freely and
   without obligation.

7. Third-party components.
   The appliance image contains third-party software (Debian packages and
   parts adapted from ParticleOS) under their own licences, which take
   precedence for those components. Each release's build.json names the
   Debian snapshot the image was built from; the corresponding sources are
   available from snapshot.debian.org. See the documentation page
   "License-ParticleOS".

8. Privacy and personal data.
   The Software runs entirely in Your environment. It does not contact a
   licence server and sends no telemetry; a Licence File is checked locally.
   The only contact with the outside that the appliance makes by itself is
   checking for and downloading its own updates from GitHub (github.com),
   which — as with any download — may reveal the Installation's network
   address to GitHub. The copyright holder does not receive, store or
   process Your data or the personal data of Your users, administrators,
   Customers or systems, and has no access to Your Installation. You decide
   what You share with the copyright holder (for example a bug report, a log
   excerpt or a support request) and should remove personal and confidential
   data from it; what You send is used only to answer You. The copyright
   holder is therefore not a processor of Your data within the meaning of the
   GDPR, and no data processing agreement is needed for the use of the
   Software.

9. Support.
   Support is not part of this licence; it is described in the separate
   Support Terms published with the documentation.

10. Trademarks.
    These terms do not grant permission to use the names, logos or
    trademarks of the copyright holder, except to describe the origin of the
    Software.

11. No Warranty.
    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NON-INFRINGEMENT. You install and use
    the Software at Your own risk. You are responsible for testing updates,
    keeping backups and reviewing the schedules and policies You set.

12. Limitation of Liability.
    TO THE EXTENT PERMITTED BY LAW, THE COPYRIGHT HOLDER IS NOT LIABLE FOR ANY
    DAMAGE RESULTING FROM THE INSTALLATION OR USE OF THE SOFTWARE, OR FROM THE
    IMPOSSIBILITY OF USING IT — INCLUDING LOSS OF DATA, DAMAGE TO OR
    INTERRUPTION OF HOSTS, VIRTUAL MACHINES, CONTAINERS, SNAPSHOTS, BACKUPS OR
    OTHER SYSTEMS UPDATED OR MANAGED BY THE SOFTWARE, FAILED OR INCOMPLETE
    ROLLBACKS, LOSS OF PROFIT OR BUSINESS, AND INDIRECT OR CONSEQUENTIAL
    DAMAGES. For the Free edition the copyright holder's total liability is
    excluded to the extent permitted by law; for a paid licence it is limited
    to the amount You paid for the Licence File concerned in the 12 months
    before the claim. Nothing here limits liability that cannot be limited by
    law (in particular for damage caused intentionally).

13. Termination.
    Any breach of section 5 or 6 terminates the rights granted here
    automatically. After termination You must stop using the Software.
    Rights may be reinstated by the copyright holder in writing.

14. General.
    These terms are governed by the law of the Republic of Poland. Disputes
    are settled by the common court competent for the copyright holder's
    place of residence, unless mandatory consumer law provides otherwise. If
    a provision is invalid or unenforceable, the others remain in force.
```

---
[Contents](README.md) · [Spis treści](PL-Start.md)
