---
title: "TDE: Active Directory Reconnaissance"
date: 2026-03-24
tags: ["recon", "threat detection", "Active Directory", "SharpHound", "Sigma"]
author: ["Victor"]
description: "Detection rules for SharpHound LDAP reconnaissance against Active Directory, organized by the Pyramid of Pain: from file hashes to behavior that survives a change of tool."
summary: "Detection rules for SharpHound LDAP reconnaissance against Active Directory, organized by the Pyramid of Pain: from file hashes to behavior that survives a change of tool."
cover:
    # image: "paper1.png"
    alt: "SharpHound reconnaissance against Active Directory"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---
---
#### Introduction

This is the first post in what I hope would be a group of posts on threat detection rules. I will use detection from repositories, from blogs or develop by myself and add some commentary on what are some limitations or consideration I have observed. This blog categorizes the detections based on the Pyramid of Pain. I will not go deep into the trivial category, as it is mostly hashes collected from blogs.

#### LDAP Reconnaissance against Active Directory

- Description: LDAP reconnaissance by common tools like BloodHound (SharpHound), PowerShell or LOLBins
- Reason: During initial compromise attackers try to gather data from active directory to exploit misconfigurations and vulnerabilities. Detecting this can stop attackers at initial states of the attack before disruption to business
- Exceptions: Avoid triggering on legitimate LDAP requests from Active Directory integrations
- Scope: Active directory server events and computer and server process events


###### MITRE ATT&CK 
- T1087.002 - Account Discovery: Domain Account
- T1069.001 - Permission Groups Discovery: Local Groups
- T1069.002 - Permission Groups Discovery: Domain Groups

##### Trivial Detections
- sharphound is a tool used to collect information about active directory

```yaml
title: SharpHound Detection by Hash
description: Detects hashes of zip and executable of SharpHound
references:
    - https://github.com/SpecterOps/SharpHound/releases
author: Victor Peña
status: deprecated
date: 2026-04-08
logsource:
    category: process_creation
    product: windows
detection:
    selection:
        Hashes|contains:
            - 2c96ba6464d6b235d7d349f9e2cf9889a64831d3
            - 35edba76d0d8790ae785ea5e7933a3184589f6d7
    condition: selection
level: critical
```

###### Events Needed
- process creation with hash (sysmon or EDR for complete coverage)

![Process event SharpHound](./SH-Process.png)


###### Limitations

- This type of rule detects the binary and zip of the 2.10.0 version of SharpHound. If the file were to change just one byte the rule would not work. 
 
##### Easy Detections

- Sharphound needs to connect and extract the data from the ldap server. This behavior can be detected via the number of connections, events and bytes.

![Increase of ldap events on DC](./SH-LDAPRequests.png)

![Increase of connections by ports to DC](./SH-connectionsPorts.png)

```yaml
title: LDAP Connection to a Domain Controller
name: ldap_connection_to_dc
description: Base rule. A network connection to an LDAP or Global Catalog port
references:
    - https://github.com/SpecterOps/SharpHound/releases
author: Victor Peña
status: experimental
date: 2026-04-08
logsource:
    category: network_connection
    product: windows
detection:
    selection:
        DestinationPort:
            - 389  # LDAP
            - 636  # LDAPS
            - 3268 # Global Catalog
            - 3269 # Global Catalog SSL
    condition: selection
level: informational
---
title: Spike in LDAP Connections From One Host
description: Detects LDAP recon based on the number of connections from a single source in one minute
author: Victor Peña
status: experimental
date: 2026-04-08
correlation:
    type: event_count
    rules:
        - ldap_connection_to_dc
    group-by:
        - SourceIp
    timespan: 1m
    condition:
        gte: 100
falsepositives:
    - Domain Controllers synchronizing data
    - Vulnerability scanners
    - Busy application servers (e.g., mail gateways, VPNs, or web portals)
level: high
```

###### Events Needed
- Firewall or connectivity events (Sysmon event 3 or EDR network events)
- LDAP diagnostic events 1644

###### Limitations
- In my lab SharpHound produced about 110 connections every 30 seconds from the workstation, on ports 389, 636, 3268 and 3269.
- In a normal environment these rules are almost unusable because of the different applications that use LDAP to authenticate users. There is a need to add the necessary exceptions in order to ensure it will capture only suspicious or malicious events.
- The old `count() by` pipe is expressed today as a Sigma correlation rule (`event_count`). Correlations are still new and only some backends can convert them, so check your SIEM before relying on it.

##### Simple Detections

- Before SharpHound can query each computer, it has to resolve its name. From the workstation that ran it, DNS queries jumped to more than 200 per minute, twice, matching the two collection runs.
- At this level of the pyramid a domain name is usually an indicator to block. Here every name is a legitimate internal host, so the useful signal is not *which* name but *how many* names one process resolves in a short time.

