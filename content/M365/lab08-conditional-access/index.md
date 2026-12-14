---
title: "Conditional Access: nine policies and the mistakes What If caught"
date: 2026-10-31
tags: ["Entra ID", "Conditional Access", "Zero Trust", "MFA", "Identity"]
author: ["Victor"]
description: "Designing a Zero Trust baseline of nine Conditional Access policies for a fictitious company, and the configuration mistakes that What If exposed before they locked anyone out."
summary: "Designing a Zero Trust baseline of nine Conditional Access policies, and the configuration mistakes that What If exposed before they locked anyone out."
cover:
    alt: "Conditional Access policy list"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Contoso (a fictitious company) wants a Zero Trust baseline for identity. Today a stolen password, a legacy mail client or a convincing phishing code can give an attacker the mailbox, and if the victim is an administrator, the whole tenant. The goal was a set of Conditional Access policies that closes those doors, deployed safely: **report-only first, then on, one by one**.

#### What I built

Nine policies, with a naming convention that keeps them in order (`CA001 - scope - control`):

| Policy | Control |
| --- | --- |
| CA001 | MFA for all users |
| CA002 | Block legacy authentication |
| CA003 | Phishing-resistant authentication strength for admin roles |
| CA004 | Compliant or hybrid-joined device on Windows |
| CA005 | App protection policy on iOS and Android |
| CA006 | Block countries outside a named location |
| CA007 | 8-hour sign-in frequency, no persistent session on unmanaged devices |
| CA008 | Block the device code flow |
| CA009 | MFA to register security information, except from trusted locations |

![Conditional Access policy list](policies-on.png)

Every policy excludes a dedicated **emergency access (break glass)** group. Before turning anything on, I tested seven scenarios with the **What If** tool: an admin abroad, a mobile user without app protection, a guest, a service account and the break glass account itself.

#### What broke and what I learned

Report-only mode did its job: it let me find five configuration mistakes without blocking anyone.

1. **Break glass was excluded from only 2 of the 9 policies.** The What If for the break glass account showed CA007 and CA009 still applying to it. Forgetting this exclusion is the most dangerous mistake in Conditional Access: it is how administrators lock themselves out.
2. **Wrong scope in four policies.** CA001 targeted specific users and only the browser; CA009 targeted all resources instead of the *Register security information* user action.
3. **A device filter in the wrong direction.** CA007 used *Include* with `device.isCompliant -eq True`, which applied the policy only to compliant devices, the opposite of the intent. The fix is *Exclude filtered devices*, so the policy applies to everything except compliant devices.

| Device filter | With `device.isCompliant -eq True` it applies to |
| --- | --- |
| Include filtered devices | Only compliant devices |
| Exclude filtered devices | Everything except compliant devices (unmanaged) |

![What If input for the break glass account](whatif-breakglass-input.png)

![What If result: no policies apply](whatif-breakglass-result.png)

A lesson about What If itself: **"0 policies apply" only proves an exclusion if the conditions would otherwise trigger each policy**. If you test CA006 from an allowed country, it does not apply because the condition was not met, not because the account is excluded. An empty or unresolved IP counts as an unknown location, and CA006 blocks it, which is the safe behaviour.

The last lesson was about process: I switched all policies on within two minutes. The right way is one at a time, with a real sign-in and the *Conditional Access* tab of the sign-in log as evidence between each one.

#### The attack I misunderstood

Before the lab I believed device code phishing worked through a proxy and that CA008 required phishing-resistant MFA. Both were wrong. In device code phishing the attacker generates a real code, the victim types it into the **legitimate** Microsoft page and signs in, MFA included, and the attacker receives the tokens. MFA does not help because the victim completes it. That is why CA008 does not ask for anything: it **blocks the flow**. Microsoft documented this technique in the [Storm-2372 campaign](https://www.microsoft.com/security/blog/2025/02/13/storm-2372-conducts-device-code-phishing-campaign/).

#### Security and business

| Policy | Risk it reduces | What it saves the business |
| --- | --- | --- |
| CA001 MFA | Stolen or sprayed passwords | A leaked password is no longer enough |
| CA002 Legacy auth | Password spray over IMAP, POP or SMTP, which skip MFA | Closes the back door around CA001 |
| CA003 Admins | AiTM phishing that steals an admin session cookie | Losing the whole tenant to one click |
| CA008 Device code | Device code phishing that works even with MFA | Mailbox theft and internal spread |
| CA009 Registration | An attacker registering their own MFA method first | Long-term takeover of the account |

**How I would put it to management:** "Today a stolen password or a deceptive code can give an attacker our email and, for an administrator, the whole company. Nine access rules close those doors without buying anything new, in exchange for one more verification step for employees and an inventory of old printers and apps before we block legacy protocols."

**Cost and friction:** an Entra ID P1 licence for every user in scope, an inventory of legacy authentication before CA002, a Temporary Access Pass for new hires who are outside the office, guests who cannot use their own Windows devices under CA004, and more helpdesk tickets in the first weeks.

#### References

- [Users and groups in Conditional Access](https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-users-groups)
- [Manage emergency access accounts in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/role-based-access-control/security-emergency-access)
- [Cross-tenant access with Microsoft Entra External ID](https://learn.microsoft.com/entra/external-id/cross-tenant-access-overview)
- [Storm-2372 conducts device code phishing campaign (Microsoft Security Blog)](https://www.microsoft.com/security/blog/2025/02/13/storm-2372-conducts-device-code-phishing-campaign/)
