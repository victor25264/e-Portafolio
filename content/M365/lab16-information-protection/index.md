---
title: "Sensitivity labels: order, encryption and what a container label does not do"
date: 2026-12-03
tags: ["Microsoft Purview", "Information protection", "Sensitivity labels", "Encryption", "PCI"]
author: ["Victor"]
description: "Reviewing Microsoft's default sensitivity labels, label policies with downgrade justification, service-side auto-labeling for card numbers, encryption and container labels in Microsoft Purview."
summary: "Default sensitivity labels, downgrade justification, auto-labeling for card numbers, encryption and container labels in Microsoft Purview."
cover:
    alt: "Justification required to downgrade a label"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Contoso (a fictitious company) must classify and protect confidential data such as credit card numbers and strategic plans. The tenant already had Microsoft's default sensitivity labels, so the first decision was to review them instead of creating duplicates.

#### What I built

1. **A review of the default labels** (Personal, Public, General, Confidential, Highly Confidential) against Learn.
2. **A label policy** with mandatory justification when lowering or removing a label.
3. **Client-side recommendation and service-side auto-labeling** for documents with credit card numbers, starting in **simulation**.
4. **Encryption** on *Highly Confidential* so only the organisation can open the file, and a negative test with an outside account.
5. **A container label** for a private site without guests.

![Justification required to downgrade a label](downgrade-justification.png)

#### What broke and what I learned

**1. Two confident mistakes, both about label order.** I expected that moving from *Highly Confidential* to *Public* would not ask for justification, and it did: any change to a lower-priority label is a downgrade. I also expected a document with twelve card numbers to be recommended *Confidential*; it was recommended *Highly Confidential*. The label order (priority) drives both behaviours, so it has to be designed, not inherited by accident.

**2. A container label does not touch the files or the site's sharing settings.** I thought applying a label to a site would label its documents. It did not: a document already labelled *Confidential* kept its label. A container label controls the site itself (privacy, guest access, external sharing options); the files inside keep their own labels.

**3. The emergency account is not a work account.** Twice I found the break glass account used for routine work: once with a powerful Graph permission granted "for some tests", once to invite an external user. I revoked the permission. Every routine use of an emergency account generates noise and hides real misuse.

**4. Encryption proves itself only from outside.** The negative test was the convincing one: an encrypted *Highly Confidential* file could not be opened by an account outside the organisation.

#### Security and business

| Control | Attack or risk it stops | What it saves the business |
| --- | --- | --- |
| Highly Confidential encrypted for the organisation only | A forwarded, stolen or uploaded file cannot be opened outside | A leaked strategic plan that nobody can read |
| Justification when downgrading | Removing protection without a trace | Knowing who unprotected what, when and why |
| Service-side auto-labeling, starting in simulation | Card data unclassified in shared sites | PCI compliance without relying on each user, and without breaking anything on day one |
| Container label: private, no guests | An owner adding an outsider to the Finance team | A third party seeing the whole site |

**How I would put it to management:** "Purview found and labelled documents with card numbers without anyone doing it by hand, and encryption means that even if one of those files leaves the company, it cannot be opened. We start in simulation so nothing breaks on the first day."

**Cost and friction:** included in Office 365 E5; container labels also need Entra ID P1. Encryption limits some features for encrypted files, users will ask why they cannot downgrade freely, and auto-labeling needs time in simulation before enforcement.

#### References

- [Use sensitivity labels to protect groups and sites](https://learn.microsoft.com/purview/sensitivity-labels-teams-groups-sites)
- [Automatically apply a sensitivity label](https://learn.microsoft.com/purview/apply-sensitivity-label-automatically)
- [Restrict access to content with sensitivity labels and encryption](https://learn.microsoft.com/purview/encryption-sensitivity-labels)