![DNS queries from the workstation](./SH-DNSQueries.png)

```yaml
title: Internal DNS Query
name: internal_dns_query
description: Base rule. A process resolves a name in the internal Active Directory domain
author: Victor Peña
status: experimental
date: 2026-04-08
logsource:
    category: dns_query
    product: windows
detection:
    selection:
        QueryName|endswith: '.core.local'  # replace with your AD domain
    condition: selection
level: informational
---
title: Burst of Internal DNS Queries From One Process
description: Detects a single process resolving many internal host names in one minute, as SharpHound does before querying computers
author: Victor Peña
status: experimental
date: 2026-04-08
correlation:
    type: event_count
    rules:
        - internal_dns_query
    group-by:
        - Computer
        - Image
    timespan: 1m
    condition:
        gte: 150
falsepositives:
    - Inventory, backup and vulnerability scanning agents
    - Administrators running scripts against many computers
level: medium
```

###### Events Needed
- DNS query events with the requesting process (Sysmon event 22 or EDR DNS events) on workstations and servers.

###### Limitations
- The threshold depends on the size of the domain. In a small domain a full collection can stay under it.
- An attacker can slow the collection down, so the queries spread over time and never reach the threshold.
- DNS events from endpoints are high volume. Collecting them only to feed this rule can cost more than the rule is worth.

##### Annoying Detections

- SharpHound leaves artifacts on disk. By default it writes one JSON file per object type and packs them into a zip, all with the same timestamp prefix, in the folder it runs from. In my lab it created `20260308164805_computers.json`, `_containers.json`, `_domains.json`, `_gpos.json`, `_groups.json`, `_ous.json`, `_users.json` and `20260308164805_BloodHound.zip` in the Downloads folder of the user. It also wrote a file with a long base64-like name four times (probably its cache file, to be verified).

![Files created by SharpHound](./SH-CreatedFiles.png)

```yaml
title: SharpHound Output Files Created
description: Detects the default output files of the SharpHound collector
references:
    - https://github.com/SpecterOps/SharpHound/releases
    - https://attack.mitre.org/software/S0521/
author: Victor Peña
status: experimental
date: 2026-04-08
logsource:
    category: file_event
    product: windows
detection:
    selection_zip:
        TargetFilename|endswith: '_BloodHound.zip'
    selection_json:
        TargetFilename|endswith:
            - '_computers.json'
            - '_containers.json'
            - '_domains.json'
            - '_gpos.json'
            - '_groups.json'
            - '_ous.json'
            - '_users.json'
    condition: selection_zip or selection_json
falsepositives:
    - Red team or authorized BloodHound assessments
    - Other software that writes files with the same suffixes (check the JSON selection alone before enabling it)
level: high
```

###### Events Needed
- File creation events (Sysmon event 11 or EDR file events) on workstations and servers.

###### Limitations
- These are the default names. If the operator changes the output names, writes to memory or deletes and exfiltrates the files quickly, nothing matches.
- The JSON suffixes are generic. Matching them alone can produce noise, so the zip name is the stronger half of the rule.
- It fires after the collection has finished: the data is already in the attacker's hands.

##### Challenging Detections

- The tool shows itself in the way it asks. With LDAP diagnostic logging turned on, the domain controller records each search in event 1644: client IP, starting node, filter, scope, the attributes requested and the user.
- One of SharpHound's searches asked for a subtree from the domain root (`DC=core,DC=local`) with the filter `(objectClass=domain)` and a very long list of attributes, including `ms-Mcs-AdmPwdExpirationTime`, `msDS-AllowedToDelegateTo`, `msDS-AllowedToActOnBehalfOfOtherIdentity`, `servicePrincipalName`, `sIDHistory`, `adminCount` and `trustAttributes`. The user was `CORE\BADDY`, from the same workstation IP.

![SharpHound LDAP search in event 1644](./SH-LDAPQuery2.png)

- Not every search from that IP is suspicious. The same client also asked for `gPLink` and `gPOptions` on its site object, as the computer account `CORE\DESKTOP-V2LSTV3$`. That is normal Group Policy processing, and it is why filtering only by source IP does not work.

![Normal Group Policy search from the same client](./SH-LDAPQuery1.png)

```yaml
title: SharpHound-like LDAP Search in Directory Service Event 1644
description: Detects an LDAP search that requests the set of attributes SharpHound uses to map delegation, LAPS and privileged accounts
references:
    - https://learn.microsoft.com/troubleshoot/windows-server/active-directory/configure-ad-and-lds-event-logging
author: Victor Peña
status: experimental
date: 2026-04-08
logsource:
    product: windows
    service: directory-service  # custom: the Sigma taxonomy has no Directory Service log, map it in your pipeline
detection:
    selection:
        EventID: 1644
        Message|contains|all:  # in my Wazuh lab the field is data.win.system.message
            - 'ms-Mcs-AdmPwdExpirationTime'
            - 'msDS-AllowedToDelegateTo'
            - 'msDS-AllowedToActOnBehalfOfOtherIdentity'
            - 'servicePrincipalName'
            - 'sIDHistory'
    condition: selection
falsepositives:
    - Identity security and AD assessment tools that read the same attributes
level: high
```

