# Windows Event Log Incident Response Analysis Using Hayabusa

> **[Open Full Report (PDF)](./Windows_Event_Log_Incident_Response_Hayabusa.pdf)** *(20 pages — cleaned Hayabusa 3.9.0 screenshots, timelines, and non-clipped detection tables preserved)*

## Overview
Incident-response triage report prepared by **Al-Baraa Ghurab** analyzing **Hayabusa 3.9.0** (`Windows x64`) detections across an archived multi-host Windows Event Log (`.evtx`) collection (`272` EVTX files, `1,504` prioritized timeline rows spanning `2017-06-09` through `2022-08-06`).

> **Companion Relationship Note:** This English Hayabusa full-collection triage complements the deeper Arabic manual EVTX/XML investigation maintained in [`../windows-evtx-forensic-investigation/`](../windows-evtx-forensic-investigation/). While both draw from overlapping public Windows attack simulation corpora (e.g., `IEWIN7`, `DC1.insecurebank.local`), this report covers the automated cross-host Hayabusa rule pipeline across `15+` hosts, logon subsets, IP extraction, and LOLBin keyword auditing.

## Objectives
- Reduce thousands of raw EVTX/Sysmon events into severity-prioritized `Hayabusa` CSV timelines and HTML overviews.
- Audit authentication records (`44` logon-subset rows), IPv4 indicators, and high-risk LOLBin/credential-access keywords.
- Reconstruct a cross-scenario chronological timeline while preserving explicit host and scenario boundaries.

## Tools & Technologies
- `Hayabusa 3.9.0` (`csv-timeline`, Sigma + Hayabusa rulesets)
- `PowerShell` (`Import-Csv`, `Group-Object`, `Select-String` IP extraction)
- Telemetry channels: `Sysmon`, `Security`, `Windows Defender`, `Application`, `PowerShell`, `System`

## Brief Methodology
1. Executed `hayabusa-3.9.0-win-x64.exe csv-timeline` across categorized attack-simulation EVTX directories (`272` EVTX logs, `35.5 MiB`).
2. Filtered detections into `high_critical_findings.csv` (`27` Critical, `551` High), `suspicious_activities.csv` (`744` rows), `logon_events.csv` (`44` rows), and `ip_addresses.txt`.
3. Audited credential tools (`mimikatz`, `procdump`), LOLBins (`powershell`, `rundll32`, `regsvr32`, `wmic`, `mshta`, `schtasks`, `bitsadmin`, `plink`), and cross-scenario timelines.

## Key Findings
- **Credential Dumping & AD Abuse:** Detected `Mimikatz` `.kirbi` creation (`crit`), `Active Directory` DCSync ACL modifications (`DC1.insecurebank.local`), `Outflank-Dumpert` (`alice.insecurebank.local`), and `LSASS` process cloning/dumping (`procdump`, `taskmgr`).
- **Persistence & Defense Evasion:** Identified `Sticky Keys` (`osk.exe`) IFEO registry backdooring (`7` crit rows on `MSEDGEWIN10`), `UACMe Akagi` execution (`23` high), scheduled task creation via masqueraded temp XML, and security `Event ID 1102` log clearing (`24` high rows across `6` hosts).
- **LOLBin Execution & Tunneling:** Observed `SquiblyTwo` / `regsvr32.exe` external callbacks, `mshta.exe` remote scriptlet execution, `PowerSploit` keystroke logging (`Defender Severe`), and `plink.exe` reverse SSH RDP port forwarding (`PC01.example.corp`).
