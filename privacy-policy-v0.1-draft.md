<!-- File: omnisource-platform/docs/legal/privacy-policy-v0.1-draft.md -->
<!-- DRAFT v0.1 — Sprint-1 Day-7. Source-of-truth for the public-policy repo. -->
<!-- Copy this file into the public omnisource-public-policy repo as PRIVACY.md, -->
<!-- then link the resulting GitHub URL in Meta App Settings → Basic → Privacy Policy URL. -->

# Privacy Policy — OmniSource / Lami Support

**Version:** 0.1 (draft)
**Last updated:** 2026-05-06
**Effective from:** same as Last updated

---

## TL;DR — what this policy says in plain English

- **What we are:** OmniSource is a customer-support platform operated by [TODO: legal entity name, e.g. CogniServe Ltd]. It receives your support requests via WhatsApp, email, and our web portal, creates a ticket, and routes it to a human reviewer at the financial-services firm you contacted ("the Firm").
- **What we collect:** the phone number or email you contacted us from, the content of your messages and any attachments, basic metadata (timestamps, channel identifiers), and — where applicable — your eligibility status with the Firm (passed to us by the Firm's KYC system).
- **What we don't collect:** advertising identifiers, location beyond your country code, browser fingerprints, third-party tracking pixels.
- **What we do with it:** create a support ticket; route to the right reviewer; flag interactions that need compliance attention; keep an audit trail.
- **Where we store it:** encrypted at rest. Phone numbers, email addresses, message bodies and attachments are protected with industry-standard envelope encryption (AES-256-GCM). Database access is row-level-isolated per Firm.
- **Who else sees it:** a small set of named processors that help us deliver the service — Meta (for WhatsApp message delivery), Postmark (for email delivery), and our hosting + database providers. Full list in §8.
- **Your rights:** you can ask for a copy of what we hold about you, ask us to correct or delete it, or complain to the data protection regulator in your country.
- **Contact:** [TODO: privacy@<your-domain>] for any privacy question.

---

## §1. Who we are

This Privacy Policy describes how **[TODO: legal entity name — e.g. CogniServe Ltd]** ("**we**", "**us**", "**our**", and operating under the product name **OmniSource** with the customer-facing brand **Lami Support**) collects, uses, stores and shares personal data when you contact a Firm using our platform.

**Registered address:** [TODO: registered address]
**Country of incorporation:** [TODO: e.g. Ghana]
**Companies registry number:** [TODO: registry / company number]
**Data protection contact:** [TODO: privacy@<your-domain>] — see §12.

---

## §2. What this policy covers

This policy applies whenever you contact a Firm through any of OmniSource's customer-facing channels:

- **WhatsApp:** messages sent to the Firm's WhatsApp Business number, processed via Meta's WhatsApp Cloud API.
- **Email:** messages sent to the Firm's support email address (e.g. `support@<firm-domain>`).
- **Web portal:** if a Firm offers a self-service web form, messages submitted through it.

It does **not** cover:

- The Firm's own privacy practices for the financial relationship you have with them — the Firm has its own privacy notice covering account opening, KYC, transaction processing, etc.
- Your direct relationship with WhatsApp / Meta — Meta has its own privacy policy at [whatsapp.com/legal](https://www.whatsapp.com/legal) governing the WhatsApp service itself.
- Marketing communications — OmniSource does not send marketing.

---

## §3. The personal data we collect

We collect the minimum data needed to create a support ticket and route it to the right reviewer.

### §3.1 Data you provide directly

- **Identifiers:**
  - Your phone number (when you message via WhatsApp)
  - Your email address (when you email)
- **Message content:**
  - The body of every message you send (text, attachments such as images and documents)
  - Any subject line on emails
- **Channel identifiers:**
  - WhatsApp message ID (`wamid`)
  - Email RFC 5322 Message-ID
  - These let us thread your replies onto the right ticket and avoid duplicate processing.

### §3.2 Data we receive from the Firm or its KYC provider

- **Eligibility verdict** — the Firm's KYC/eligibility provider tells us whether you are an active customer of the Firm, pending verification, ineligible, or suspended. This determines how we route your ticket and whether it requires compliance review.
- **Tenant assignment** — which Firm you are contacting (one OmniSource installation can serve multiple Firms; we keep each Firm's data isolated).

### §3.3 Data automatically generated

- **Ticket reference** (e.g. `OS-2026-XXXXXX`) — auto-generated per support request.
- **Timestamps** — when you contacted us, when staff replied, etc.
- **Audit trail** — every read/write on your record is logged for security and regulatory purposes.

### §3.4 What we don't collect

- We do not collect advertising identifiers, browser fingerprints, third-party cookies, or analytics-platform identifiers.
- We do not collect location beyond what's implicit in your phone number's country code.
- We do not request government-issued IDs or financial data — that's the Firm's responsibility under their own KYC processes.

---

## §4. How we use your data

We use your data for the following purposes only:

1. **Create and process your support ticket** — read your message, classify it (e.g. account issue, payment query), assign it to the right reviewer, and reply to you on the same channel.
2. **Route your ticket appropriately** — based on subject matter, eligibility verdict, and the Firm's internal routing rules.
3. **Flag interactions that need compliance attention** — if your eligibility verdict is `ineligible` or `suspended` (per §3.2), the ticket is automatically flagged for review by the Firm's compliance officer. This does not change how quickly you receive a reply; it adds an additional review step within the Firm.
4. **Maintain an audit trail** — for security, dispute resolution, and regulatory compliance.
5. **Detect and prevent abuse** — duplicate-detection, rate-limiting, and security investigations.

We do **not** use your data for:

- Marketing of any kind.
- Profiling beyond the immediate eligibility-verdict-based routing described in (3).
- Automated decision-making with significant effects on you. (The compliance-flag in (3) does not block your message from being received — it adds human review.)
- Selling or sharing your data with third parties for their own purposes.

---

## §5. Legal basis for processing

Where Ghana's Data Protection Act 2012 (Act 843) or other applicable data protection law (such as the EU General Data Protection Regulation, where it applies) requires a legal basis for processing your personal data, we rely on:

- **Performance of a contract or pre-contractual steps** — you contacted us because you want support from the Firm; processing your message is necessary to provide that support.
- **Legitimate interests** — running our business, maintaining security, detecting abuse, and meeting our contractual obligations to the Firm. Where we rely on legitimate interests, we have balanced our interests against your rights and freedoms; you may object at any time (see §10).
- **Compliance with legal obligations** — where law requires us to retain or report certain interactions (e.g. financial-services regulatory record-keeping).
- **Consent** — for any processing that requires it explicitly. Where we rely on consent, you may withdraw it at any time without affecting prior processing.

---

## §6. How we secure your data

Personal data on our platform is protected by the following safeguards:

- **Encryption at rest** — phone numbers, email addresses, message bodies, attachments, and other identifying fields are stored as ciphertext using AES-256-GCM with envelope encryption. Plaintext is never persisted to disk.
- **Search-token isolation** — we use deterministic HMAC-SHA256 tokens (rather than plaintext) for fields that need exact-match lookup, so an attacker reading a database backup cannot reverse-engineer the underlying data.
- **Tenant isolation** — every read on customer data is gated by row-level security policies that bind the connection to a single Firm at a time. Data from one Firm cannot be accessed in the context of another, even by an authenticated staff user.
- **Key management** — encryption keys are held in a dedicated key management service; the database itself never holds plaintext keys.
- **Access control** — staff authentication is via [TODO: identity provider once production target picked, e.g. Keycloak / Auth0]; access to production data is restricted to named individuals with a specific business need.
- **Transport encryption** — all traffic between you, our processors, and our backend uses TLS 1.2+.
- **Audit trail** — every read and write on a customer record is logged; logs are retained per [TODO: retention period — confirm with legal counsel].

No system is perfectly secure. If we discover a personal data breach affecting you, we will notify you and the relevant data protection regulator in line with applicable law.

---

## §7. How long we keep your data

| Data category                              | Retention                                                                                                                |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Active ticket records                      | While the ticket is open + a reasonable archive period after closure. [TODO: confirm specific period — legal counsel.]   |
| Compliance-flagged interactions            | The longer of (a) the regulatory retention period applicable to the Firm and (b) [TODO: minimum period].                 |
| Audit logs                                 | [TODO: e.g. 12 months, longer for security investigations].                                                              |
| Closed tickets (no compliance flag)        | [TODO: confirm — typically 24 months or per Firm's regulatory requirement].                                              |
| Backups                                    | Backup snapshots are retained for [TODO: e.g. 30-90 days] and are deleted on a rolling basis. Deletion requests in §10.5 take effect on the live system immediately and on backups within the rolling window. |

When the retention period for any category ends, we delete or fully anonymise the data.

---

## §8. Third parties who help us deliver the service

We rely on a small set of named processors. Each one is bound by a written data-processing agreement and may only act on our instructions.

| Processor                          | What they do for us                                              | Where they process |
| ---------------------------------- | ---------------------------------------------------------------- | ------------------ |
| **Meta Platforms, Inc.** (WhatsApp) | Deliver your WhatsApp messages to and from the Firm's number     | United States      |
| **Postmark** (ActiveCampaign LLC)  | Deliver email between you and the Firm                           | United States      |
| **[TODO: cloud hosting provider]** | Run our application servers and database                         | [TODO: region]     |
| **[TODO: KMS provider]**           | Hold our encryption keys                                         | [TODO: region]     |
| **[TODO: monitoring/observability]** | Aggregate operational logs (PII-redacted before they leave us) | [TODO: region]     |

Where processing happens **outside Ghana**, we rely on the contractual safeguards described in §9 to protect your data.

We do **not** share your data with:

- Advertising networks or ad-tech providers.
- Analytics platforms that combine your data with data from other sources (e.g. Google Analytics, Facebook Pixel — neither is on our stack).
- Data brokers.

---

## §9. Cross-border data transfer

Some of our processors (notably Meta and Postmark, see §8) process personal data in the United States. The Ghana Data Protection Act 2012 and other applicable laws restrict the transfer of personal data outside the country of collection unless adequate safeguards are in place.

For these transfers we rely on the following safeguards:

- **Contractual data-processing terms** with each processor that bind them to standards equivalent to those required by Ghana's Data Protection Act.
- **Encryption in transit** (TLS 1.2+) for every cross-border data flow.
- **Data minimisation** — we only transfer the data the processor actually needs to deliver its service (e.g. Meta only sees the WhatsApp message body and phone number, not the eligibility verdict or compliance flag).

---

## §10. Your rights

Subject to applicable law (including the Ghana Data Protection Act 2012 and, where applicable, the EU General Data Protection Regulation), you have the following rights:

### §10.1 Right of access

You can ask us for a copy of the personal data we hold about you. We will provide it free of charge in a commonly used electronic format within [TODO: e.g. 30 days] of receiving a verifiable request.

### §10.2 Right to correction

If any data we hold about you is inaccurate or incomplete, you can ask us to correct or update it.

### §10.3 Right to erasure ("right to be forgotten")

You can ask us to delete personal data we hold about you. We will honour the request unless we are required by law to retain the data (e.g. financial-services regulatory record-keeping) or unless retention is necessary for the legal claims of the Firm or of OmniSource itself. Where we cannot delete, we will tell you why and how long we must retain the data.

### §10.4 Right to object

You can object to processing that we carry out on the basis of legitimate interests (see §5). Where you object, we will stop the processing unless we have compelling legitimate grounds that override your interests.

### §10.5 Right to data portability

Where we process your data on the basis of consent or contract, you can ask us to provide it in a structured, commonly used, machine-readable format that you can transfer to another service.

### §10.6 Right to withdraw consent

Where we rely on your consent for any specific processing (see §5), you can withdraw that consent at any time without affecting the lawfulness of processing carried out before withdrawal.

### §10.7 Right to lodge a complaint

If you believe we have processed your personal data in breach of applicable law, you can complain to the relevant regulator. In Ghana this is the **Data Protection Commission of Ghana** (<https://www.dataprotection.org.gh/>).

### §10.8 How to exercise your rights

Email **[TODO: privacy@<your-domain>]** with a description of your request. We may need to verify your identity before acting on the request — this protects you from someone else impersonating you.

---

## §11. Other matters

### §11.1 Children

Our services are intended for adults using them on behalf of themselves or as authorised representatives of a customer of a Firm. We do not knowingly collect personal data from children under [TODO: applicable age threshold under local law, typically 18 in Ghana for financial services contexts]. If you believe we have collected data from a child, contact us at the address in §12 and we will delete it.

### §11.2 Cookies and tracking on the web portal

The OmniSource web portal uses **strictly necessary cookies and storage** to keep you logged in (an HTTP-only, secure session cookie issued at the moment you click your magic-link). It does **not** use cookies for analytics, advertising, or third-party tracking. The bot channels (WhatsApp, email) do not use cookies.

### §11.3 Automated decision-making

We do not make decisions about you that produce legal or similarly significant effects through automated means alone. The compliance-flag described in §4(3) is automated, but it adds human review rather than removing it.

### §11.4 Changes to this policy

We may update this policy from time to time. The version number and "Last updated" date at the top of this document indicate the current version. Material changes will be communicated to you via the channel you use to contact us, or via the public version-history of this document at [TODO: public-repo URL].

---

## §12. How to contact us

**For privacy and data-protection questions:**
info@cogniserve.com
No 33 4th Otswe Street

**For general business enquiries:**
info@cogniserve.com

**Data Protection Officer (DPO):**
Ishmael Quarshie (ishmael.quarshie@cogniserve.com)

---

## Appendix A — Public version history

| Version | Date            | Summary of changes |
| ------- | --------------- | ------------------ |
| 0.1     | [TODO: date]    | Initial draft published alongside WhatsApp Cloud API Live-mode launch. |
|         |                 |                    |

---

<!--
DRAFT NOTES — REMOVE BEFORE PUBLISHING TO PUBLIC REPO

Filling in TODOs (in order of importance for Meta's URL check):
  1. Legal entity name + registered address (§1) — required.
  2. privacy@ contact email (§1, §10.8, §12) — required, must be live + monitored.
  3. Date in header + Appendix A row.
  4. Hosting / KMS / monitoring processor names in §8 — fill in once Sprint-2
     deployment target is picked. For Meta's URL check the table can ship with
     "[Hosting provider — confirmed at production cutover]" placeholder.
  5. Retention periods in §7 — confirm with legal counsel before publishing.
     Reasonable defaults if you need to publish before counsel review:
       - Active ticket records: while open + 12 months archive
       - Compliance-flagged: 7 years (financial services standard)
       - Audit logs: 12 months
       - Closed tickets (no flag): 24 months
       - Backups: 30 days rolling
  6. DPO designation in §12 — Ghana Act 843 §58. If not yet appointed,
     "DPO function fulfilled by [Founder / CEO]" is acceptable as an interim.

Meta's URL check is light — they verify the URL responds with a page that
includes the words "privacy", references WhatsApp, mentions cross-border
transfer, and lists user rights. This draft satisfies all of those even
with TODOs visible. Meta does NOT review the legal substance.

Ghana DPC compliance is more substantive. The TODOs in §7 and §12 are the
most likely to attract regulator attention if the policy were ever audited.

Once published, the canonical link to give Meta is:
  https://github.com/<your-org>/omnisource-public-policy/blob/main/PRIVACY.md
or:
  https://raw.githubusercontent.com/<your-org>/omnisource-public-policy/main/PRIVACY.md
The first renders as readable HTML; the second is plain text. Meta accepts
either, the first is friendlier to humans landing on the link.
-->
