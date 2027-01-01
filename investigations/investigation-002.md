# Investigation 002 – Suspicious Parent-Child Relationship (Suspected DNS Exfiltration)

## 1. Investigation Overview

| Field | Details |
|---|---|
| Investigation ID | 002 |
| Alert ID | 1025 |
| Alert Name | Suspicious Parent Child Relationship |
| Severity | High |
| Alert Classification | Process |
| Investigation Status | In Progress – Escalation Recommended |
| Environment | TryHackMe SOC Level 1 – Alert Triage |
| Host | win-3450 |
| Date | 01 January 2027 |

## 2. Alert Information

| Field | Details |
|---|---|
| Detection Source | Sysmon |
| Event ID | 1 – Process Create |
| Event Action | Process Create |
| Event Timestamp | 01/01/2027 15:52:57.065 |
| Alert Detection Time | 15:54 |
| Host Name | win-3450 |
| User Context | michael.ascot (inferred from working directory) |
| Parent Process | powershell.exe |
| Parent PID | 3728 |
| Child Process | nslookup.exe |
| Child PID | 5520 |
| Command Line | `"C:\Windows\system32\nslookup.exe" UEsDBBQAAAAIANigLlfVU3cDIgAAAI.haz4rdw4re.io` |
| Working Directory | `C:\Users\michael.ascot\downloads\exfiltration\` |
| Correlated Alert | Alert 1022 – Network Share Mapping |

## 3. Detection Description

The alert identified an unusual process creation event in which PowerShell spawned `nslookup.exe` on endpoint `win-3450`.

The command-line argument contains a suspicious encoded-looking subdomain associated with the external domain `haz4rdw4re.io`.

The execution context, unusual parent-child relationship, and correlation with an earlier network share mapping event raise suspicion of possible DNS-based data exfiltration.

## 4. Investigation Objective

The objective is to determine whether the observed PowerShell-to-nslookup execution represents malicious DNS activity or legitimate administrative behavior.

The investigation also aims to:

- Correlate the activity with Alert 1022.
- Examine potential access to sensitive network resources.
- Identify indicators of possible DNS tunneling or data exfiltration.
- Determine what additional host, DNS, and network telemetry is required to establish the scope and impact.

## 5. Initial Findings

The Sysmon event records `powershell.exe` (PID 3728) spawning `nslookup.exe` (PID 5520).

The following suspicious indicators were identified:

1. **Unusual process relationship:** PowerShell spawned the Windows DNS lookup utility `nslookup.exe`.

2. **Suspicious working directory:** The process executed from `C:\Users\michael.ascot\downloads\exfiltration\`.

3. **Encoded-looking DNS query:** The command-line argument begins with `UEsDBBQAAAAI...`.

4. **ZIP signature indicator:** The Base64 prefix `UEsDB` corresponds to the beginning of the encoded ZIP local file header signature (`PK\x03\x04`).

5. **Correlation with Alert 1022:** The same PowerShell process (PID 3728) previously spawned `net.exe` (PID 5784), which mapped the network share `\\FILESRV-01\SSF-FinancialRecords`.

These observations suggest a possible sequence involving network resource access followed by suspicious DNS activity.

However, the available events do not independently establish that files were accessed, archived, or successfully exfiltrated.

## 6. Investigation Process

### 6.1 Process Lineage and Execution Context

**Objective:** Examine the parent-child relationship and execution context.

**Observations:**

- `powershell.exe` (PID 3728) spawned `nslookup.exe` (PID 5520).
- The process executed from the user's Downloads subdirectory named `exfiltration`.
- The same PowerShell process was previously associated with Alert 1022.

**Assessment:**

The process relationship and execution context are suspicious, particularly when considered alongside the earlier network share mapping activity.

The activity is consistent with possible scripted execution, but additional PowerShell and process telemetry is required to establish the original execution chain and intent.

**Status:** Initial process analysis completed.

### 6.2 DNS Query and Encoded Payload Analysis

**Objective:** Assess the DNS query argument for indicators of possible data exfiltration.

**Observed command line:**

`"C:\Windows\system32\nslookup.exe" UEsDBBQAAAAIANigLlfVU3cDIgAAAI.haz4rdw4re.io`

**Observations:**

- The query targets the external domain `haz4rdw4re.io`.
- The subdomain begins with `UEsDB`.
- This prefix corresponds to the Base64 representation of the ZIP local file header signature.
- The command-line argument is consistent with a possible encoded archive-related payload.

**Assessment:**

The encoded-looking subdomain raises suspicion of DNS-based data exfiltration.

DNS tunneling techniques can use encoded data within DNS query subdomains to transmit information externally.

However, only one relevant process creation event is currently available. Repeated DNS queries, chunked transmission, and successful data transfer have not been established.

**Further investigation required:**

- Retrieve DNS query logs for `haz4rdw4re.io`.
- Identify additional queries from `win-3450`.
- Examine query patterns and possible encoded data chunks.
- Review DNS responses and network telemetry for evidence of successful communication.

**Status:** Suspicious DNS activity identified; exfiltration remains unconfirmed.

### 6.3 Network Share Access and Potential Data Staging

**Objective:** Determine whether the previously mapped financial records share was accessed or used as a source of data.

**Correlated activity:**

Alert 1022 recorded `net.exe` (PID 5784) being spawned by the same PowerShell process (PID 3728).

The command mapped:

`\\FILESRV-01\SSF-FinancialRecords`

The network share mapping occurred approximately 1 minute and 45 seconds before the `nslookup.exe` process creation event.

**Assessment:**

The timeline suggests a possible relationship between network share mapping and subsequent suspicious DNS activity.

However, mapping a network share does not establish that its files were accessed, copied, or staged for exfiltration.

**Further investigation required:**

- Review SMB and file-access audit logs on `FILESRV-01`.
- Identify files accessed by the relevant account.
- Examine the Downloads and `exfiltration` directories for suspicious scripts or staged files.
- Retrieve PowerShell Script Block Logging (Event ID 4104) and relevant PowerShell operational logs.
- Correlate available file creation and modification events with the process timeline.

**Status:** Potential data access and staging identified as investigation leads; not confirmed.

### 6.4 Scope and Persistence Assessment

**Objective:** Determine whether the activity is isolated to one endpoint or part of a wider incident.

**Further investigation required:**

- Search organization-wide DNS logs for queries to `haz4rdw4re.io` and its subdomains.
- Identify other endpoints communicating with the domain.
- Investigate the parent process that originally launched PowerShell PID 3728.
- Review relevant PowerShell execution and script logs.
- Examine persistence-related activity associated with the suspicious execution.

**Status:** Pending additional endpoint and network telemetry.

## 7. Evidence Register

| Evidence ID | Description | Source |
|---|---|---|
| E-001 | Alert 1025 overview and Sysmon Event ID 1 process creation details | TryHackMe SOC Level 1 |
| E-002 | Alert 1022 details showing network share mapping through the same parent PID | TryHackMe SOC Level 1 |

**Evidence Location:**

`evidence/screenshots/`

**Evidence Limitations:**

The following information was not available in the supplied alert data:

- PowerShell Script Block logs (Event ID 4104).
- Complete DNS query logs and DNS response records.
- SMB and file-access audit logs from `FILESRV-01`.
- File creation or modification telemetry for the suspected staging directory.
- The grandparent process that launched PowerShell PID 3728.

These limitations prevent confirmation of the complete attack sequence and the extent of any data loss.

## 8. Investigation Assessment

### 8.1 Confirmed Findings

Based on the available Sysmon events:

- PowerShell (PID 3728) spawned `net.exe` (PID 5784) to map `\\FILESRV-01\SSF-FinancialRecords`.
- The same PowerShell process spawned `nslookup.exe` (PID 5520).
- The `nslookup.exe` command-line argument contained a suspicious encoded-looking subdomain.
- The subdomain prefix `UEsDB` corresponds to the Base64 representation of a ZIP local file header signature.
- The suspicious process executed from a directory associated with `michael.ascot`.

### 8.2 Suspected Activity

The available evidence raises suspicion of a possible multi-stage activity involving:

- Network share mapping.
- Potential access to sensitive financial records.
- Possible archive staging.
- Potential DNS-based data exfiltration.

These activities remain hypotheses requiring additional telemetry.

### 8.3 Unverified Findings

The following have not been established:

- Whether files within the financial records share were accessed or copied.
- Whether an archive was created.
- Whether the DNS query was part of a larger tunneling operation.
- Whether any data was successfully transmitted to the external domain.
- The original execution vector for PowerShell PID 3728.
- Whether other endpoints or accounts were affected.

### 8.4 Incident Classification

**Assessment: True Positive – Suspicious Activity**

The process execution and encoded-looking DNS query are observable indicators that justify investigation and escalation.

The exact nature and impact of the suspected activity remain unconfirmed.

## 9. Conclusion

Alert 1025 is assessed as a True Positive for suspicious process execution.

The investigation identified PowerShell spawning `nslookup.exe` with an encoded-looking subdomain associated with `haz4rdw4re.io`.

Correlation with Alert 1022 revealed that the same PowerShell process had previously spawned `net.exe` to map the `SSF-FinancialRecords` network share.

The timeline and technical indicators raise significant suspicion of possible data staging and DNS-based exfiltration.

However, the available Sysmon events do not confirm file access, archive creation, DNS tunneling, or successful data exfiltration.

**Recommended disposition: Escalate to L2 / Incident Response for further investigation and potential containment.**

## 10. Recommended Actions

| Priority | Recommended Action |
|---|---|
| Critical | Escalate the incident to L2 / Incident Response for further investigation. |
| High | Request endpoint isolation according to the organization's incident response procedures if active malicious communication is suspected. |
| High | Investigate and restrict suspicious DNS communication to `haz4rdw4re.io` according to security policy. |
| High | Review SMB and file-access audit logs on `FILESRV-01`. |
| High | Retrieve PowerShell Event ID 4104 logs and relevant process execution telemetry. |
| Medium | Investigate the original parent process that launched PowerShell PID 3728. |
| Medium | Search other endpoints for communication with the suspicious external domain. |
| Medium | Review the suspected staging directory for relevant files and execution artifacts. |

## 11. Lessons Learned

1. **Process correlation:** Correlating multiple alerts through a shared parent PID can reveal relationships between seemingly separate events.

2. **Recognizing encoded data indicators:** The `UEsDB` prefix can indicate ZIP-related encoded data and is worth investigating when observed in suspicious DNS queries.

3. **Execution context matters:** Legitimate Windows utilities can be used in suspicious activity. Their parent processes, command-line arguments, and working directories provide valuable investigative context.

4. **Evidence-based conclusions:** A suspicious indicator does not automatically confirm a successful attack. Analysts must distinguish observable facts from hypotheses.

5. **Appropriate escalation:** Suspicious activity involving potentially sensitive resources and external communication warrants further investigation by L2 / Incident Response.

---

**Investigation Status:** In Progress – Escalation Recommended

**Project:** SOC Alert Investigation and Incident Response

**Learning Environment:** TryHackMe SOC Level 1 – Alert Triage
