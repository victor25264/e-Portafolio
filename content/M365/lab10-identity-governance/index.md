---
title: "Identity governance: no standing privileges and reviews that actually review"
date: 2026-11-17
tags: ["Entra ID", "PIM", "Access reviews", "Entitlement management", "Governance"]
author: ["Victor"]
description: "Privileged Identity Management for roles and groups, approvals, access reviews for guests and access packages for a partner project."
summary: "Privileged Identity Management for roles and groups, approvals, guest access reviews and access packages for a partner project."
cover:
    alt: "Authentication context for PIM"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

At Contoso (a fictitious company) nobody should hold privileges permanently, and guest and employee access must be reviewed every quarter.

#### What I built

1. **All privileged roles moved to eligible** in Privileged Identity Management (PIM), not only Global Administrator.
2. **Global Administrator settings**: two-hour maximum activation, approval, justification and an authentication context that requires a passkey through a Conditional Access policy.
3. **Activation and approval from another account**, end to end.
4. **PIM for Groups** on a group that grants access to a sensitive SharePoint site.
5. **A quarterly access review for guests.**
6. **An access package** for a partner project with a team, a site and an expiry date.

![Authentication context policy for PIM activation](ca012-pim-auth-context.png)

#### What broke and what I learned

**1. A self-review is not a review.** The guest access review asked guests to review themselves. A compromised guest simply approves itself. For guests, the reviewers should be the group owners or a sponsor.

**2. One approver is a single point of failure.** Global Administrator had one approver. Microsoft recommends at least two; if the only approver is away, the only path left is the emergency account.

**3. The emergency account is not for routine changes.** The history showed the break glass account changing my own assignment. In production, every use of an emergency account is investigated, so using it for convenience generates noise and hides real misuse.

| Control | Risk it reduces |
| --- | --- |
| Eligible roles with PIM | An admin with a stolen session has no privileges until activation, and activation asks for a passkey and approval |
| Approval and justification | Separation of duties and an audit trail for every elevation |
| PIM for Groups | Standing access to sensitive data that nobody uses |
| Guest reviews and expiring access packages | Guests still signing in months after the project ended |

#### Security and business

**How I would put it to management:** "Today five people are administrators around the clock, even though they use those permissions a few minutes a month. With PIM, privileges are requested when needed, approved and protected with a physical key, and they expire on their own; guests lose access when their project ends."

**Cost and friction:** Entra ID P2 for eligible admins (included in Microsoft 365 E5), Entra ID Governance to automate leavers, a few minutes of waiting to activate and approve, and approvers who answer within 24 hours.

#### References

- [Configure Microsoft Entra role settings in PIM](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)
- [Create an access review](https://learn.microsoft.com/entra/id-governance/create-access-review)
- [Govern access for external users in entitlement management](https://learn.microsoft.com/entra/id-governance/entitlement-management-external-users)
- [Microsoft Entra ID Governance licensing fundamentals](https://learn.microsoft.com/entra/id-governance/licensing-fundamentals)
