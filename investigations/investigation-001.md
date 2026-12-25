# Investigation 001 – Alert Investigation

## Status

In Progress

## Alert Information

- Alert Name: Suspicious email from external domain
- Alert ID: 1000
- Severity: Low
- Alert Classification: Phishing
- Detection Source: Email
- Date: 24 December 2026
- Detection Time: 14:32
- Email Timestamp: 24 December 2026, 14:30:29.680
- Email Direction: Inbound
- Sender: eileen@trendymillineryco.me
- Sender Domain: trendymillineryco.me
- Recipient: support@tryhatme.com
- Subject: Inheritance Alert: Unknown Billionaire Relative Left You Their Hat Fortunes
- Attachment: None

## Alert Details

### Detection Description

A suspicious email was received from an external sender with an unusual top-level domain.

**SOC Lead Note:** This detection rule still needs fine-tuning.

### Email Content

> A long lost billionaire relative has left you their secret hat empire. To claim your inheritance send us your banking details immediately.

## Investigation Objective

To determine whether the alert represents genuine malicious activity or a false positive.

## Initial Findings

An inbound email from an external sender was flagged as suspicious by the email security detection system.

Initial observations:

- The sender uses an external email domain.
- The sender domain uses the .me top-level domain, which was flagged by the detection rule as unusual.
- The email claims that the recipient has inherited a billionaire relative's hat empire.
- The message requests banking details to claim the supposed inheritance.
- Urgent wording is used to encourage the recipient to respond immediately.
- No attachment was identified in the alert.

The email exhibits characteristics commonly associated with phishing attacks, particularly attempts to obtain sensitive financial information through social engineering.

The sender's top-level domain alone does not establish that the email is malicious.

## Investigation Process

### 1. Initial Email Content Analysis

**Objective:** Identify the suspected intent and phishing indicators within the email.

**Observations:**

- The sender uses an inheritance claim to attract the recipient's attention.
- The email requests sensitive banking information.
- Urgent wording is used to encourage the recipient to act quickly.
- The email contains no attachment according to the alert information.

**Assessment:**

The suspected objective is to obtain sensitive financial information through social engineering.

The inheritance claim appears to be a deceptive pretext intended to persuade the recipient to disclose banking details.

**Investigation Status:** Initial content analysis completed.

### 2. Recipient Interaction Analysis

**Objective:** Determine whether the recipient interacted with the suspicious email.

**Further investigation required:**

- Check whether the recipient opened the email.
- Review available email audit logs for replies.
- Determine whether the recipient disclosed sensitive information.
- Verify whether any interaction occurred through alternative communication channels.

**Status:** Pending – No recipient interaction evidence provided in the original alert.

### 3. Campaign Scope Assessment

**Objective:** Determine whether other employees received similar suspicious emails.

**Further investigation required:**

- Search email logs for the sender and matching messages.
- Identify additional recipients.
- Review recipient interactions.
- Determine whether containment measures are necessary.

**Status:** Pending – No evidence of additional recipients provided in the original alert.

## Evidence

The following information was available from the original TryHackMe alert:

- Alert ID: 1000.
- Original alert description.
- Sender and recipient details.
- Email subject and message content.
- Email timestamp and direction.
- Attachment information.

Supporting screenshots will be added to the evidence/screenshots directory.

## Conclusion

The email exhibits multiple characteristics associated with phishing, including an unusual inheritance claim, urgency, and a request for sensitive banking information.

The suspected objective is financial information theft through social engineering.

Initial email content analysis supports treating the message as a suspected phishing attempt.

However, recipient interaction, information disclosure, and potential impact on other employees have not been established from the available alert information.

Further investigation is required before determining the full extent and impact of the activity.

**Investigation Status:** In Progress.

## Recommended Actions

- Review recipient interaction with the suspicious email.
- Investigate whether sensitive information was disclosed.
- Search email logs for similar messages sent to other employees.
- Review sender and email indicators using available security tools.
- Consider blocking the sender and quarantining matching messages in accordance with organisational procedures.
- Escalate any confirmed or suspected information disclosure to the appropriate security team.

## Lessons Learned

## Lessons Learned

1. **Recognising social engineering:** Phishing emails may use attractive promises, such as inheritance claims, combined with urgency to manipulate recipients into disclosing sensitive information.

2. **Identifying suspicious requests:** Requests for banking details through unsolicited emails should be treated with caution and independently verified.

3. **Avoiding assumptions:** An unusual sender domain or suspicious email content does not independently confirm malicious activity or a successful compromise. Additional evidence is required.

4. **Importance of detection-rule accuracy:** Detection rules should be regularly reviewed and fine-tuned to improve detection accuracy and reduce false positives.

5. **Evidence-based investigation:** Analysts must distinguish between observed facts, analytical assessments and unverified assumptions when documenting findings.

6. **Importance of further investigation:** Reviewing recipient interactions and searching for similar emails are necessary to establish the potential scope and impact of a phishing attempt.
