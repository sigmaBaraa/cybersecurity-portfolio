# Digital Forensics Investigation: [Case Name]

| Field | Value |
| --- | --- |
| **Case ID** | `DFIR-YYYY-NNN` |
| **Artifact / Image Type** | `[Disk Image / Live Triage / Registry Hive / EVTX]` |
| **Evidence Hash (SHA-256)** | `[Sanitized or lab-image SHA-256]` |
| **Analysis Window (UTC)** | `YYYY-MM-DD to YYYY-MM-DD` |

## 1. Objectives & Scope
- **Investigation Goals:** `[Questions the forensic examination aims to answer]`
- **Evidence Scope & Integrity:** `[Description of lab/authorized artifact and hash verification before analysis]`

## 2. Methodology & Tools
- **Forensic Approach:** `[Read-only image mounting, artifact extraction, timeline correlation]`
- **Tools Used:** `[e.g., Autopsy, FTK Imager, Procmon, EVTX parsing]`

## 3. Host & Artifact Examination
### 3.1 Execution & Persistence Artifacts
- `[Prefetch, Amcache, ShimCache, Scheduled Tasks, Services, Run keys]`

### 3.2 File System & User Activity
- `[Deleted files, MFT entries, browser history, shellbags, LNK files]`

### 3.3 Event Log Correlation
- `[Relevant Security, System, Sysmon, or PowerShell operational events]`

## 4. Forensic Timeline (UTC)
| Timestamp (UTC) | Artifact Source | Activity Observed |
| --- | --- | --- |
| `YYYY-MM-DD HH:MM:SS` | `[e.g., $MFT / Sysmon EID 1]` | `[Description]` |

## 5. Findings & Indicators
- **Root Cause / Initial Vector:** `[Evidence-backed determination]`
- **Recovered Artifacts & IoCs:** `[Hashes, file paths, persistence entries]`

## 6. Conclusions & Remediation
- `[Evidence-backed conclusions, investigation limitations, and host/system hardening steps]`
