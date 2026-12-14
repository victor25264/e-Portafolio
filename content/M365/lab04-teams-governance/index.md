---
title: "Teams governance: who creates teams and who can talk to us"
date: 2026-11-10
tags: ["Microsoft Teams", "Governance", "External access", "Guests", "Social engineering"]
author: ["Victor"]
description: "Restricting team creation, private and shared channels, guest versus external access, meeting policies and group expiration in Microsoft Teams."
summary: "Restricting team creation, guest versus external access, meeting policies and group expiration in Microsoft Teams."
cover:
    alt: "Teams external access"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Contoso (a fictitious company) wants to control who creates teams, work with one partner domain and stop Finance meetings from being recorded. Behind the request there is a real threat: attackers who message employees over Teams from another tenant, posing as IT support.

#### What I built

1. **Restricted team creation** to a "creators" group using the directory setting for Microsoft 365 groups, through PowerShell.
2. **External access** limited to a single partner domain.
3. **A meeting policy** without recording, assigned to Finance by group.
4. **A blocked third-party app** in the app permission policy.
5. **A 180-day expiration policy** for Microsoft 365 groups.

![External access limited to one domain](external-access-domains.png)

#### What broke and what I learned

**1. A private team is not a private channel.** I created a public and a private team; the task asked for a private and a shared **channel** inside one team. Channel type controls who sees a conversation inside the team; team privacy controls who can join the team.

**2. A Teams policy does not control who creates teams.** The policy I assigned governs channels and discovery. Team creation is controlled by the Microsoft 365 group creation setting in Entra (`Group.Unified`), because every team is backed by a group.

**3. External access is not guest access.**

| | External access (federation) | Guest access |
| --- | --- | --- |
| What it is | Chat and calls with users in another tenant | A guest account inside your tenant |
| What they get | Messages, calls, presence | Teams, channels, files |
| Where it is controlled | Teams admin center, allowed domains | Teams guest settings and Entra external collaboration |

I configured external access correctly but never set up guest access or the domain allow list in Entra.

**4. Proof matters.** The lab had few negative tests: a user outside the creators group trying to create a team, and a user inside it succeeding.

![Group expiration policy](group-expiration.png)

#### Security and business

Microsoft Threat Intelligence has described attackers who write over Teams from another tenant pretending to be IT support, ask for remote control with Quick Assist and install an implant ([T1566.003](https://attack.mitre.org/techniques/T1566/003/), spearphishing via service). One of the recommended mitigations is restricting Teams external access to trusted domains only, which is exactly what this lab configured.

| Control | Risk it reduces | What it saves the business |
| --- | --- | --- |
| External access to trusted domains | Fake IT support from foreign tenants | Ransomware that starts with a chat message |
| Controlled team creation and expiration | Sprawl of ownerless teams with forgotten files and guests | Data nobody governs and nobody can find |
| No recording for Finance | Sensitive meetings saved as files | Recordings shared or leaked outside the team |

**How I would put it to management:** "Let us limit external Teams chat to approved partners and team creation to trained people, with automatic expiration for teams nobody uses. It reduces fake support scams and the clutter that hides sensitive data."

**Cost and friction:** Entra ID P1 for group creation restrictions, requests for new teams that someone must handle, and new partners waiting to be added to the allow list.

#### References

- [Manage who can create Microsoft 365 Groups](https://learn.microsoft.com/microsoft-365/solutions/manage-creation-of-groups)
- [Manage external meetings and chat with people outside your organisation](https://learn.microsoft.com/microsoftteams/trusted-organizations-external-meetings-chat)
- [Microsoft 365 group expiration policy](https://learn.microsoft.com/entra/identity/users/groups-lifecycle)
