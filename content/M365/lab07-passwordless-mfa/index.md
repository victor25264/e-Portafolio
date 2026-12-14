---
title: "Passwordless and phishing-resistant MFA: not all passkeys are equal"
date: 2026-11-07
tags: ["Entra ID", "MFA", "Passkeys", "FIDO2", "Phishing"]
author: ["Victor"]
description: "Migrating to the authentication methods policy, number matching, passkeys, Temporary Access Pass and a phishing-resistant authentication strength in Microsoft Entra ID."
summary: "Migrating to the authentication methods policy, number matching, passkeys, Temporary Access Pass and a phishing-resistant authentication strength."
cover:
    alt: "Phishing-resistant authentication strength"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

An audit at Contoso (a fictitious company) requires phishing-resistant MFA for administrators and the removal of SMS for everyone. The work had to happen without leaving anyone unable to sign in.

#### What I built

1. **Migrated** from the legacy MFA and SSPR policies to the unified **authentication methods policy**.
2. **Microsoft Authenticator** with number matching, application name and geographic location in notifications.
3. **Passkeys (FIDO2)** enabled, and one registered on my admin account.
4. **A Temporary Access Pass (TAP)** for a new user to register their methods.
5. **A custom authentication strength, "phishing-resistant only"**: passkeys, Windows Hello for Business or platform credential, and multifactor certificate-based authentication.
6. **SMS and voice calls disabled**, and **self-service password reset** with two methods.

![Authenticator settings](authenticator-settings.png)

![Phishing-resistant authentication strength](phishing-resistant-strength.png)

#### What broke and what I learned

**1. Synced and device-bound passkeys are not the same.** My admin passkey lived in a password manager. It is phishing resistant, because it only signs for the real domain, but it is **synced** and does not support attestation.

| | Synced (password manager, iCloud, Google) | Device-bound (FIDO2 key, Authenticator) |
| --- | --- | --- |
| Where the key lives | Encrypted and copied to the provider's cloud | On one device; it never leaves it |
| Attestation | Not supported | Supported: Entra can verify make and model |
| Main risk | Losing the provider account | Losing the device |
| Microsoft's example use | General users | Administrators and executives, with attestation |

Passkey profiles in the FIDO2 policy decide which types are accepted, and with attestation enforced, for which groups.

**2. A TAP is only done when the user has registered something.** I created a one-hour, single-use TAP correctly, but there was no evidence the user signed in with it and registered a method. A single-use TAP cannot be reused: if the user registered nothing, they need a new one.

**3. Migration leaves per-user MFA behind.** The migration moves tenant-wide settings, but individual per-user MFA states stay as they were until you set them to *Disabled* yourself.

**4. Check before switching things off.** Before disabling SMS, the *User registration details* report shows who depends on it. Those users need another method first, or a TAP.

#### Security and business

| Control | Attack it stops | What it saves the business |
| --- | --- | --- |
| Number matching with app and location | MFA fatigue ([T1621](https://attack.mitre.org/techniques/T1621/)): approving prompts until someone says yes | Access through a distracted "approve" |
| Passkeys and a phishing-resistant strength | AiTM phishing ([T1557](https://attack.mitre.org/techniques/T1557/)) that steals the session cookie ([T1539](https://attack.mitre.org/techniques/T1539/)) | Stolen admin sessions, the door to the whole tenant |
| No SMS or voice | SMS interception and SIM swapping | Removes the weakest channel |

**How I would put it to management:** "Classic MFA can be bypassed by proxy phishing pages that steal the session after the user approves. Passkeys for administrators close that gap; it costs a short registration session per person and, ideally, hardware keys for the most privileged accounts."

**Cost and friction:** a registration campaign before removing SMS, TAPs for stragglers, hardware keys for admins if device-bound passkeys are required, and helpdesk time in the first weeks.

#### References

- [Manage authentication methods for Microsoft Entra ID](https://learn.microsoft.com/entra/identity/authentication/how-to-authentication-methods-manage)
- [Enable passkeys (FIDO2) in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/authentication/how-to-enable-passkey-fido2)
- [Configure Temporary Access Pass](https://learn.microsoft.com/entra/identity/authentication/howto-authentication-temporary-access-pass)
- [Conditional Access authentication strengths](https://learn.microsoft.com/entra/identity/authentication/concept-authentication-strengths)
