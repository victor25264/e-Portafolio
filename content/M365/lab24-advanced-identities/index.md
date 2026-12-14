---
title: "Beyond users: apps, consent, partners and compliant networks"
date: 2026-11-19
tags: ["Entra ID", "Workload identities", "Consent phishing", "B2B", "Global Secure Access"]
author: ["Victor"]
description: "Workload identity inventory, user consent and admin approval, revoking OAuth grants, cross-tenant settings, compliant network and certificate-based authentication in Entra ID."
summary: "Workload identities, consent phishing defences, partner access, compliant network and certificate-based authentication in Entra ID."
cover:
    alt: "Admin approval required for an app"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Contoso (a fictitious company) already protects its people. This lab covered what is not a person and what comes from outside: apps with secrets, apps that employees consent to, B2B partners, and tokens that should only work from the company network.

#### What I built

1. **An inventory of workload identities**: service principals, their credentials and their owners.
2. **User consent limited** to verified publishers and selected permissions, with an **admin consent request workflow**.
3. **Revoking delegated permissions** from an app and measuring what still worked.
4. **Cross-tenant access settings** for a partner organisation.
5. **Global Secure Access (Microsoft traffic profile)** and a Conditional Access policy that requires a **compliant network**.
6. **Passkeys in Authenticator** and **certificate-based authentication** with a revocation list.

![Admin approval required before a user can consent](consent-approval-required.png)

#### What broke and what I learned

**1. Twelve apps, zero owners (and I predicted the opposite with full confidence).** None of the app registrations had an owner, not even the only one using certificates. A credential without an owner is never rotated, never reviewed, and nobody knows if it can be deleted.

**2. Cross-tenant synchronisation is not for partners.** I allowed a partner tenant to synchronise users and groups into mine. Learn describes cross-tenant synchronisation for tenants of the **same** organisation. For partners, access packages with an expiry date are the right tool. With that setting on, an admin of the partner tenant could create users in my directory.

**3. Compliant network is not compliant device, and it does not stop MFA fatigue.** The policy only checks whether traffic goes through the organisation's Global Secure Access. What it stops is the reuse of stolen tokens from outside that network.

**4. Revoking a permission is not instant.** After revoking a delegated permission, the app kept working for a while. Existing tokens live until they expire, which is why consent phishing survives a password change.

#### Security and business

| Control | Attack or risk it stops | What it saves the business |
| --- | --- | --- |
| Consent workflow with approval | Consent phishing: a malicious app with mail read and offline access | Mail theft that a password reset does not stop |
| Owner and credential rotation per app | Forgotten secrets in ownerless apps | An abandoned integration becoming a back door |
| Compliant network in Conditional Access | Reuse of stolen tokens (AiTM, malware) outside the company network | A stolen session working from the attacker's home |
| Tenant restrictions | Exfiltration to personal accounts or foreign tenants | Uploads to personal OneDrive from company devices |
| Certificate-based authentication with a revocation list | Lost or over-issued certificates | Retiring the credential of someone who leaves |

**How I would put it to management:** "Today any employee can give a third-party app access to their mailbox, and that access survives a password change. I propose that such apps go through approval and that every integration has a named owner."

**Cost and friction:** the Microsoft traffic profile of Global Secure Access comes with Entra ID P1/P2 but needs the client on every device; Internet and Private Access need Entra Suite. The consent workflow creates requests that someone must answer quickly.

#### References

- [Workload identities FAQ](https://learn.microsoft.com/entra/workload-id/workload-identities-faqs)
- [Review admin consent requests](https://learn.microsoft.com/entra/identity/enterprise-apps/review-admin-consent-requests)
- [Configure permission classifications](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-permission-classifications)
- [Refresh tokens in the Microsoft identity platform](https://learn.microsoft.com/entra/identity-platform/refresh-tokens)
- [Cross-tenant synchronisation overview](https://learn.microsoft.com/entra/identity/multi-tenant-organizations/cross-tenant-synchronization-overview)
