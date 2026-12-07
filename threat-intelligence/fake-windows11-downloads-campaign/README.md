# Threat Intelligence Campaign Analysis: Fake Windows 11 Downloads

> **[Open Full Original Report (PDF)](./Fake_Windows_11_Downloads_CTI.pdf)** *(Arabic — original infrastructure graphs, MITRE ATT&CK table, and sandbox evidence preserved)*

## Overview & Scenario
Cyber threat intelligence investigation of a malvertising campaign abusing **Facebook paid advertisements**, spoofed Microsoft branding, and **GitHub** payload hosting to distribute trojanized Windows 11 installers (`ms-update32.exe`) targeting credentials, browser sessions, and cryptocurrency wallets.

## Investigation Objectives
- Reconstruct the campaign delivery chain, trust-signal abuse (`HTTPS`, GitHub, revoked code signing), and TDS cloaking mechanisms.
- Correlate sandbox telemetry and passive DNS records across `.pro` lookalike domains.
- Compile defanged IoCs, `MITRE ATT&CK` mappings, and proactive detection controls.

## Tools & Sources Used
- `VirusTotal` (file analysis & historical SSL/Passive DNS), `MalwareBazaar`, `Hybrid Analysis`, `ANY.RUN`, `URLScan.io`, `Nexus8`
- Public reporting (`Malwarebytes`, `Intel 471`, `DomainTools`, `Microsoft Threat Intelligence`, `FBI IC3`), `MITRE ATT&CK`

## Brief Methodology
1. Applied the intelligence cycle with OSINT pivoting and multi-platform indicator enrichment across `VirusTotal`, `MalwareBazaar`, `Hybrid Analysis`, and `ANY.RUN`.
2. Distinguished automated verdict disagreements (`34/68` VT vs. `100/100` Hybrid Analysis) by inspecting actual behavioral process trees and network connections.

## Key Findings
- **Malvertising & Infrastructure Linkage:** Four `.pro` domains (`ms-25h2-download[.]pro`, `ms-25h2-update[.]pro`, `ms25h2-download[.]pro`, `ms25h2-update[.]pro`) shared historical IPs (`166[.]88[.]101[.]157`, `23[.]27[.]47[.]34`) and SSL records back to `2025-12-01`.
- **Two-Layer Evasion:** Used `TDS` cloaking (redirecting scanner/datacenter IPs to Google) and sample-level VM/debugger checks, obfuscated `PowerShell` (`%TEMP%\*.yiz.ps1`), and suspended-process injection (`EApp.exe`, `SHA-256: c634838f...`).
- **Detection Guidance:** Monitor unexpected executables fetched from `raw.githubusercontent.com`, enable `PowerShell` Script Block Logging (`EID 4104`), and track `Sysmon` (`EID 1, 10, 11, 13`).
