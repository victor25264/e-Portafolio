---
title: "Retention, audit and eDiscovery: a litigation from start to finish"
date: 2026-12-05
tags: ["Microsoft Purview", "Retention", "eDiscovery", "Audit", "Compliance"]
author: ["Victor"]
description: "A seven-year retention policy, audit searches, an eDiscovery Premium case with holds, purge and recovery of evidence, a review set and delay holds in Microsoft Purview."
summary: "Seven-year retention, audit searches, an eDiscovery Premium case with holds, purge and recovery, a review set and delay holds."
cover:
    alt: "Retention policy created"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Legal at Contoso (a fictitious company) asks to keep Finance email for seven years and to find evidence for a lawsuit. The lab followed a litigation from start to finish.

#### What I built

1. **Least-privilege roles** for Purview: I added and then removed a broad compliance role once the task was done.
2. **A retention policy**: Finance mail kept for seven years.
3. **A retention label** for contracts, published to the right locations.
4. **Audit searches** with PowerShell, removing duplicate records.
5. **An eDiscovery Premium case** with holds on each custodian and a search.
6. **A purge of an email and its recovery** from the *Purges* folder, proving the hold preserved it.
7. **A review set**, tagging *For Review* and exporting.
8. **Delay hold**, read in the mailbox diagnostics after removing a hold.

![Retention policy created](retention-policy-created.png)

#### What broke and what I learned

**1. A hold is only real if you check it on the mailbox.** Creating the case is not proof. The evidence is the hold on each custodian's mailbox (`InPlaceHolds`), checked after the policy had time to apply. Learn warns that a retention policy can take up to a week to be enforced.

**2. Purged does not mean gone, when there is a hold.** A purged message under hold moves to *Purges* in Recoverable Items and can be recovered for the case. Without the hold, the same action would destroy evidence.

**3. Removing a hold does not release the mailbox at once.** After removing a hold, Exchange applies a **delay hold** of 30 days. It protects against an administrator who removes a hold by mistake or on purpose to delete content.

**4. Duplicates distort audit numbers.** Audit searches can return repeated records; counting activity without removing them inflates the numbers you put in a report.

#### Security and business

| Control | Attack or risk it stops | What it saves the business |
| --- | --- | --- |
| Seven-year retention for Finance | An employee deleting or purging mail to hide fraud | Losing records the law requires, and fines for not keeping them |
| Case holds on each custodian, verified | Destruction of evidence during litigation | Court sanctions and losing the case for lack of evidence |
| 30-day delay hold | An admin removing a hold to delete content | Irreversible damage from a single click |
| Audit Premium with one-year retention | Malicious deletion discovered months later | Not being able to attribute who did it and from where |
| eDiscovery Manager through PIM, not permanent | A compromised account able to export all mail | Mass data leaks through a legitimate tool |

**How I would put it to management:** "I propose keeping Finance email for seven years and running eDiscovery cases with holds verified on every person involved. If there is a lawsuit or a fraud, we can prove what happened and that nobody destroyed the evidence."

**Cost and friction:** included in Microsoft 365 E5 (Audit Premium and eDiscovery Premium). Retention keeps data that would otherwise be deleted, which increases storage, and eDiscovery roles must be granted carefully because they can read and export everything.

#### References

- [Manage holds in eDiscovery](https://learn.microsoft.com/purview/edisc-hold-manage#check-for-holds-on-a-mailbox-or-site)
- [Identify Exchange mailbox hold types: delay hold](https://learn.microsoft.com/purview/edisc-hold-types-mailboxes#manage-mailboxes-on-delay-hold)
- [Learn about retention policies and retention labels](https://learn.microsoft.com/purview/retention)
