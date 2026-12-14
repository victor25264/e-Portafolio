---
title: "Defender XDR advanced: attack disruption, unified RBAC and NRT rules"
date: 2026-12-28
tags: ["Defender XDR", "Attack disruption", "RBAC", "NRT detection", "Exposure Management"]
author: ["Victor"]
description: "Checking the prerequisites for automatic attack disruption, least-privilege unified RBAC, critical asset classification, attack paths and a near-real-time detection rule that alerted in three minutes."
summary: "Automatic attack disruption prerequisites, unified RBAC, critical assets, attack paths and a near-real-time rule that alerted in three minutes."
cover:
    alt: "NRT rule with no lookback"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Contoso (a fictitious company) wants Defender XDR to stop an attack on its own, analysts with only the access they need, and detections that fire in minutes, not hours.

#### What I built

1. **A full review of the prerequisites for automatic attack disruption**, without skipping any.
2. **A least-privilege role** for a tier-1 SOC analyst in unified role-based access control (RBAC).
3. **Critical asset classification** and a look at **attack paths** in Exposure Management.
4. **A near-real-time (NRT) detection rule** for reconnaissance with `whoami`, which alerted and acted within three minutes.

![NRT rule: there is no lookback period](nrt-rule-no-lookback.png)

#### What broke and what I learned

**1. Endpoint already used the unified model.** I could not explain why a new analyst role applied instantly. Learn says that since 2025 unified RBAC is the **default** model for new Defender for Endpoint tenants, which is why Endpoint did not appear in the workload settings and why my role took effect at once.

**2. NRT rules do not look back.** The wizard says it plainly: near-real-time rules run as events arrive, "so there is no lookback period". A `whoami` run before the rule was ready did not alert; the one run afterwards alerted in three minutes. There was also no limit of 20 NRT rules: Learn recommends NRT for any rule that qualifies.

**3. Empty attack paths were not caused by missing critical assets.** There were classified assets. Learn gives other causes: too little data (one device, no identity sensor at the time, no cloud resources).

**4. A feature I expected was gone.** Microsoft had retired the deception feature, something I only found by checking instead of assuming.

#### Detection and hunting

```kql
DeviceProcessEvents
| where FileName =~ "whoami.exe"
| where ProcessCommandLine has_any ("/groups", "/priv", "/all")
| project Timestamp, DeviceId, DeviceName, ReportId, ProcessId, AccountName, ProcessCommandLine, InitiatingProcessFileName
```

- NRT rules need a query on a single table with supported operators: no `join`, no `summarize`, no `order by`.
- `whoami /groups` or `/priv` alone is weak evidence; its value is in correlation with other activity on the same device.

#### Security and business

| Control | Attack or risk it stops | What it saves the business |
| --- | --- | --- |
| Attack disruption with all prerequisites | Ransomware spreading from device to device | One infected laptop becoming an encrypted network |
| Least-privilege unified RBAC | An analyst with more power than needed | Errors or abuse nobody can audit |
| NRT reconnaissance rule | An attacker exploring after getting in | Detecting it in minutes instead of hours |
| Well-classified critical assets | Defending the wrong things | Spending effort where it does not matter |

**How I would put it to management:** "Contoso already meets the requirements for Defender to cut an attack on its own on devices and email, but not on on-premises directory accounts, because that needs the identity sensor on our domain controllers. That is the next step, and it is included in our licences."

**Cost and friction:** the licences are in Microsoft 365 E5. Defender for Identity requires installing and maintaining sensors on domain controllers, and unified RBAC needs a role inventory before switching each workload.

#### References

- [Configure automatic attack disruption](https://learn.microsoft.com/defender-xdr/configure-attack-disruption)
- [Automatic attack disruption in Microsoft Defender XDR](https://learn.microsoft.com/defender-xdr/automatic-attack-disruption)
- [Custom detection rules](https://learn.microsoft.com/defender-xdr/custom-detection-rules)
- [Exposure Management prerequisites](https://learn.microsoft.com/security-exposure-management/prerequisites)
