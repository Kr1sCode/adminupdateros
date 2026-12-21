# License

AdminUpdaterOS and the AdminUpdater panel are distributed under the license below — **free for any use, commercial included, for 1 host and 5 machines**; bigger fleets: a yearly licence for businesses, see [Licensing and editions](Licensing.md) · [Licencja i wersje](PL-Licencja.md). **Polish version (binding for customers in Poland):** [Umowa licencyjna](PL-Umowa-licencyjna.md).

The image also contains Debian packages under their own free licenses. Each release carries `SOURCES.txt` (every component and its source package), `SOURCE-OFFER.txt` (the written offer for the GPL/LGPL sources) and an SBOM, and its `build.json` names the [snapshot.debian.org](https://snapshot.debian.org) archive state it was built from. Parts of the image layout are adapted from ParticleOS — see [License-ParticleOS](License-ParticleOS.md).

The installer records which version of these terms was accepted; after an update to a version with new terms the panel asks an administrator to accept them (Settings → Licence).

**Earlier versions of the panel** that were published as Docker images (0.4.x and older) are no longer distributed and are not supported; they are covered by the terms they were published with.

```
AdminUpdater License
Version 2.2 — 21 December 2026

Copyright (c) 2026 Kr1sCode (www.krzysztofgawkowski.pl)
All rights reserved, except as expressly granted below.

------------------------------------------------------------------------
Summary (non-binding)
------------------------------------------------------------------------
AdminUpdater (delivered as the AdminUpdaterOS appliance) is free for any use —
personal, homelab, education and COMMERCIAL — for 1 host and 5 machines (the
Free edition). Bigger fleets need a yearly licence (Pro 5, Pro 20, Unlimited)
for one installation, sold to businesses only. One installation may manage
the infrastructure of many customers of an IT service provider; the plan's
limits count all of it together. By installing or using the software You
accept these terms; the appliance records which version You accepted. The
software is not open source: no reselling, no modified copies, no getting
around the licence check or the limits. Security updates are provided at
least until 31 December 2031. The author is not liable for damage resulting
from installing or using it, as far as the law allows; consumers keep their
statutory rights. The binding terms are below; a Polish version is published
with the documentation.

------------------------------------------------------------------------
Terms
------------------------------------------------------------------------

1. Definitions.
   "Software" means AdminUpdater and the AdminUpdaterOS appliance images
   (installer ISO, system updates) published by the copyright holder, the
   programs the Software sends to or writes on Your hosts to drive them
   (the host gates, the host and guest set-up scripts and the Veeam
   collector), and their documentation. "You" means the individual or
   entity using the Software. "Consumer" means a natural person using the
   Software for purposes not directly related to their business or
   profession. "Organization" means a legal entity together with the
   entities it controls or is controlled by. "Service Provider" means an
   Organization that provides IT services to third parties ("Customers").
   "Installation" means one AdminUpdaterOS appliance, identified by the
   installation code it shows (Settings → Licence). "Host" means one
   Proxmox VE node or one Hyper-V host. "Machine" means a virtual machine
   or container with an update or snapshot schedule switched on, or one
   updated or snapshotted through the Software by hand. "Licence File"
   means a licence issued and signed by the copyright holder for one
   Installation. "Copyright holder" means Kr1sCode, the author of the
   Software, reachable through www.krzysztofgawkowski.pl.

2. Acceptance.
   By installing, starting or using the Software — including by ticking the
   acceptance box in the installer or accepting the terms in the panel — You
   agree to these terms. The Installation records the version of the terms
   accepted, a checksum of their text, the time and who accepted them
   (Settings → Licence). If You do not agree, do not install or use the
   Software. If You accept on behalf of an Organization, You confirm that
   You are authorised to bind it.

3. Free edition.
   The copyright holder grants You a worldwide, royalty-free, non-exclusive,
   non-transferable licence, for an indefinite period, to install and use
   the Software, for any purpose including commercial use, with up to 1 Host
   and 5 Machines per Installation. The licence covers installing the
   Software, running it, and keeping the copies needed for that (including
   backups of an Installation's settings). The Free edition is meant for
   one Organization (or, for a Service Provider, for one Customer's
   infrastructure): see section 5(e).

4. Paid licence.
   (a) Use beyond the limits of section 3 requires a Licence File. A Licence
       File names a plan (Pro 5: 5 Hosts / 100 Machines; Pro 20: 20 Hosts /
       500 Machines; Unlimited: no limit), is valid for the period it states
       (normally one year) and for the one Installation whose code it names.
   (b) Within its plan and period, a Licence File grants You a worldwide,
       non-exclusive, non-transferable licence to use the Software on that
       Installation for any purpose, including commercial use, within the
       scope described in section 3.
   (c) Licence Files are sold to entrepreneurs (businesses) only, for use
       related to their business. Prices, payment, invoicing, renewal and
       refunds are set out in the order or the separate terms of sale; if
       those terms conflict with these, these terms prevail for the use of
       the Software.
   (d) A Service Provider may use one Installation to manage the
       infrastructure of many Customers. The Hosts and Machines of all
       Customers count together against the limits of the plan; the Service
       Provider is responsible for its Customers' use and for informing them
       of these terms where they interact with the Software.
   (e) After a Licence File expires the Software keeps working for a grace
       period of 30 days and then returns to the limits of section 3. No
       data is deleted.
   (f) When an Installation is replaced (a new appliance, a reinstall, a
       factory reset), the copyright holder re-issues the Licence File for
       the new installation code for the remaining period, on request.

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
       this restriction (in particular to achieve interoperability, art. 75
       of the Polish Copyright Act / art. 6 of Directive 2009/24/EC);
   (e) install several Installations side by side, or divide the Hosts and
       Machines of one Organization (or of one Customer) among several
       Installations, in order to stay within the limits of the Free edition
       or of a plan. Separate Installations that are not used to get around
       the limits — a test lab, a standby kept for recovery, or Installations
       of different Customers of a Service Provider — are allowed.
   Sharing the official download link, and keeping copies of the official,
   unmodified installer ISO for Your own Installations, is permitted.
   Nothing in this section limits what the licences of third-party
   components allow for those components (section 7).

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
   precedence for those components: they may be used, studied, modified and
   redistributed as those licences allow (for libraries under the LGPL this
   includes the modification and reverse engineering needed to use a
   modified version of the library). Each release lists these components and
   their source packages (SOURCES.txt, and an SBOM) and names the
   snapshot.debian.org archive state it was built from, where the
   corresponding sources are published. For at least three years after a
   release, the copyright holder also provides the corresponding source of
   the GPL and LGPL components on request, for no more than the cost of
   providing it (SOURCE-OFFER.txt in each release). See the documentation
   page "License-ParticleOS".

8. Privacy and personal data.
   The Software runs entirely in Your environment. It does not contact a
   licence server and sends no telemetry; a Licence File is checked locally.
   By itself the appliance connects only to: GitHub (github.com and its
   download hosts), to check for and download its own updates; the time
   servers (NTP) and name servers (DNS) its network is set up with, or —
   when none are given — the public ones listed in the documentation
   ("Security", outgoing connections). Everything else it connects to is
   configured by You: Your hosts, Your mail server, Your SIEM, Your Veeam
   server. These connections may reveal the Installation's network address
   to the parties concerned. The copyright holder does not receive, store or
   process the data in Your Installation or the personal data of Your users,
   administrators, Customers or systems, and has no access to Your
   Installation; it is therefore not a processor of that data within the
   meaning of the GDPR. You decide what You share with the copyright holder
   (for example a bug report, a log excerpt or a support request) and should
   remove personal and confidential data from it; what You send is used only
   to answer You. The contact and invoicing data You give when ordering or
   asking for a Licence File (name, organization, e-mail address,
   installation code) are processed by the copyright holder as controller,
   to issue, re-issue and support the licence and to meet accounting
   obligations, and are kept for as long as the law requires.

9. Support and security updates.
   (a) Support is not part of this licence; it is described in the separate
       Support Terms published with the documentation.
   (b) Security updates for the Software (including the appliance's base
       system) are published through the update channel at least until
       31 December 2031 (the end of the support period), and for each
       release line for at least the period stated in the documentation.
       Fixes go into the newest release; keeping the Installation updated is
       Your responsibility. The end of the support period is announced in
       the documentation at least one year in advance.
   (c) Vulnerabilities are handled under the security policy published with
       the documentation ("Security"), including private reporting.

10. Trademarks.
    These terms do not grant permission to use the names, logos or
    trademarks of the copyright holder, except to describe the origin of the
    Software. Proxmox is a registered trademark of Proxmox Server Solutions
    GmbH; Hyper-V and Windows are trademarks of Microsoft Corporation; Veeam
    is a trademark of Veeam Software; Debian is a registered trademark of
    Software in the Public Interest, Inc. The Software is not affiliated with
    or endorsed by them; these names are used only to describe what the
    Software works with.

11. No Warranty.
    TO THE EXTENT PERMITTED BY LAW, THE SOFTWARE IS PROVIDED "AS IS", WITHOUT
    WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO
    THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
    NON-INFRINGEMENT; for an entrepreneur, liability under the statutory
    warranty for defects (rękojmia, art. 556 and following of the Polish
    Civil Code) is excluded. You install and use the Software at Your own
    risk. You are responsible for testing updates, keeping backups and
    reviewing the schedules and policies You set.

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

13. Consumers.
    If You are a Consumer, sections 11 and 12 apply only as far as the law
    applicable to consumer contracts allows, and nothing in these terms
    limits Your statutory rights. Licence Files are not offered to
    Consumers (section 4(c)); a Consumer may use the Free edition.

14. Termination.
    Any breach of section 5 or 6 terminates the rights granted here
    automatically. After termination You must stop using the Software.
    Rights may be reinstated by the copyright holder in writing.

15. Changes to these terms.
    The copyright holder may publish new versions of these terms. A new
    version applies to versions of the Software published after it, once
    accepted (the panel asks an administrator to accept it after an update);
    for a valid Licence File, the terms accepted when it was issued keep
    applying until it expires unless You accept the new ones. Each version is
    numbered and dated.

16. General.
    These terms are governed by the law of the Republic of Poland. Disputes
    are settled by the common court competent for the copyright holder's
    place of residence or seat — in intellectual property matters, the court
    competent for such matters — unless mandatory consumer law provides
    otherwise. These terms are published in English and in Polish; for
    customers in Poland the Polish version prevails, otherwise the English
    version. If a provision is invalid or unenforceable, the others remain
    in force.
```

---
[Contents](README.md) · [Spis treści](PL-Start.md)
