# Investigation 001 – Suspicious Email from External Domain

## 1. Investigation Status

**Status:** In Progress

**Environment:** TryHackMe SOC Level 1 – Alert Triage

## 2. Alert Information

| Field | Details |
|---|---|
| Alert Name | Suspicious email from external domain |
| Alert ID | 1000 |
| Severity | Low |
| Alert Classification | Suspected Phishing |
| Detection Source | Email |
| Date | 24 December 2026 |
| Detection Time | 14:32 |
| Email Timestamp | 24 December 2026, 14:30:29.680 |
| Email Direction | Inbound |
| Sender | eileen@trendymillineryco.me |
| Sender Domain | trendymillineryco.me |
| Recipient | support@tryhatme.com |
| Subject | Inheritance Alert: Unknown Billionaire Relative Left You Their Hat Fortunes |
| Attachment | None identified in the original alert |

## 3. Detection Description

An inbound email from an external sender was flagged as suspicious by the alert detection mechanism.

The alert was generated based on characteristics of the incoming email. The detection rule was noted as requiring further tuning.

## 4. Investigation Objective

To assess whether the suspicious email represents a phishing attempt or a false positive by examining the available alert information, identifying potential phishing indicators, and determining what additional evidence is required to establish the extent and impact of the activity.

## 5. Initial Findings

The original alert contains an inbound email with an unusual inheritance claim and a request for sensitive banking information.

The following observations were identified:

- The email originated from an external sender.
- The message claims that the recipient has inherited a billionaire relative's hat business.
- The sender requests banking details to claim the supposed inheritance.
- Urgent wording is used to encourage the recipient to respond.
- No attachment was identified in the original alert.

The email content contains characteristics commonly associated with phishing and social engineering.

**Important:** The sender's external domain or `.me` top-level domain alone does not establish malicious activity. Further validation is required before treating the sender or domain as a confirmed indicator of compromise.

## 6. Investigation Process

### 6.1 Initial Email Content Analysis

**Objective:** Identify potential phishing indicators and assess the suspected intent of the email.

**Observations:**

- An unsolicited inheritance claim is used to attract the recipient's attention.
- The message requests sensitive banking information.
- Urgent language encourages the recipient to act quickly.
- No attachment was identified in the original alert.

**Assessment:**

The email appears designed to persuade the recipient to disclose sensitive financial information through social engineering.

The inheritance claim is a suspicious pretext, and the request for banking details is a significant phishing indicator.

**Status:** Initial content analysis completed.

### 6.2 Sender and Domain Assessment

**Objective:** Determine whether the sender and sending domain can be considered trustworthy.

**Further investigation required:**

- Examine the complete email headers.
- Verify the sender's email authentication results, including SPF, DKIM, and DMARC, where available.
- Review the sending infrastructure and relevant domain information.
- Check whether the sender identity is consistent with the claimed organisation or individual.
- Investigate whether the sender or domain has been associated with previous suspicious activity using appropriate security tools.

**Assessment:**

The sender is external, but the available alert information is insufficient to establish the sender's authenticity or malicious reputation.

The domain has not been independently validated as malicious.

**Status:** Pending – Additional evidence required.

### 6.3 Recipient Interaction Analysis

**Objective:** Determine whether the recipient interacted with the suspicious email.

**Further investigation required:**

- Check whether the recipient opened the email, if the relevant telemetry is available.
- Review email audit logs for replies.
- Determine whether the recipient clicked any links, if present.
- Establish whether sensitive information was disclosed.
- Check for any related suspicious activity involving the recipient's account.

**Assessment:**

The original alert does not provide evidence confirming whether the recipient interacted with the email.

**Status:** Pending – No recipient interaction evidence provided.

### 6.4 Campaign Scope Assessment

**Objective:** Determine whether other recipients received similar suspicious emails.

**Further investigation required:**

- Search available email logs for the sender address and matching subject lines.
- Identify other recipients, if any.
- Review whether similar messages were received.
- Determine whether additional accounts may have been exposed.
- Assess whether containment measures are necessary.

**Assessment:**

The available alert information does not establish whether this email was part of a wider campaign.

**Status:** Pending – Additional email logs required.

## 7. Evidence Register

The following evidence is available from the original TryHackMe alert.

| Evidence ID | Evidence Description | Source |
|---|---|---|
| E-001 | Screenshot of the original alert overview | TryHackMe SOC Level 1 |
| E-002 | Screenshot showing the alert details and email information | TryHackMe SOC Level 1 |

**Evidence Location:**

- `evidence/screenshots/001-alert-overview.png`
- `evidence/screenshots/002-alert-details.png`

**Evidence Limitations:**

The investigation is currently based on the alert information provided in the learning environment.

The following evidence has not been provided:

- Complete email headers
- SPF, DKIM, and DMARC authentication results
- Recipient interaction records
- Email audit logs
- Campaign-wide email records
- Evidence of sensitive information disclosure

These limitations prevent confirmation of the sender's authenticity, recipient compromise, and the overall scope of the activity.

## 8. Investigation Assessment

### Confirmed Findings

Based on the available alert information:

- An inbound email from an external sender was flagged.
- The email contains an inheritance-related claim.
- The message requests sensitive banking information.
- Urgent wording is used to encourage a response.
- No attachment was identified in the original alert.

### Suspected Activity

The email is suspected to be a phishing attempt intended to obtain sensitive financial information through social engineering.

### Unverified Findings

The following remain unverified:

- Whether the sender identity is legitimate.
- Whether the sender domain is malicious.
- Whether the recipient opened or replied to the email.
- Whether sensitive information was disclosed.
- Whether other recipients received similar emails.

### Confirmed Compromise

No recipient compromise or information disclosure has been established based on the currently available evidence.

## 9. Conclusion

The available email content exhibits multiple characteristics commonly associated with phishing, particularly an unusual inheritance claim, urgency, and a request for sensitive banking information.

The suspected objective is to obtain financial information through social engineering.

However, the available evidence is insufficient to establish the authenticity of the sender, recipient interaction, information disclosure, or the wider scope of the activity.

The alert should therefore be treated as **Suspected Phishing** pending further investigation.

The investigation remains in progress because additional evidence is required to establish the potential impact.

## 10. Recommended Actions

- Review recipient interaction records to determine whether the email was opened or replied to.
- Investigate whether sensitive information was disclosed.
- Examine complete email headers and available authentication results.
- Search for similar emails sent to other recipients.
- Validate sender and domain information using appropriate security tools.
- Consider quarantining matching messages or blocking the sender if malicious activity is established, following organisational procedures.
- Escalate any confirmed or suspected information disclosure to the appropriate security team.

## 11. Lessons Learned

1. **Recognising social engineering:** Phishing emails can use attractive promises and urgency to persuade recipients to disclose sensitive information.

2. **Identifying suspicious requests:** Unsolicited requests for banking details should be treated cautiously and independently verified.

3. **Avoiding assumptions:** An unusual domain or suspicious email content alone does not prove that a sender or domain is malicious.

4. **Understanding detection accuracy:** Detection rules may require tuning to reduce false positives while maintaining effective threat detection.

5. **Evidence-based investigation:** A SOC analyst should distinguish observed facts, suspected activity, and unverified assumptions.

6. **Determining incident scope:** Recipient interaction and similar emails must be investigated before determining the potential impact.

---

**Investigation Status:** In Progress

**Project:** SOC Alert Investigation and Incident Response

**Learning Environment:** TryHackMe SOC Level 1
