---
title: "Identity Protection: acting on the risk Microsoft already detects"
date: 2026-11-14
tags: ["Entra ID", "Identity Protection", "Conditional Access", "Risk", "KQL"]
author: ["Victor"]
description: "Risk-based Conditional Access, a simulated risky sign-in from Tor, investigation, risk feedback and hunting in EntraIdSignInEvents."
summary: "Risk-based Conditional Access, a simulated risky sign-in from Tor, investigation, risk feedback and hunting with KQL."
cover:
    alt: "Risk-based Conditional Access policy"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Contoso (a fictitious company) suspects that a Sales user's password has leaked. Microsoft Entra already scores sign-ins and users for risk; the question is whether anybody acts on that signal.

#### What I built

1. **CA010**: medium and high sign-in risk requires MFA, with sign-in frequency set to *Every time*.
2. **CA011**: high user risk requires remediation.
3. **A simulated risky sign-in** from the Tor Browser with a test user.
4. **Investigation** in Risky users, Risky sign-ins and Risk detections.
5. **Risk feedback**: confirming a compromise and dismissing a false positive.
6. **Hunting** in Advanced Hunting with the current sign-in table.

![Risk-based Conditional Access policy](ca010-risky-signin.png)

#### What broke and what I learned

**1. Without "Every time", a risk policy can be satisfied by an old MFA claim.** Both risk policies first went out without the *Every time* sign-in frequency. Microsoft's risk-based policies use it so the user has to prove themselves again at the moment of risk, not rely on a session from earlier in the day.

**2. The classic control is no longer the recommendation.** For user risk, Microsoft now recommends *Require risk remediation*, which also covers passwordless users (such as admins with passkeys), instead of only forcing a password change. The decision and its reason should be written down.

**3. Reading error codes found a hidden interaction.** The Tor sign-in on Windows was blocked by a device compliance policy before the risk policy even mattered. Reading the error codes in the sign-in log explained it.

**4. Dismissing risk needs a written investigation.** I dismissed the risk of a Global Admin because the sign-in came from my own city, a real false positive. That is what *Confirm safe* is for, and the investigation behind it should be recorded, not just clicked.

```kql
EntraIdSignInEvents
| where Timestamp > ago(1d)
| where RiskLevelAggregated in (50, 100)   // 50 = medium, 100 = high
| project Timestamp, AccountUpn, IPAddress, Country, RiskLevelAggregated, RiskState, ErrorCode, ConditionalAccessStatus
| order by Timestamp desc
```

#### Security and business

| Control | Risk it reduces | What it saves the business |
| --- | --- | --- |
| Sign-in risk → MFA every time | A stolen password used from Tor, anonymous VPNs or unfamiliar properties | The password alone stops being enough when the signal is suspicious |
| User risk → remediation | Leaked credentials or an account already compromised | The attacker keeps using the account after detection |
| Confirm and dismiss | False positive noise | The SOC stops ignoring alerts because of noise |
| Hunting with KQL | Investigation limited to portal views and retention | Evidence for an incident |

**How I would put it to management:** "Microsoft already detects when a sign-in or an account looks stolen, but today nobody acts on that signal. With two rules, the system asks for extra verification or a password change at that very moment."

**Cost and friction:** Entra ID P2 for every user in scope (included in Microsoft 365 E5), users must have MFA registered first, false positives that someone must review, and tickets when a user without methods is blocked.

#### References

- [Microsoft Entra ID Protection policies](https://learn.microsoft.com/entra/id-protection/concept-identity-protection-policies)
- [Provide risk feedback in ID Protection](https://learn.microsoft.com/entra/id-protection/howto-identity-protection-risk-feedback)
- [EntraIdSignInEvents table in advanced hunting](https://learn.microsoft.com/defender-xdr/advanced-hunting-entraidsigninevents-table)
