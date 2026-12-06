# SOC Investigation: [Alert / Incident Title]

| Field | Value |
| --- | --- |
| **Investigation ID** | `SOC-YYYY-NNN` |
| **Alert Source / SIEM** | `[e.g., Wazuh / Splunk / Sysmon]` |
| **Severity** | `[Critical / High / Medium / Low / Informational]` |
| **Detection Timestamp (UTC)** | `YYYY-MM-DD HH:MM:SS UTC` |
| **Disposition** | `[True Positive / Benign True Positive / False Positive]` |

## 1. Objectives & Triage Scope
- **Triggering Rule / Alert:** `[Rule name and summary]`
- **Investigation Objective:** `[Confirm/refute malicious activity, determine blast radius, and recommend containment]`
- **Telemetry Scope:** `[Hosts, user accounts, log sources, and time window reviewed]`

## 2. Tools & Data Sources
- **SIEM / EDR:** `[e.g., Splunk, Wazuh SIEM, Sysmon, Windows EVTX]`
- **Enrichment Sources:** `[e.g., VirusTotal, Shodan, MITRE ATT&CK]`

## 3. Log & Telemetry Investigation
### 3.1 Initial Validation
- `[Summary of raw event inspection, parent-child process lineage, or authentication context]`

```text
[Sanitized SIEM query or redacted event excerpt]
```

### 3.2 Timeline of Activity (UTC)
| Timestamp (UTC) | Source | Event Summary |
| --- | --- | --- |
| `YYYY-MM-DD HH:MM:SS` | `[Host / Log]` | `[Observed action]` |

## 4. Findings & MITRE ATT&CK Mapping
| Tactic | Technique | ID | Observed Evidence |
| --- | --- | --- | --- |
| `[e.g., Execution]` | `[e.g., PowerShell]` | `T1059.001` | `[Redacted evidence]` |

## 5. Indicators of Compromise (Sanitized)
- **Host Indicators:** `[File paths, registry keys, scheduled tasks, hashes]`
- **Network Indicators:** `[Defanged IPs/domains, e.g., 192[.]0[.]2[.]10]`

## 6. Containment, Remediation & Detection Tuning
- **Immediate Containment:** `[Host isolation, credential reset, session revocation]`
- **Detection Improvement:** `[Query refinement, Sigma/SIEM rule tuning to reduce false positives]`
- **Conclusions:** `[Concise root cause and analyst closing summary]`
