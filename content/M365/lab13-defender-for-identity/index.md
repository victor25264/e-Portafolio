---
title: "Defender for Identity: seeing is not alerting"
date: 2026-12-10
tags: ["Defender for Identity", "Active Directory", "Threat Detection", "Recon", "KQL"]
author: ["Victor"]
description: "Deploying the Defender for Identity v3 sensor on a lab domain controller, and why the first reconnaissance produced events but no alert."
summary: "Deploying the Defender for Identity v3 sensor on a lab domain controller, and why the first reconnaissance produced events but no alert."
cover:
    alt: "Defender for Identity health issue"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Contoso (a fictitious company) has an on-premises Active Directory with a single domain controller. Any domain user can ask the directory who exists, who is an administrator and which accounts run services. Nothing was watching that. The goal was to deploy Microsoft Defender for Identity and find out what it actually sees. This lab is the defender's side of my earlier post on [Active Directory reconnaissance]({{< ref "/TDE/ActiveDirectoryEnumeration/index.md" >}}).

#### What I built

1. **Inventory before touching anything.** The DC ran Windows Server 2019 without updates since 2019 and was not onboarded to Defender for Endpoint.
2. **Requirements checked against Microsoft Learn.** The v3 sensor needs Windows Server 2019 or later, the September 2026 cumulative update or later, and runs on top of Defender for Endpoint. It uses the local system account, so the gMSA from older guides no longer applies.
3. **A Hyper-V checkpoint**, then updates, onboarding to Defender for Endpoint with the local script, and a check that the existing Wazuh agent and Defender Antivirus could coexist.
4. **Manual sensor activation**, with automatic activation left off so that nothing on a domain controller changes without a decision.
5. **Automatic Windows auditing**, which closed the two health issues the sensor reported.

![Health issue: Directory Services Object Auditing](health-issue-auditing.png)

#### What broke and what I learned

**1. Seeing is not alerting.** I ran domain reconnaissance with a standard user before configuring auditing: Domain Admins membership and accounts with a service principal name. There was no alert. But `IdentityQueryEvents` already had every LDAP query. The sensor saw the activity; it just did not raise an alert.

![LDAP queries in IdentityQueryEvents](identityqueryevents-ldap.png)

The reason is the learning period. Several Defender for Identity detections first profile what is normal. *Security principal reconnaissance (LDAP)*, for example, learns for 15 days per computer, and raises no alerts in the first 10 days after deployment. My sensor was two hours old. When I repeated the reconnaissance later, a different detection fired: *Possible SPN enumeration via ADWS*. Why it fired on the second run and not the first is something I could not confirm.

![Possible SPN enumeration via ADWS](alert-spn-enumeration.png)

| Alert | Learning period |
| --- | --- |
| Security principal reconnaissance (LDAP) | 15 days per computer |
| User and group membership reconnaissance (SAMR) | 4 weeks per domain controller |
| Network-mapping reconnaissance (DNS) | 8 days |
| Honeytoken authentication activity | None |

Before any security test, check these periods. Otherwise "it did not alert" turns into "the product does not work", and that conclusion is wrong.

**2. `auditpol` said everything was fine.** All the relevant subcategories were already on *Success and Failure*, yet two health issues were open. The sensor needs two pieces that `auditpol` does not show: audit entries on the **domain root object's SACL** (event 4662) and **NTLM auditing** (event 8004). Automatic auditing added both. One caveat for real environments: Learn warns that GPO settings can conflict with the local settings the sensor applies, so someone has to own auditing.

**3. A trap that nobody stepped on.** I tagged a dormant account as a honeytoken, an excellent low-noise detection because nobody should ever use it. My first tests used a slightly different account name, which does not exist, so there was nothing to detect. A later attempt with the right name produced no events at all. This test is still open: a honeytoken you have not proven is not a control yet.

#### Detection and hunting

- MITRE ATT&CK: [T1087.002 Account Discovery: Domain Account](https://attack.mitre.org/techniques/T1087/002/), the technique Learn maps to these reconnaissance alerts.
- Events needed: LDAP and DNS queries seen by the sensor, plus 4662 and 8004 for directory and NTLM context.
- Hunting query used:

```kql
IdentityQueryEvents
| where Timestamp > ago(2h)
| project Timestamp, ActionType, QueryType, QueryTarget, AccountName, DeviceName, DestinationDeviceName
| order by Timestamp desc
```

- Limitation: when the source machine is not domain joined, `DeviceName` comes back empty, so you lose the "from where".

#### Security and business

The reconnaissance found four accounts with a service principal name, one of them in Tier 0. Any domain user can request service tickets for those accounts and try to crack them offline (Kerberoasting). Learn's prevention advice is long passwords for those accounts or moving them to a group managed service account (gMSA).

**How I would put it to management:** "Today any employee account can list our service accounts and attack their passwords without anyone noticing. With the identity sensor we already pay for in E5 and managed service accounts, we see it and take away the prize."

**Cost and friction:** the sensor is included in Microsoft 365 E5. The real costs are a patched domain controller (a reboot in a change window), agreeing with infrastructure who owns auditing, testing the application behind each service account before changing it, and tuning exclusions for inventory tools that also query LDAP.

#### References

- [Defender for Identity deployment overview](https://learn.microsoft.com/defender-for-identity/deploy/deploy-defender-identity)
- [Deploy the sensor v3.x: before you activate](https://learn.microsoft.com/defender-for-identity/deploy/deploy-sensor-v3#before-you-activate)
- [Configure Windows event auditing](https://learn.microsoft.com/defender-for-identity/deploy/configure-windows-event-collection)
- [Defender for Identity classic alerts](https://learn.microsoft.com/defender-for-identity/alerts-mdi-classic)
- [Defender for Identity alerts in Defender format: discovery](https://learn.microsoft.com/defender-for-identity/alerts-xdr#discovery-alerts)
- [Best practices before offensive security testing](https://learn.microsoft.com/defender-for-identity/security-testing-best-practices#best-practices-checklist)
