---
title: "Power Platform: when your own DLP policy breaks your flow"
date: 2026-11-12
tags: ["Power Platform", "Power Automate", "DLP", "Governance", "Low-code"]
author: ["Victor"]
description: "A leave request app with Power Apps and Power Automate, and a Power Platform data policy that would have suspended the very flow it was meant to protect."
summary: "A leave request app with Power Apps and Power Automate, and a data policy that would have suspended the very flow it was meant to protect."
cover:
    alt: "Power Platform data policy connectors"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

HR at Contoso (a fictitious company) wants a leave request app with manager approval. Low-code tools make that easy, and they also make it easy for any employee to build a flow that copies company files to a personal account. The lab covered both sides: building the app and governing the platform.

#### What I built

1. **A SharePoint list** for leave requests.
2. **A Power App** generated from the list.
3. **A Power Automate flow** that sends an approval to the employee's manager (looked up in Entra) and updates the request status. The flow worked end to end: the manager received the approval in Teams and the status changed to *Approved*.
4. **A data policy (DLP)** in the Power Platform admin center to separate business connectors from non-business ones.

![Power Platform data policy connectors](dlp-connectors.png)

#### What broke and what I learned

**1. My DLP policy would have suspended my own flow.** The policy put SharePoint and OneDrive in the *Business* group and left everything else as *Non-business*, including Approvals and Office 365 Users. The leave flow uses SharePoint together with Approvals and Office 365 Users, which is exactly the mix of groups the policy forbids. A data policy that is designed without an inventory switches off processes that already work.

**2. The policy blocked nothing.** The *Blocked* group was empty. The useful version moves every connector the business relies on into *Business* and blocks consumer services such as personal storage or social networks.

**3. Licensing is part of the design.** Office 365 E5 does not include premium connectors. HTTP, for example, is premium, and an app that uses it needs a per-app or per-user licence.

**4. Orphan flows.** When the owner leaves, a flow is not deleted, but it can start failing. Co-owners should be assigned from the start.

#### Security and business

| Control | Risk it reduces | What it saves the business |
| --- | --- | --- |
| Data policy separating business and consumer connectors | Exfiltration with an authorised tool | Customer data copied to personal accounts by a flow |
| Blocking unneeded connectors | Shadow integrations nobody reviewed | Unknown data paths out of the company |
| Co-owners on business flows | A key process dying when someone leaves | Broken approvals and lost requests |

**How I would put it to management:** "Let us enable rules that stop automations from mixing company data with personal services, after inventorying the ones that already exist. We close a data leak path without breaking the processes that work today."

**Cost and friction:** time to inventory connectors and flows, exception requests from teams, and extra licences for anyone who genuinely needs premium connectors.

#### References

- [Impact of data policies on apps and flows](https://learn.microsoft.com/power-platform/admin/dlp-impact-policies-apps-flows)
- [Manage orphan flows when the owner leaves](https://learn.microsoft.com/troubleshoot/power-platform/power-automate/flow-management/manage-orphan-flow-when-owner-leaves-org)
- [License designation for canvas apps](https://learn.microsoft.com/power-apps/maker/canvas-apps/license-designation)
