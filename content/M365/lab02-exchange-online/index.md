---
title: "Exchange Online: mailbox permissions, mail flow rules and email authentication"
date: 2026-11-12
tags: ["Exchange Online", "Mail flow", "SPF", "DKIM", "DMARC"]
author: ["Victor"]
description: "Shared mailboxes, delegation, mail flow rules, quarantine and SPF, DKIM and DMARC in Exchange Online, tested with Message Trace instead of just configured."
summary: "Shared mailboxes, delegation, mail flow rules, quarantine and email authentication in Exchange Online, tested with Message Trace."
cover:
    alt: "Mail flow rule for external senders"
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---

#### Scenario

Contoso (a fictitious company) needs a shared Finance mailbox, an assistant who sends on behalf of the CEO, a warning on email from outside the company and a block on executable attachments. The point of the lab was not only to configure these features but to **prove** each one works.

#### What I built

1. **A shared mailbox for Finance** with *Full Access* and *Send As* for the Finance group.
2. **Send on Behalf** for the CEO's assistant.
3. **A mail flow rule** that prefixes `[EXTERNO]` to the subject of mail from outside the organisation.
4. **A rule that blocks executable content**, using *has executable content*, which inspects the real file type, so a renamed `.exe` is still caught.
5. **Message Trace** to confirm the rules: the subject before the rule and the tagged subject after it.
6. **A quarantine test**: my own rule sent a keyword to quarantine, so I had real messages to release.

![Mail flow rule for external senders](transport-rule-external.png)

#### What broke and what I learned

**1. The three mailbox permissions are easy to mix up.**

| Permission | What it allows | What the recipient sees | Cmdlet |
| --- | --- | --- | --- |
| Full Access | Open and read the mailbox | Nothing (it does not send) | `Add-MailboxPermission` |
| Send As | Send as the mailbox | Only the mailbox | `Add-RecipientPermission` |
| Send on Behalf | Send on behalf of someone | "Assistant on behalf of CEO" | `Set-Mailbox -GrantSendOnBehalfTo` |

Two traps: **automapping does not work when Full Access is granted to a group**, so nobody sees the shared mailbox in Outlook automatically; and `Set-Mailbox -GrantSendOnBehalfTo user` **replaces** the delegate list. To add without removing others, use `@{Add="user"}`.

**2. Not every DNS record is TXT.** My SPF record was right and is a TXT record. DKIM uses **two CNAME records** (selector1 and selector2), and DMARC is a TXT record on the `_dmarc` subdomain. Without a custom domain I could not publish them, but the default `onmicrosoft.com` domain already signs with DKIM.

- **SPF** lists the servers allowed to send for your domain (`-all` rejects the rest, `~all` only marks it; at most 10 DNS lookups).
- **DKIM** signs each message with a private key; the public key is in DNS.
- **DMARC** requires the visible *From* domain to align with SPF or DKIM, and says what to do when it fails, moving from `p=none` to `quarantine` to `reject` as you read the reports.

**3. Small details reach customers.** The subject prefix repeats on every reply, and the block message I wrote would be read by external senders. Production rules need professional wording, and the native external tag in Outlook (`Set-ExternalInOutlook`) avoids touching the subject at all.

#### Security and business

| Control | Risk it reduces | What it saves the business |
| --- | --- | --- |
| External sender warning | Impersonation of internal staff by outside senders | Fewer payment fraud attempts that look internal |
| Block executable content | Malware delivered as attachments | Infected endpoints from a single email |
| SPF, DKIM and DMARC at `reject` | Spoofing of the company domain | Customers receiving fake invoices "from us" |

**How I would put it to management:** "Today anyone can send an email that looks like it comes from our domain. Publishing SPF, DKIM and DMARC and moving gradually to reject stops that, with no licence cost, only a few weeks of reading reports."

**Cost and friction:** DNS changes with the domain provider, a monitoring period with DMARC at `p=none` to find legitimate senders such as marketing tools, and a quarantine release process, because messages quarantined by a mail flow rule can only be released by an administrator.

#### References

- [Manage permissions for recipients in Exchange Online](https://learn.microsoft.com/exchange/recipients-in-exchange-online/manage-permissions-for-recipients)
- [Mail flow rules in Exchange Online](https://learn.microsoft.com/exchange/security-and-compliance/mail-flow-rules/mail-flow-rules)
- [Email authentication in Microsoft 365](https://learn.microsoft.com/defender-office-365/email-authentication-about)
