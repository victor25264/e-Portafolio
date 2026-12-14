---
title: "Hybrid identity: who owns an account that lives in two places"
date: 2026-12-16
tags: ["Hybrid identity", "Cloud Sync", "Active Directory", "Migration", "Entra ID"]
author: ["Victor"]
description: "Entra Cloud Sync from a lab domain, soft match by UPN, deleting and restoring synced users, password hash sync, source-of-authority transfer and an IMAP mail migration."
summary: "Entra Cloud Sync, soft match, deleting and restoring synced users, password hash sync, source-of-authority transfer and an IMAP migration."
cover:
    alt: "Cloud Sync scoping filter"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Contoso (a fictitious company) still has an on-premises Active Directory and is moving to the cloud. The lab covered the full life cycle of a hybrid identity, measured with times, error codes and negative tests, using a lab domain controller.

#### What I built

1. **A dedicated OU** and **Entra Cloud Sync** scoped to that OU only, not the whole domain.
2. **Matching an existing cloud user** to an on-premises user with the same UPN.
3. **Password changes and account disabling** in AD, timing how long they took to reach Entra.
4. **The AD Recycle Bin**, deleting and restoring a synced user from both sides.
5. **An IMAP migration** from a personal mailbox to Exchange Online.
6. **A source-of-authority (SOA) transfer** to turn one synced user into a cloud user.

![Cloud Sync scoped to a single OU](cloud-sync-scope.png)

#### What broke and what I learned

**1. My predictions kept failing in the same place: who is in charge of a hybrid account.**

- I expected syncing a user that already existed in the cloud to fail. Instead, Entra **matched it by UPN** (soft match) to the cloud account, which had no admin roles.
- I expected a deleted synced user could only be restored from AD. It **can be restored from the cloud**, but it comes back half-way: no longer synced.
- I expected that taking a user out of sync scope would turn it into a cloud account. **Taking it out of scope deletes it.** To move one user to the cloud, you **transfer its source of authority**.

**2. Least privilege applies to hybrid work too.** I used Global Administrator to install the agent, create the TAP and transfer the SOA. Learn points to smaller roles: Hybrid Identity Administrator, Authentication Administrator and Hybrid Administrator.

**3. Matching is also an attack path.** Soft and hard matching let an on-premises object take over a cloud account with the same UPN or immutable ID. When you are not deliberately joining accounts, blocking both closes that path.

**4. A migration leaves credentials behind.** IMAP migration needed an app password and a CSV with credentials. Both have to be revoked and deleted when the migration ends. IMAP also only moves mail: no contacts, calendar or tasks.

#### Security and business

| Control | Attack or risk it stops | What it saves the business |
| --- | --- | --- |
| Block soft match and hard match takeover when not joining accounts | An AD object taking over a cloud account with the same UPN or immutable ID | Takeover of cloud admins from on-premises |
| AD Recycle Bin | A mistaken deletion that creates a new account when the user is recreated | Losing the mailbox, OneDrive and permissions tied to the object |
| Password hash sync | Depending only on AD; lets Identity Protection detect leaked credentials | Sign-ins with leaked passwords; continuity if AD goes down |
| Minimal roles with PIM | Permanent Global Administrator used for routine tasks | One stolen session controlling the whole tenant |
| Revoke the app password and delete the CSV after IMAP | Mail credentials left alive in a file | Persistent access to the source mailbox |

**How I would put it to management:** "For the move to the cloud to be safe, removing an employee in AD must cut their cloud access within minutes, and every account must have a single, known source of truth. Both are settings we control today, at no licence cost."

**Cost and friction:** Cloud Sync and password hash sync are included with Entra ID. The cost is planning: choosing what syncs, inventorying service accounts, and testing deletions and restores before production.

#### References

- [Cloud Sync prerequisites](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-prerequisites)
- [UserPrincipalName soft match](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-syncservice-features#userprincipalname-soft-match)
- [How password hash synchronization works](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-password-hash-synchronization#how-password-hash-synchronization-works)
