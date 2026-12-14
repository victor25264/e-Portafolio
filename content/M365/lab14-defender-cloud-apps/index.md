---
title: "Defender for Cloud Apps: shadow IT, OAuth apps and session control"
date: 2026-12-21
tags: ["Defender for Cloud Apps", "CASB", "Shadow IT", "OAuth", "Session control"]
author: ["Victor"]
description: "Cloud Discovery through Defender for Endpoint, blocking an unsanctioned app, the Microsoft 365 connector, OAuth app review, a session policy that blocks downloads on unmanaged devices and a mass download alert."
summary: "Blocking an unsanctioned app, OAuth app review, blocking downloads on unmanaged devices and a mass download alert."
cover:
    alt: "Mass download incident"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Management at Contoso (a fictitious company) believes employees are uploading data to unapproved services. The lab tested each Defender for Cloud Apps control for real: block an app, remove a permission, detect a mass download and block downloads on a personal device.

#### What I built

1. **Cloud Discovery** through the Defender for Endpoint integration, and an app marked **Unsanctioned**, blocked on the device.
2. **The Microsoft 365 app connector**, with file monitoring.
3. **OAuth app review**: a mail-reading app with high permissions, and revoking its access.
4. **A session policy** (Conditional Access app control) that blocks downloads from unmanaged devices.
5. **An activity policy** for mass downloads.

![Mass download alert inside a multi-stage incident](mass-download-incident.png)

#### What broke and what I learned

**1. My consent test granted the permission to the whole company.** I accepted a mail-reading permission as an administrator, and admin consent applies to everyone. I removed it later and confirmed with a `403`, but the right test was with a regular user, and Entra's consent settings stopped that user, which is the control working.

**2. The log does show which file.** I wrote that the activity log shows the user and the app but not the file. My own evidence showed the file path. Cloud Discovery tells you **how much**; the app connector tells you **which file**.

**3. The download block does not cover everything.** The Conditional Access rule behind the session policy only applies to the **browser**. Desktop apps such as the OneDrive sync client are outside that rule, so it does not "guarantee" that nobody outside can download.

**4. Alerts get correlated.** The mass download alert joined custom indicator alerts from the same user and device in one multi-stage incident, which is what an analyst would want to see first.

#### Security and business

| Control | Attack or risk it stops | What it saves the business |
| --- | --- | --- |
| Unsanctioned app blocked on devices | Uploading data to an unapproved service | Customer data outside our control |
| OAuth app review | A fake app asking to read email | Mail theft without stealing any password |
| Download block on unmanaged devices | Copying files to a personal computer | Data on a lost or infected PC |
| Mass download alert | A stolen account downloading many files | Learning about a leak too late |

**How I would put it to management:** "Let people work from personal devices, but without downloading files, and let us review which apps can read our email. We start with a small group and measure the impact before extending it."

**Cost and friction:** Defender for Cloud Apps and Entra ID P1 are included in Microsoft 365 E5. Users see a notice when signing in through the session proxy and will ask for help if their device stops being compliant. Admins must review app consent requests.

#### References

- [Session policies](https://learn.microsoft.com/defender-cloud-apps/session-policy-aad)
- [Block downloads on unmanaged devices](https://learn.microsoft.com/defender-cloud-apps/use-case-proxy-block-session-aad)
- [Govern discovered apps with Defender for Endpoint](https://learn.microsoft.com/defender-cloud-apps/mde-govern)
