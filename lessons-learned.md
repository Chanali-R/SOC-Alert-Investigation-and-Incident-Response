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

---

More lessons will be added as further investigations and practical exercises are completed.
