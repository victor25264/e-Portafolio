---
title: "DLP and insider risk: the employee who resigned"
date: 2026-12-15
tags: ["Microsoft Purview", "DLP", "Insider Risk Management", "Communication Compliance", "Data protection"]
author: ["Victor"]
description: "Data loss prevention for email, files and devices in simulation, Insider Risk Management with an HR connector, and Communication Compliance, plus the hypotheses that the evidence contradicted."
summary: "DLP for email, files and devices in simulation, Insider Risk Management with an HR connector, and Communication Compliance."
cover:
    alt: "DLP policy in simulation mode"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

An employee at Contoso (a fictitious company) resigned and started downloading and sending confidential files. The lab built the three Purview pieces that cover this case, always in simulation, with a small group and checking the account before each change.

#### What I built

1. **A DLP policy** for Exchange, SharePoint, OneDrive and Teams that detects credit card numbers shared externally, in **simulation mode with policy tips**.
2. **Endpoint DLP** to control copying to USB, network shares and uploads to unapproved cloud services.
3. **Insider Risk Management** with the *data theft by departing users* template and an **HR connector** that reports the resignation date.
4. **Communication Compliance** to detect offensive language in Teams.

![DLP policy in simulation mode with policy tips](dlp-simulation-mode.png)

#### What broke and what I learned

**1. Endpoint DLP was only half tested.** Copying to a network share showed a warning with an *Allow* option, which is expected in simulation with policy tips. But the USB case was never tested, and an upload to a personal cloud service with Edge left no trace in Activity explorer. Without those two tests, the device channel is not proven.

**2. My hypothesis about the trigger was wrong.** I concluded that the insider risk trigger "had not updated". My own evidence said the opposite: *Resignation date set*, *Employment end date* and *In scope* were all there, and the policy even scored a download from weeks before, thanks to the lookback on past activity. Read the evidence before writing the hypothesis.

**3. Classifiers are not "trained" by me.** I blamed Communication Compliance results on a "lack of training". The classifiers it uses are Microsoft-provided trainable classifiers: they come already trained. The problem had to be elsewhere.

**4. Simulation alerts stay in simulation.** While a DLP policy is in simulation, its alerts stay in the simulation view and do not reach Defender. That is by design, and it explains an empty alert queue during testing.

#### Security and business

| Control | Attack or risk it stops | What it saves the business |
| --- | --- | --- |
| DLP for card data in email and files | Card data sent outside | Fines and loss of PCI compliance |
| Endpoint DLP | Copying to USB, network or personal cloud | The leak through channels email does not see |
| Insider Risk Management with HR connector | The employee who takes data before leaving | Losing customers or intellectual property |
| Communication Compliance | Harassment and threats in Teams | Harm to people and legal risk |

**How I would put it to management:** "We propose a single card data policy to meet PCI, first in simulation and then in block by department, with approved exceptions. Insider risk and message monitoring need a clear decision with HR and Legal about who reviews and how privacy is protected."

**Cost and friction:** E5 compliance licences for the users in scope, an alert reviewer's time, HR keeping the connector fed, and policy tips in Outlook and on devices that will generate questions.

#### References

- [DLP simulation mode](https://learn.microsoft.com/purview/dlp-simulation-mode-learn)
- [Learn about Endpoint DLP](https://learn.microsoft.com/purview/endpoint-dlp-learn-about)
- [Learn about Insider Risk Management](https://learn.microsoft.com/purview/insider-risk-management)
