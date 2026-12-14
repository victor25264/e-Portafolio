---
title: "Incident response end to end: access versus persistence"
date: 2026-12-08
tags: ["Incident Response", "Defender XDR", "Exchange Online", "KQL", "Phishing"]
author: ["Victor"]
description: "An end-to-end account compromise exercise in Microsoft 365: phishing simulation, hunting with KQL, containment, and why nobody noticed the forwarding rule."
summary: "An end-to-end account compromise exercise in Microsoft 365: phishing simulation, hunting, containment, and why nobody noticed the forwarding rule."
cover:
    alt: "Message trace: not delivered"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

A senior administrator at Contoso (a fictitious company) calls the helpdesk: her mailbox is behaving strangely. Nobody else noticed anything. This lab played the full incident in a practice tenant: a credential phishing simulation, an attacker using the account, then investigation, containment and two reports, one for management and one for the technical team.

#### What I built

1. **The phishing.** An *Attack simulation training* campaign (Credential Harvest) against one user. It needs Microsoft 365 E5 or Defender for Office 365 Plan 2 for each targeted user, not just for the admin who launches it.
2. **The attacker.** A sign-in from an anonymous proxy. Conditional Access blocked the first attempt, an MFA prompt was approved, and then the attacker created an inbox rule called `.` that forwarded mail to an external address and marked it as read. Three files were downloaded from SharePoint and OneDrive.
3. **The hunt** in Advanced Hunting: a pivot on the attacker's IP in `EntraIdSignInEvents` (only one victim), and the inbox rule and downloads in `CloudAppEvents`, tagged *Anonymous proxy*.

![Downloads from an anonymous proxy in CloudAppEvents](cloudappevents-downloads.png)

4. **Containment:** revoke sessions, reset the password, review authentication methods, save the rule with `Get-InboxRule`, then delete it with `Remove-InboxRule`.

#### What broke and what I learned

**1. Access and persistence are two different things.** Each containment action cuts one of them, not both.

| Action | Cuts | Does not cut |
| --- | --- | --- |
| Revoke sessions | Refresh tokens and browser session cookies, within minutes | Access tokens already issued to apps without continuous access evaluation |
| Reset the password | A critical event for continuous access evaluation in supported clients | Inbox rules, added MFA methods, OAuth apps, registered devices |
| Delete the rule | The forwarding | Access |

After the password reset, the forwarding rule was still there until I deleted it. Microsoft's token theft playbook follows the same order I used: revoke tokens, reset the password, remove added credentials and devices, disable suspicious rules, roll back changes.

**2. A rule that exists does not mean mail left the company.** Before the lab I was sure the forward would reach the external mailbox. Outlook even marked the message as forwarded. The message trace said otherwise: *Blocked*, *Dropped*, *Not delivered*.

![Message trace: not delivered](message-trace-not-delivered.png)

Automatic external forwarding is controlled by the outbound spam policy. The default (*Automatic - System-controlled*) behaves as *Off* in newer organisations, and a blocked forward returns an NDR with `5.7.520` to the sender. Microsoft recommends setting *Off* explicitly. This changes the management report completely: "the attacker tried to forward mail and it was blocked" is not the same as "our mail was leaked".

**3. Nobody saw the alert.** A default alert policy, *Creation of forwarding/redirect rule*, exists for exactly this. With `Get-ProtectionAlert -IncludeRuleXml` (Security & Compliance PowerShell only) I confirmed it was enabled, notified the tenant admins and had no hidden filter. The audit log recorded `New-InboxRule` at the right time. Yet no alert appeared in the queue or the admin mailbox, and I could not confirm why. Practical conclusion: an *Informational* policy that nobody reads is not detection.

![The default alert policy and its rule definition](protectionalert-rulexml.png)

**4. The MFA trail was there.** My first report said "we do not know how the attacker passed MFA". Each sign-in records in *Authentication Details* which method satisfied MFA, and Entra had already flagged the user as at risk. Identity Protection was the place to start.

#### Detection and hunting

```kql
CloudAppEvents
| where AccountObjectId == "<victim object id>"
| where ActivityType == "Download"
| project Timestamp, Application, ActivityType, IPTags, ActivityObjects
```

- Filter by `AccountObjectId` rather than `AccountDisplayName contains`: display names change and collide.
- To prove containment, query `EntraIdSignInEvents` for the victim after the containment time and project `IPAddress` and `ErrorCode`.
- Blocking the proxy IP is weak: the attacker changes it. Risk-based Conditional Access acts on the *Anonymous IP address* signal instead.

#### Security and business

| Control | Risk it reduces | What it saves the business |
| --- | --- | --- |
| External forwarding *Off*, with allowed remote domains | Silent mail exfiltration through inbox rules | Customer and invoice mail leaving for days unnoticed |
| Custom external forwarding alert at Medium, routed to the SOC | Persistence that nobody sees | Going from "the user noticed" to "the SOC noticed" |
| Risk-based Conditional Access | Sign-ins from anonymous proxies and AiTM | Cutting the attacker off without waiting for a phone call |
| Phishing-resistant MFA for admins | AiTM proxies that relay MFA | Losing an admin account to one link |
| Written containment playbook | Lost time and forgotten steps | Minutes instead of hours, whoever is on shift |

**How I would put it to management:** "The attacker was inside for about 11 hours and we found out because the employee called, not because a tool warned us. We propose three low-cost changes with licences we already pay for: block external forwarding, cut risky sign-ins with Conditional Access and move administrators to passkeys."

**Cost and friction:** most of it is already in E5. Blocking forwarding affects people who forward to accountants or partners, which is solved with allowed domains. Passkeys need a short registration session per person. Risk-based policies create tickets from users who travel or use a VPN. A 24/7 SOC is the most expensive option and is not worth it before using what is already paid for.

#### References

- [Control automatic external email forwarding](https://learn.microsoft.com/defender-office-365/outbound-spam-policies-external-email-forwarding)
- [Continuous access evaluation: scenarios](https://learn.microsoft.com/entra/identity/conditional-access/concept-continuous-access-evaluation#scenarios)
- [Token theft playbook: containment](https://learn.microsoft.com/security/zero-trust/security-operations-playbook-token-theft#containment-state)
- [Alert policies in the Microsoft Defender portal](https://learn.microsoft.com/defender-xdr/alert-policies#default-alert-policies)
- [Get-ProtectionAlert](https://learn.microsoft.com/powershell/module/exchangepowershell/get-protectionalert)
- [Identity Protection risk detections](https://learn.microsoft.com/entra/id-protection/concept-identity-protection-risks)
- [Attack simulation training: requirements](https://learn.microsoft.com/defender-office-365/attack-simulation-training-get-started#what-do-you-need-to-know-before-you-begin)
