---
title: "Defender for Endpoint: I predicted audit first, then deployed block first"
date: 2026-12-10
tags: ["Defender for Endpoint", "EDR", "ASR", "Intune", "Incident response"]
author: ["Victor"]
description: "Onboarding through Intune, antivirus and tamper protection, attack surface reduction rules, isolation, indicators and the Defender risk signal feeding Conditional Access."
summary: "Onboarding through Intune, tamper protection, ASR rules, isolation, indicators and the Defender risk signal feeding Conditional Access."
cover:
    alt: "ASR LSASS rule event"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

A Sales laptop at Contoso (a fictitious company) shows suspicious behaviour after an attachment was opened. The lab went through the full cycle on a single VM: onboard, harden, detect, investigate, contain, hunt and close the loop with Intune.

#### What I built

1. **Onboarding through Intune** with the Defender–Intune connector and an EDR policy.
2. **Antivirus policy and tamper protection**, tested by trying to switch Defender off as a local admin.
3. **Attack surface reduction (ASR) rules** from Intune.
4. **Investigation and containment**: device isolation with an exception for Teams and Outlook.
5. **Indicators** for a file hash and a URL.
6. **The Defender machine risk score in Intune compliance**, so Conditional Access blocks an infected device.

![ASR event for the LSASS credential theft rule](asr-lsass-audit.png)

#### What broke and what I learned

**1. I said "audit first" with full confidence, then did the opposite.** In the pre-test I predicted that ASR rules should start in audit. In the lab I put ten rules straight into block, including a non-standard one, and left two of the three rules Microsoft calls *standard protection* (credential theft from LSASS and abuse of vulnerable signed drivers) in audit. Microsoft's guidance is the reverse: the standard rules can go to block with little testing; the rest should be audited first. The non-standard prevalence rule then blocked my own test binary and hid the indicator test. That is the "Monday morning in Finance" outage from my pre-test, in miniature.

**2. Test hygiene matters.** A folder exclusion I had created for testing, and a real tool left on the VM, changed the results. Tests need a clean baseline and a clean-up afterwards.

**3. The loop with Intune is the real value.** When Defender raises the device risk, Intune marks it non-compliant and Conditional Access cuts its access to SharePoint and Outlook. Detection becomes containment without anyone clicking.

#### Detection and hunting

- The ASR event above maps to [T1003.001 LSASS Memory](https://attack.mitre.org/techniques/T1003/001/), as shown by Defender.
- In audit mode the rule reports `Is Enforced: False`. Reviewing these events before switching to block shows exactly which processes would be affected.

#### Security and business

| Control | Attack or risk it stops | What it saves the business |
| --- | --- | --- |
| Tamper protection | An attacker with local admin switching Defender off before acting | Ransomware running unseen |
| Standard ASR rules in block | LSASS dumping, vulnerable drivers (BYOVD), WMI persistence | Credential theft and lateral movement from one laptop |
| Isolation with a Teams and Outlook exception | Exfiltration and lateral movement from a compromised device | Containing without cutting the user off completely |
| Hash and URL indicators | A known IoC before Microsoft has a signature | Response in minutes (hash) or hours (URL) to a targeted campaign |
| Defender risk → compliance → Conditional Access | An infected device still reaching SharePoint and Outlook | Customer data leaving through an infected laptop |

**How I would put it to management:** "Defender for Endpoint, connected to Intune, stops a laptop with malware from reaching company email and files, and lets us isolate it in minutes. The licences are already in Microsoft 365 E5."

**Cost and friction:** included in Microsoft 365 E5. The cost is tuning: auditing non-standard ASR rules with each department, handling exclusions, and helpdesk calls when a device is isolated or marked non-compliant.

#### References

- [Attack surface reduction rules overview](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-overview)
- [ASR rules reference](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-reference)
- [ASR rules deployment guide](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-deployment)
