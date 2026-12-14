---
title: "SharePoint permissions: sharing is not restricting"
date: 2026-11-05
tags: ["SharePoint", "OneDrive", "Permissions", "External sharing", "Data protection"]
author: ["Victor"]
description: "Hub sites, permission inheritance, external sharing and versioning in SharePoint Online, and why my weakest lab taught me the most about permissions."
summary: "Hub sites, permission inheritance, external sharing and versioning in SharePoint Online, and why my weakest lab taught me the most about permissions."
cover:
    alt: "Active sites and hub"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Contoso (a fictitious company) wants an intranet hub, a Sales site that can work with external partners, a document library that only managers can open, version limits and a way to recover deleted files. This was my weakest lab, and that is exactly why it is worth writing about: permissions are where most real data leaks start.

#### What I built

1. **An Intranet communication site registered as a hub**, with the Sales site meant to be associated to it.
2. **External sharing** opened only on the Sales site.
3. **A version limit of 100**.
4. **An attempt** to restrict a library to managers and to restore a file from the second-stage recycle bin.

![Active sites with the Intranet hub](active-sites-hub.png)

#### What broke and what I learned

**1. Sharing adds permissions; it does not take any away.** To make a library managers-only, I shared it with one manager. The library still said it inherited permissions from its parent, so Members and Visitors kept seeing everything. The correct steps are:

1. Library settings > Permissions > **Stop inheriting permissions**.
2. Remove the site's Members and Visitors groups.
3. Grant *Edit* to a **group** of managers, not to one person.
4. Use **Check permissions** on a non-manager to confirm the result is *None*.

Permissions flow from site to library to folder to file, and each level inherits until you break inheritance.

**2. The tenant is the ceiling.** Sharing levels go from most to least open: *Anyone*, *New and existing guests*, *Existing guests only*, *Only people in your organisation*. A site can never be more open than the tenant. To make *Anyone* links impossible everywhere, lower the tenant setting rather than fixing sites one by one.

**3. Read the screen.** I set the version limit to 100, but the setting applied to **new** libraries. The existing *Documents* library kept the organisation value, and changing existing libraries requires PowerShell (`Set-SPOSite ... -ApplyToExistingDocumentLibraries`), which still does not trim versions that already exist.

**4. No evidence, no result.** The hub association was not saved and the recycle bin restore was never shown. The second-stage recycle bin is only for site collection admins, and the 93 days count from the original deletion.

#### Security and business

| Control | Risk it reduces | What it saves the business |
| --- | --- | --- |
| Broken inheritance with groups | Sensitive files visible to every site member | Salary or contract data exposed internally |
| Tenant-level sharing ceiling | Anonymous links forwarded outside the company | Data leaks through "Anyone" links |
| Version limits | Uncontrolled storage growth | Storage costs and slower recovery |

**How I would put it to management:** "Most of our file exposure does not come from hackers but from permissions that are wider than we think. Setting the sharing ceiling at tenant level and reviewing who can open sensitive libraries closes it without extra licences."

**Cost and friction:** time to map sensitive libraries and their owners, more access requests from people who lose visibility, and training site owners on groups instead of sharing with individuals.

#### References

- [Manage sharing settings for SharePoint and OneDrive](https://learn.microsoft.com/sharepoint/turn-external-sharing-on-or-off)
- [Document library version history limits](https://learn.microsoft.com/sharepoint/document-library-version-history-limits)
- [Planning your SharePoint hub sites](https://learn.microsoft.com/sharepoint/planning-hub-sites)
