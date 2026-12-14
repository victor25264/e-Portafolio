---
title: "Admin roles and administrative units: least privilege in practice"
date: 2026-10-27
tags: ["Entra ID", "RBAC", "Least privilege", "Administrative units"]
author: ["Victor"]
description: "Delegating helpdesk work in Microsoft 365 with scoped roles and administrative units, and the empty administrative unit that delegated nothing."
summary: "Delegating helpdesk work with scoped roles and administrative units, and the empty administrative unit that delegated nothing."
cover:
    alt: "Administrative unit"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

At Contoso (a fictitious company) too many people ask the Global Administrator to reset passwords. The goal was to delegate that work without handing out more power than needed: a helpdesk role for the IT team, and a Sales helpdesk who can only manage Sales users.

#### What I built

1. **Helpdesk Administrator** for an IT user, scoped to the whole directory.
2. **An administrative unit (AU) for Sales**, with a Sales user as Helpdesk Administrator **only within that unit**.
3. **Service health and Message center** notifications for the admin team.
4. **Usage reports** with real user names visible for internal analysis.

![Administrative unit with a scoped Helpdesk Administrator](administrative-unit.png)

#### What broke and what I learned

**1. An empty administrative unit delegates nothing.** I created the unit and assigned the scoped role, but never added members. A Helpdesk Administrator scoped to an empty unit can manage nobody. Two details matter here: adding a **group** to an AU brings the group, not its members, and an AU can use a **dynamic membership rule** (for example `user.department -eq "Sales"`) so new salespeople are included automatically.

**2. Two different "service health" pages.** My first screenshot was **Azure Service Health**, which watches Azure resources such as virtual machines and regions. The Microsoft 365 one is **Service health** in the Microsoft 365 admin center, which watches Exchange, Teams and SharePoint. They live in different portals, and email alerts for Microsoft 365 are configured separately from Message center preferences.

**3. Permanent roles are the old way.** With Entra ID P2 available, the better practice is to make roles **eligible** in Privileged Identity Management: the role gives no permissions until the person activates it, with MFA, a justification and a time limit.

| Role scope | Example |
| --- | --- |
| Whole directory | Helpdesk Administrator for IT |
| Administrative unit | Helpdesk Administrator only for Sales users |
| Single resource | An administrator for one application |

Helpdesk Administrator can reset passwords for users without roles and for some low-level roles, never for a Global Administrator, so it cannot be used to escalate privileges.

#### Security and business

| Decision | Risk it reduces | What it saves the business |
| --- | --- | --- |
| Scoped roles instead of Global Admin | A compromised helpdesk account taking over the tenant | Limits the blast radius of one stolen account |
| Administrative units by department | Local admins touching users outside their area | Delegation without trusting everyone with everything |
| PIM eligible roles | Standing privileges that attackers can use at any time | Admin power only for the hours it is needed |

**How I would put it to management:** "Today a few people hold full control of our cloud all the time. With scoped and time-limited roles, the helpdesk can do its job and a stolen account cannot take over the company."

**Cost and friction:** PIM requires Entra ID P2 for the users who activate roles. Admins spend a minute activating a role before privileged work, and someone has to review assignments regularly.

#### References

- [Administrative units in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/role-based-access-control/administrative-units)
- [Microsoft Entra built-in roles](https://learn.microsoft.com/entra/identity/role-based-access-control/permissions-reference)
- [What is Privileged Identity Management?](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-configure)
