---
title: "Setting up the tenant: the break glass account comes first"
date: 2026-10-24
tags: ["Entra ID", "Licensing", "PowerShell", "Emergency access", "Identity"]
author: ["Victor"]
description: "Preparing a Microsoft 365 practice tenant: users, dynamic groups, group-based licensing, PowerShell modules and the emergency access account I got wrong."
summary: "Preparing a Microsoft 365 practice tenant: users, dynamic groups, group-based licensing and the emergency access account I got wrong."
cover:
    alt: "Dynamic membership rule"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Contoso (a fictitious company) has just hired me as its Microsoft 365 administrator. Before any security work, the tenant needs a clean base that every later lab will depend on: users in departments, groups that assign licences, an emergency access account and the PowerShell modules to automate it all.

#### What I built

1. **Ten users in three departments** (IT, Finance and Sales), with the *Department* attribute filled in.
2. **One dynamic security group per department**, with a rule such as `user.department -eq "IT"`. New hires land in the right group on their own.
3. **Licences assigned to the groups, not to each user.**
4. **An emergency access (break glass) account**: cloud-only, on the `onmicrosoft.com` domain, Global Administrator, no licence.
5. **PowerShell connections** to Microsoft Graph, Exchange Online and Teams, and a script to export users with their licences.

![Dynamic membership rule validation](dynamic-group-rule.png)

#### What broke and what I learned

**1. The break glass account was the weakest part.** I thought it should use "app-based MFA" and be excluded from Conditional Access. The exclusion is right, but an authenticator app ties the account to a phone, which is exactly what an emergency account must avoid. Microsoft recommends a phishing-resistant method that is different from the one normal admins use, such as a FIDO2 security key or certificate-based authentication, at least two emergency accounts, an exclusion through a dedicated group, and an alert every time the account signs in. One more detail I learned later: excluding an account from Conditional Access does not exempt it from Microsoft's mandatory MFA for the admin portals.

**2. Per-user MFA and Conditional Access do not mix.** Per-user MFA has three states (Disabled, Enabled, Enforced) and is applied at every sign-in, ignoring the exclusions in your policies. Current practice is to leave everyone on *Disabled* and require MFA through Conditional Access.

**3. Licence names matter.** The tenant had **Office 365 E5**, not **Microsoft 365 E5**. Microsoft 365 E5 adds Enterprise Mobility + Security E5 (Entra ID P2, Intune) and Windows Enterprise. That difference decided which later labs needed a trial.

**4. An export is not a report until it leaves the screen.** My first script listed licences as GUIDs on screen. A useful version translates SKU IDs into names, includes `UsageLocation` (a licence assignment fails without it) and writes a CSV:

```powershell
Connect-MgGraph -Scopes "User.Read.All","Organization.Read.All"
$skus = @{}
Get-MgSubscribedSku | ForEach-Object { $skus[$_.SkuId] = $_.SkuPartNumber }
Get-MgUser -All -Property DisplayName,UserPrincipalName,UsageLocation,AssignedLicenses |
  Select-Object DisplayName, UserPrincipalName, UsageLocation,
    @{n='Licenses'; e={ ($_.AssignedLicenses.SkuId | ForEach-Object { $skus[$_] }) -join ', ' }} |
  Export-Csv .\users_licenses.csv -NoTypeInformation -Encoding UTF8
```

#### Security and business

| Decision | Risk it reduces | What it saves the business |
| --- | --- | --- |
| Break glass with a phishing-resistant method, excluded by group and monitored | Being locked out of the tenant by a misconfigured policy | Hours or days without administration during an incident |
| Licences by dynamic group | Forgotten or leftover licences | Paying for leavers and delaying new hires |
| Scripted inventory | Not knowing who has what | Fast answers for audits and renewals |

**How I would put it to management:** "Before we harden anything, we need two emergency accounts that cannot be lost with a phone and that alert us when used. It costs two hardware keys and one hour, and it protects us from locking ourselves out of our own cloud."

**Cost and friction:** two FIDO2 keys stored in separate safe places, a test every 90 days, and an Entra ID P1 licence for users in dynamic groups in production.

#### References

- [Manage emergency access accounts in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/role-based-access-control/security-emergency-access)
- [Assign licences to a group in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/users/licensing-groups-assign)
- [Dynamic membership rules for groups](https://learn.microsoft.com/entra/identity/users/groups-dynamic-membership)
