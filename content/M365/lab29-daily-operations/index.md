---
title: "Daily operations: four tickets and what each one taught me"
date: 2026-11-30
tags: ["Operations", "Exchange Online", "Conditional Access", "Recovery", "Service health"]
author: ["Victor"]
description: "Second-line support in Microsoft 365: a missing email, a Conditional Access block, recovering deleted data and users, and writing an accurate note to management about a Microsoft outage."
summary: "A missing email, a Conditional Access block, recovering deleted data and users, and an accurate note to management about an outage."
cover:
    alt: "What If result"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

I acted as second-line support for Contoso (a fictitious company). Four typical tickets arrived: an email that "never arrived", a user who could not sign in, something deleted by mistake, and a Microsoft service incident that management wanted explained.

#### What I built

1. **The missing email.** Message trace showed it was delivered; an inbox rule had moved it to another folder. A second test to a non-existent address returned `550 5.1.10` and a non-delivery report. I also found why timestamps were three hours off: the mailbox was set to a different time zone.
2. **The blocked user.** The sign-in log showed error `53003`. I reproduced it with **What If** using the same app, platform, IP and country, and both views agreed on which Conditional Access policy blocked the sign-in.
3. **Recovery**, each one verified rather than trusting the "restored" message:
   - a file from the first-stage and second-stage SharePoint recycle bins;
   - an email from *Recoverable items* after emptying *Deleted items*;
   - a deleted user restored within 30 days.
4. **Service health and Message center** for a real Microsoft incident, and a note for management.

![What If result matching the sign-in log](whatif-ca-block.png)

#### What broke and what I learned

**1. Restoring a user brings back more than the account.** I predicted, with full confidence, that a restored user would have to be re-added to its groups. The lab proved otherwise: the user came back with the **same object ID**, the same security group membership, licence, OneDrive and mailbox. Microsoft states that within 30 days the account and its associated data are restored. Recreating a user instead of restoring it breaks history and permissions.

**2. A note to management has to be exact.** My first draft said the incident affected "all users" and was caused by "an internal network change". The Microsoft advisory said users *may* have been unable to access the service, that features not depending on Exchange kept working, and the root cause was not confirmed yet. Overstating an incident to executives costs credibility the next time.

**3. Check the current state before recommending a migration.** SMTP AUTH was already disabled in the tenant (`SmtpClientAuthenticationDisabled : True`). A printer using it would already be failing today, unless its mailbox had an exception, because the per-mailbox setting wins over the organisation setting.

**4. Diagnose before opening exceptions.** The fix for a Conditional Access block is not to exclude the user. The sign-in log and What If tell you which policy and condition blocked it, so the change can be precise.

#### Security and business

| Practice | Risk it reduces | What it saves the business |
| --- | --- | --- |
| Diagnose with the sign-in log before touching Conditional Access | Blind exceptions | A "cannot sign in" ticket becoming a permanent hole |
| Tested recycle bins and recovery | Data loss from human error | Hours of lost work and dependence on backups for simple cases |
| Restore instead of recreate users | Accounts without history or permissions | Broken access and orphaned data |
| SMTP AUTH off, with exceptions inventoried | Sending mail with stolen username and password | A printer becoming the door to email fraud |
| Service health notifications and an alternative channel | Learning about a Microsoft incident late | Users left in the dark during an outage |

**How I would put it to management:** "When Microsoft has an outage we cannot fix it, but we can know first and inform everyone through an alternative channel agreed in advance. I propose subscribing the support team to service alerts and keeping a short contact list ready."

**Cost and friction:** almost nothing in licences, since it is all included in Office 365 E5. The cost is process: inventorying devices that send mail, keeping the contact list updated and rehearsing the communication once a year.

#### References

- [Restore a user in Microsoft 365](https://learn.microsoft.com/microsoft-365/admin/add-users/restore-user)
- [Enable or disable SMTP AUTH in Exchange Online](https://learn.microsoft.com/exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission)
- [Conditional Access What If tool](https://learn.microsoft.com/entra/identity/conditional-access/what-if-tool)
