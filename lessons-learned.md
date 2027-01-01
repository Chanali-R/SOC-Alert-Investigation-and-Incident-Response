# Lessons Learned

This document records practical knowledge and lessons gained while conducting SOC alert investigations.

## Investigation 001 – Suspicious Email from External Domain

### 1. Recognising Social Engineering

Phishing emails can use attractive promises, unexpected opportunities, and urgency to manipulate recipients into disclosing sensitive information.

### 2. Identifying Suspicious Requests

Unexpected requests for banking details or other sensitive information should be treated cautiously and independently verified.

### 3. Avoiding Assumptions

An external sender or unusual top-level domain does not automatically establish malicious activity. Additional evidence is required to validate sender identity and domain reputation.

### 4. Understanding Detection Rule Accuracy

Detection rules may generate false positives. SOC analysts should understand why an alert was triggered and consider whether the detection logic requires tuning.

### 5. Separating Facts from Assumptions

Investigation reports should clearly distinguish confirmed observations, suspected activity, and information that remains unverified.

### 6. Determining Potential Impact

Identifying a suspicious email is only the beginning of an investigation. Recipient interaction, information disclosure, and campaign scope must also be assessed.

### 7. Documenting Evidence

Evidence should be clearly identified, organised, and referenced in investigation reports to support findings and conclusions.

Investigation 002 – Suspicious Parent-Child Relationship

1. Understanding Process Relationships

Analysing parent-child process relationships can help identify suspicious execution patterns. Legitimate Windows utilities may also be used during malicious activities.

2. Correlating Multiple Alerts

Correlating process IDs across multiple alerts can reveal relationships between seemingly separate activities and help reconstruct a potential attack sequence.

3. Recognising Encoded Data Indicators

The UEsDB Base64 prefix corresponds to the beginning of a ZIP file signature. Recognising such indicators can help identify potentially suspicious encoded data within DNS queries.

4. Understanding DNS-Based Exfiltration

DNS tunneling can be used to transmit encoded information through DNS queries. However, a single suspicious query is not sufficient to confirm an actual tunneling operation or successful data exfiltration.

5. Separating Evidence from Assumptions

Mapping a network share does not independently prove that files were accessed, copied, or exfiltrated. Investigation conclusions must remain within the limits of the available evidence.

6. Identifying Evidence Gaps

Missing DNS, PowerShell, and file-access logs can limit an investigation. Identifying these gaps helps determine what additional telemetry is required.

7. Appropriate Incident Escalation

Suspicious activity involving potentially sensitive resources and external communication should be documented and escalated to the appropriate incident response team for further investigation.
---

More lessons will be added as further investigations and practical exercises are completed.
