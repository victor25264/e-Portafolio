---
title: "Defender for Office 365: the preset that protected nobody"
date: 2026-12-04
tags: ["Defender for Office 365", "Phishing", "BEC", "Email security", "Attack simulation"]
author: ["Victor"]
description: "Preset security policies, impersonation protection, Safe Links and Safe Attachments, Threat Explorer remediation, attack simulation and the user-reported mailbox, each tested with real messages."
summary: "Preset policies, impersonation protection, Safe Links, remediation, attack simulation and the reported-messages mailbox, each tested with real messages."
cover:
    alt: "Preset security policies"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

A Finance user at Contoso (a fictitious company) received an email impersonating the CEO and asking for a transfer. The goal was to harden email protection for the people who move money, without trusting the configuration screens: every setting had to be tested with a real message.

#### What I built

1. **Preset security policies**: *Strict* for Finance and *Standard* for everyone else.
2. **Anti-phishing with user impersonation protection** for the CEO and executives, and a custom policy to test precedence.
3. **Safe Links and Safe Attachments** reviewed, with test files and links.
4. **Threat Explorer** to find every message from a sender and soft-delete them.
5. **Automated investigation (AIR)** after remediation.
6. **A credential harvest simulation** for a small group.
7. **The user-reported messages mailbox** for the *Report* button.

![Preset security policies](preset-policies.png)

#### What broke and what I learned

**1. A preset assigned to an unsupported group does not complain; it just does not protect.** The Finance group I used was a dynamic distribution list. Learn states that dynamic distribution groups are not supported in preset policies. The wizard accepted it and Strict applied to nobody. I only found out because a GTUBE test message landed in the Junk folder of a Finance user, which is Standard behaviour, not Strict. After switching to a supported group, the same test behaved differently for a Standard user and a Strict user, which proved the change.

**2. The reports mailbox belongs to the SOC.** The mailbox that receives user-reported messages had full access granted to two regular users, one of them in Finance and herself a reporter. She could read every report in the company and delete the ones that would reveal a campaign against her. I removed that access and made the SOC mailbox the destination.

**3. Defender covers impersonation, not compromised vendors.** Impersonation protection stops a Gmail account using the CEO's name. It does not stop an email from a real supplier whose mailbox was compromised. For that, the control is a process: a verification call and dual approval for payment changes.

**4. People were the weakest link.** In the simulation, half of the targeted users submitted their password, the fastest in under a minute and a half.

#### Security and business

| Control | Attack or risk it stops | What it saves the business |
| --- | --- | --- |
| Strict for Finance, Standard for everyone | Targeted phishing against people who move money | Finance receiving the same filtering as everyone else |
| User impersonation protection | CEO fraud from personal accounts using the boss's name | Transfers requested by the "CEO" |
| Soft delete from Explorer | A campaign already delivered | More people opening it, and reversible if it was a mistake |
| A restricted SOC reports mailbox | A user, or an attacker with their account, reading or deleting reports | Leaks of reported content and loss of early warning |
| Simulation and training | The user who hands over the password | Measuring human risk and training those who fall for it |

**How I would put it to management:** "This week Defender quarantined two emails impersonating the CEO, but one in two people in the simulation gave away their password in under two minutes. The tool covers the email; the payment process needs a verification call and a second approver."

**Cost and friction:** Defender for Office 365 Plan 2 is included in Office 365 E5. Strict quarantines more mail, which brings release tickets and some false positives from personal accounts that use an executive's name. Simulations take time to plan and follow up.

#### References

- [Anti-phishing policies in Microsoft 365](https://learn.microsoft.com/defender-office-365/anti-phishing-policies-about)
- [Preset security policies in EOP and Defender for Office 365](https://learn.microsoft.com/defender-office-365/preset-security-policies)
- [Remediate malicious email delivered in Office 365](https://learn.microsoft.com/defender-office-365/remediate-malicious-email-delivered-office-365)
- [Configure user reported message settings](https://learn.microsoft.com/defender-office-365/submissions-user-reported-messages-custom-mailbox)
