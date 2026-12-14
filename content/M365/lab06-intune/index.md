---
title: "Intune: identity, enrolment and the signal Conditional Access reads"
date: 2026-11-07
tags: ["Intune", "Endpoint management", "Compliance", "MAM", "Autopilot"]
author: ["Victor"]
description: "Enrolling a Windows VM in Intune, compliance policies, app deployment, app protection for personal phones and update rings, and the mental model I was missing."
summary: "Enrolling a Windows VM in Intune, compliance, apps, app protection and update rings, and the mental model I was missing."
cover:
    alt: "Compliance policy"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Contoso (a fictitious company) has corporate Windows laptops and personal phones. It wants only healthy devices to reach company data, and on personal phones the data must not leave the corporate apps.

#### What I built

1. **Automatic MDM enrolment** for a pilot group, and a Windows 11 VM joined to Entra ID.
2. **A compliance policy**: BitLocker, firewall, antivirus, a minimum OS version and the Defender for Endpoint machine risk score.
3. **A configuration profile** from the settings catalog to block USB storage, and a security baseline.
4. **App deployment**: Microsoft 365 Apps and a Win32 app packaged with `IntuneWinAppUtil`.
5. **App protection (MAM)** for iOS and Android without enrolling the phone.
6. **Windows Autopilot** and **update rings** for pilot and production.

![Compliance policy](compliance-policy.png)

#### What broke and what I learned

**1. I had the clicks but not the map.** Most of my early problems came from mixing up identity and enrolment:

1. **Identity (Entra ID).** A device can be *registered* (personal device, "add work account"), *Entra joined* (company device) or *hybrid joined* (on-premises AD plus Entra). Joining is not the same as being managed.
2. **Enrolment (MDM).** This is where Intune takes control: automatic enrolment, Autopilot, Company Portal or Group Policy for hybrid devices.
3. **What Intune sends.** Configuration (how the device should be), compliance (whether it is), apps and update rings.
4. **The signal.** The compliance result is written to the device object in Entra. That is what Conditional Access reads when it requires a compliant device.

Autopilot is not an identity type: it is how a new or reset device goes from the first boot screen to joined, enrolled and configured without IT touching it. MAM is a separate path that protects data inside apps on a personal phone without enrolling it.

**2. My first device was registered, not joined.** Using "add work account" left a registered record in Entra. After removing it and joining the VM, automatic enrolment brought it into Intune. The old record stayed behind as a ghost device with no OS version, the kind of clutter that confuses inventories and investigations.

**3. The default compliance setting is a real gap.** If devices with no compliance policy are marked *Compliant* by default, a device with no policy at all passes a Conditional Access rule that requires compliance. Changing it to *Not compliant* is cheap and closes the hole.

**4. A control on paper is not a control.** App protection that still allows sending data to all apps does not protect anything, and a USB block needs a negative test (plugging in a USB stick) before an auditor will accept it.

![Update ring](update-ring.png)

#### Security and business

| Control | Risk it reduces | What it saves the business |
| --- | --- | --- |
| Compliance + Conditional Access | Unpatched or unencrypted devices reaching company data | A lost laptop becoming a data breach |
| Default "no policy = not compliant" | Unmanaged devices passing as healthy | Closing a silent bypass |
| App protection on personal phones | Copying company data to personal apps | Accepting BYOD without managing personal devices |
| USB block | Exfiltration over physical media ([T1052](https://attack.mitre.org/techniques/T1052/)) | Data walking out on a USB stick |
| Update rings with a pilot | Patches that break devices, or patches that never arrive | Fewer outages and fewer exposed vulnerabilities |

**How I would put it to management:** "Today we cannot prove that the laptops that open our data are encrypted and up to date. With Intune compliance as a condition for access, an unhealthy device simply cannot reach company files."

**Cost and friction:** Intune licences, a pilot period, helpdesk time for devices that fail compliance at first, and a regular clean-up of inactive device records.

#### References

- [Device compliance policies in Intune](https://learn.microsoft.com/intune/intune-service/protect/device-compliance-get-started)
- [Add and assign Win32 apps](https://learn.microsoft.com/intune/intune-service/apps/apps-win32-add)
- [Windows Autopilot FAQ](https://learn.microsoft.com/autopilot/troubleshooting-faq)
