---
title: "Defender XDR and Advanced Hunting: a custom detection for encoded PowerShell"
date: 2026-12-17
tags: ["Defender XDR", "Advanced Hunting", "KQL", "Custom detection", "SOC"]
author: ["Victor"]
description: "Working an incident end to end in Defender XDR, three hunting queries, and a custom detection rule for encoded PowerShell that decodes the command for the analyst."
summary: "An incident end to end in Defender XDR, three hunting queries and a custom detection rule for encoded PowerShell."
cover:
    alt: "Custom detection rule"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

As a SOC analyst at Contoso (a fictitious company) I had to investigate an incident end to end, write hunting queries and turn one of them into a custom detection rule that alerts and collects evidence on its own.

#### What I built

1. **An incident worked from start to finish**: evidence, classification, determination and closure.
2. **Three hunting queries**: failed sign-ins (brute force), an email attachment and encoded PowerShell.
3. **A custom detection rule** from the encoded PowerShell query, with alert settings and actions, tested on the VM.
4. **ASR rules** for vulnerable drivers and Office child processes.

![Custom detection rule with its first alert](custom-detection-rule.png)

#### Detection and hunting

- **Description:** PowerShell started with an encoded command (`-enc`, `-EncodedCommand` and their abbreviations).
- **Reason:** attackers hide commands in Base64 so that a quick look at the command line reveals nothing.
- **Exceptions:** management tools that legitimately use encoded commands must be reviewed and excluded.
- **Scope:** Windows endpoints onboarded to Defender for Endpoint.

This is the corrected version, with the recommended columns (`DeviceId`, `ReportId`) added to the original query:

```kql
DeviceProcessEvents
| where Timestamp >= ago(7d)
| where FileName in~ ("powershell.exe", "pwsh.exe")
| where ProcessCommandLine matches regex @"(?i)\s[-/]e(n|nc|nco|ncod|ncode|ncoded|ncodedc|ncodedco|ncodedcom|ncodedcomm|ncodedcomma|ncodedcomman|ncodedcommand)?\s+[A-Za-z0-9+/=]{16,}"
| extend EncodedString = extract(@"(?i)\s[-/]e[a-z]*\s+([A-Za-z0-9+/=]{16,})", 1, ProcessCommandLine)
| extend DecodedCommand = base64_decode_tostring(EncodedString)
| project Timestamp, DeviceId, DeviceName, ReportId, AccountName, InitiatingProcessFileName, ProcessCommandLine, DecodedCommand
```

The `DecodedCommand` column saves the analyst a step: the alert already shows what the command does.

#### What broke and what I learned

**1. The recommended columns are recommended, not mandatory.** I predicted, with full confidence, that the rule would fail without a time column. Learn calls `Timestamp`, `DeviceId` and `ReportId` **recommended**. Without `Timestamp` the alert takes the time of the review window; without `DeviceId` the response actions on the device are not available. That is why my first rule ran but triggered no actions, which I found myself.

**2. The DLP alert could not reach Defender.** A DLP policy in simulation keeps its alerts in the simulation view, and a built-in tuning rule now turns DLP signals into behaviours. Two separate reasons for one empty queue.

**3. Answer the question that was asked.** My attachment query listed attachments, not openings. To know who opened a file, it has to be joined with the endpoint file events by SHA256.

**4. Seven days is a choice.** The `ago(7d)` window is fine for hunting, but a scheduled rule should rely on its own frequency and lookback, not on a hard-coded filter.

#### Security and business

| Control | Attack or risk it stops | What it saves the business |
| --- | --- | --- |
| Encoded PowerShell rule | Commands hidden in Base64 | An attacker acting without anyone noticing |
| ASR: vulnerable drivers | Switching off the antivirus with a signed driver (BYOVD) | Ransomware with no defence on the device |
| ASR: Office child processes | A macro launching PowerShell | Email macros as the entry point |
| Classifying and documenting incidents | Closing without knowing what happened | Repeating the investigation and failing an audit |

**How I would put it to management:** "We have our own rules that alert and gather evidence automatically when someone hides commands, and we block two typical ransomware techniques without affecting daily work."

**Cost and friction:** included in Microsoft 365 E5. The cost is analyst time (10 to 30 minutes per incident) and reviewing ASR exceptions with each department.

#### References

- [Custom detection rules](https://learn.microsoft.com/defender-xdr/custom-detection-rules)
- [Advanced hunting overview](https://learn.microsoft.com/defender-xdr/advanced-hunting-overview)
- [DLP simulation mode](https://learn.microsoft.com/purview/dlp-simulation-mode-learn)
