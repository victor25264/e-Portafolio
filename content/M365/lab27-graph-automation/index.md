---
title: "Microsoft Graph PowerShell: a security report that says \"unknown\""
date: 2026-11-24
tags: ["Microsoft Graph", "PowerShell", "Automation", "Least privilege", "MFA"]
author: ["Victor"]
description: "Building a weekly MFA, licence and privileged role report with Microsoft Graph PowerShell, least-privilege scopes, app-only authentication with a certificate and the bug that hid a Global Administrator."
summary: "A weekly MFA, licence and privileged role report with Graph PowerShell, least-privilege scopes, app-only auth and a bug that hid a Global Administrator."
cover:
    alt: "Graph Command Line Tools permissions"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Management at Contoso (a fictitious company) wants a weekly report with three facts: who has no MFA, which licences are paid for and used, and who holds privileged roles. Today someone builds it by hand. The goal was to automate it safely and retire an old script that used deprecated modules.

#### What I built

1. **Minimal connection and a negative test**: a `403 Forbidden` when trying to write with read-only scopes.
2. **Permission discovery** with `Find-MgGraphCommand`.
3. **An MFA report**, a **licence report** with SKU names, and a **privileged roles report** joining active and eligible PIM assignments.
4. **An app registration with a certificate** for unattended, app-only, read-only access.
5. **Clean-up** of the *Microsoft Graph Command Line Tools* enterprise app, from 18 delegated permissions (several with write access) down to 10 read-only ones.
6. **A check for legacy MSOnline and AzureAD module usage** in the sign-in logs.

![Graph Command Line Tools reduced to read-only permissions](cli-tools-read-only.png)

#### What broke and what I learned

**1. MFA status is not a property of the user object.** I was sure `Get-MgUser` returned it. It does not: it comes from a separate report, `userRegistrationDetails` (`Get-MgReportAuthenticationMethodUserRegistrationDetail`, permission `AuditLog.Read.All`).

**2. `[bool]$null` is `False`, and that hid a Global Administrator.** The first two versions of the roles report marked Global Administrator as not privileged. The `isPrivileged` property did not arrive from the v1.0 endpoint even when requested with `$select`, and the script silently turned the missing value into `False`. The fix was to read it from beta and, more importantly, to report **"Unknown"** when data is missing. A security report must never turn missing data into a reassuring answer.

**3. The recommendation started with the wrong risk.** The first version talked about "several users without MFA" and assumed, without data, that they were not signing in. The real finding was sharper: one user without MFA was eligible to activate Security Administrator. That is what management needs to hear first.

**4. The default CLI app is a hidden risk.** Every admin who runs `Connect-MgGraph` and accepts scopes adds them to the shared *Microsoft Graph Command Line Tools* app. Over time it accumulates write permissions that any admin session, or a stolen token, can use.

```powershell
# Read-only, app-only connection for the scheduled report
Connect-MgGraph -ClientId $appId -TenantId $tenantId -CertificateThumbprint $thumb
Get-MgReportAuthenticationMethodUserRegistrationDetail -All |
  Where-Object { -not $_.IsMfaRegistered } |
  Select-Object UserPrincipalName, IsAdmin, UserType
```

#### Security and business

| Control | Risk it reduces | What it saves the business |
| --- | --- | --- |
| Weekly app-only, read-only report | Privileged accounts without MFA that nobody sees | A stolen password ending in a security admin |
| Non-exportable key, an owner and a 6-month expiry | Certificate theft and orphaned credentials | A back door that can read the whole directory |
| CLI tools app reduced to read | Any admin or stolen token writing to apps, groups and devices | Uncontrolled mass changes |
| Hunting for legacy module usage | Tasks failing silently after retirement | Reports management believes exist but do not |

**How I would put it to management:** "This week's report shows a user who can activate the Security Administrator role without MFA: with that password, an attacker could register their own MFA and take control of our security settings. We fix it this week, at no licence cost."

**Cost and friction:** no new licences (Graph PowerShell and the app are free). About 15 minutes per user to register MFA, and a certificate rotation every six months.

#### References

- [Install the Microsoft Graph PowerShell SDK](https://learn.microsoft.com/powershell/microsoftgraph/installation)
- [Use app-only authentication with the Microsoft Graph PowerShell SDK](https://learn.microsoft.com/powershell/microsoftgraph/app-only)
- [Use Find-MgGraphCommand](https://learn.microsoft.com/powershell/microsoftgraph/find-mg-graph-command)
- [List userRegistrationDetails](https://learn.microsoft.com/graph/api/authenticationmethodsroot-list-userregistrationdetails)