###### Events Needed
- Event 1644 in the Directory Service log of every domain controller. It is not logged by default: set `15 Field Engineering` to 5 under `HKLM\SYSTEM\CurrentControlSet\Services\NTDS\Diagnostics`. By default only expensive, inefficient or slow searches are logged; to see every search, lower the thresholds under `NTDS\Parameters` (`Expensive Search Results Threshold`, `Inefficient Search Results Threshold`, `Search Time Threshold (msecs)`).

###### Limitations
- Verbose 1644 logging is a troubleshooting setting. Microsoft recommends setting Field Engineering back to 0 when you are not collecting, because it logs many other events too. Keeping it on permanently in production has a real cost in log volume.
- The attribute list belongs to this version of SharpHound. Another collector, or the same tool asking for fewer attributes, will not match.
- A tool that queries through Active Directory Web Services (ADWS, port 9389) instead of plain LDAP may not be visible the same way (to be verified).

##### Tough Detections

- At the top of the pyramid is the behavior itself: one account asking many computers who is in their local groups, whatever the tool. SharpHound does it to find where each user is a local administrator. In my lab the same local groups were enumerated again and again: Administrators, Backup Operators, Remote Desktop Users, Remote Management Users and others.

![Local groups enumerated during the collection](./SH-EnumeratedGroups.png)

```yaml
title: Local Group Membership Enumerated
name: local_group_enumeration
description: Base rule. A process enumerates the members of a security-enabled local group
references:
    - https://learn.microsoft.com/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4799
author: Victor Peña
status: experimental
date: 2026-04-08
logsource:
    product: windows
    service: security
detection:
    selection:
        EventID: 4799
    condition: selection
level: informational
---
title: One Account Enumerating Local Groups Across Many Computers
description: Detects local group enumeration at scale, the behavior behind SharpHound and similar collectors
author: Victor Peña
status: experimental
date: 2026-04-08
correlation:
    type: event_count
    rules:
        - local_group_enumeration
    group-by:
        - SubjectUserName
    timespan: 5m
    condition:
        gte: 20
falsepositives:
    - Inventory and privileged access management tools
    - Administrators auditing local administrators
level: high
```

###### Events Needed
- Event 4799, *A security-enabled local group membership was enumerated*, from the **Audit Security Group Management** subcategory. It is logged on the computer whose group is enumerated (Windows 10 and Windows Server 2016 or later), so it has to be collected from every workstation and server, not only from the domain controllers.

###### Limitations
- It is the most durable detection, but also the most expensive one: audit policy on every endpoint, central collection and a baseline of who normally does this.
- Microsoft notes that 4799 is not generated when members are enumerated with the Active Directory Users and Computers snap-in, and recommends treating it as an informational event. On its own it means nothing; the volume across many computers is the signal.
- A patient attacker can spread the enumeration over hours and stay under the threshold, so tune the time window to your environment.

##### Summary

| Level | What it detects | Events needed | How easy it is to evade |
| --- | --- | --- | --- |
| Trivial | SharpHound hash | Process creation with hashes | Change one byte |
| Easy | Spike of LDAP connections | Network connections, 1644 | Slow down the collection |
| Simple | Burst of internal DNS queries | DNS queries with process | Slow down, small domain |
| Annoying | SharpHound output files | File creation | Rename or keep in memory |
| Challenging | SharpHound attribute set | 1644 with verbose logging | Use another collector |
| Tough | Local group enumeration at scale | 4799 on every endpoint | Spread over time |

##### References

- [The Pyramid of Pain (David Bianco)](https://detect-respond.blogspot.com/2013/03/the-pyramid-of-pain.html)
- [BloodHound, MITRE ATT&CK S0521](https://attack.mitre.org/software/S0521/)
- [Sigma correlation rules](https://sigmahq.io/docs/meta/correlations.html)
- [Sigma log sources](https://sigmahq.io/docs/basics/log-sources.html)
- [Configure Active Directory diagnostic event logging (event 1644)](https://learn.microsoft.com/troubleshoot/windows-server/active-directory/configure-ad-and-lds-event-logging)
- [Analyze LDAP query performance with Event1644Reader.ps1](https://learn.microsoft.com/troubleshoot/windows-server/active-directory/event1644reader-analyze-ldap-query-performance)
- [Event 4799: a security-enabled local group membership was enumerated](https://learn.microsoft.com/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4799)
