# Threat Intelligence Profile: Lazarus Group (`G0032`)

> **[Open Full Original Report (PDF)](./Lazarus_Group_Threat_Intelligence_Report.pdf)** *(Arabic — original OSINT citations, campaign tables, MITRE ATT&CK matrix, and figures preserved)*

## Overview & Scenario
Strategic and technical cyber threat intelligence profile of **Lazarus Group (`MITRE ATT&CK G0032`)**, examining its state-sponsored attribution, evolving operational motives, recent `2025–2026` campaigns, and defensive detection priorities.

## Investigation Objectives
- Consolidate government sanctions/indictments and vendor telemetry while separating overlapping DPRK threat clusters (`BlueNoroff`, `Andariel`, `TraderTraitor`, `Kimsuky`).
- Analyze modern attack tradecraft across `Operation Dream Job` (`2025`/`2026`), `Operation SyncHole`, and `Operation FlashHole`.
- Formulate confidence-rated intelligence findings and Windows telemetry recommendations.

## Tools & Sources Used
- `MITRE ATT&CK` (`G0032`, `C0022`), U.S. Treasury `OFAC` & `DOJ` advisories, `FBI`/`IC3` alerts
- Vendor research (`Microsoft Threat Intelligence`, `ESET`, `Kaspersky Securelist`, `Check Point Research`, `Palo Alto Networks Unit 42`)

## Brief Methodology
1. Synthesized multi-source OSINT reporting while separating verified facts from analytical assessments and tracking vendor alias boundaries (`ZINC`/`Diamond Sleet`, `Labyrinth Chollima`, `HIDDEN COBRA`).
2. Mapped documented behaviors to `MITRE ATT&CK Enterprise` techniques and assigned explicit confidence ratings (`High` / `Medium` / `Low`) with evidentiary justification.

## Key Findings
- **Multi-Track DPRK Mission:** Operates across financial theft (`Bangladesh Bank`, `Ronin Network`), strategic espionage (defense, aerospace, UAV, IT, telecom), and sabotage (`Sony Pictures`, `WannaCry`).
- **Persistent Social Engineering + Modern Exploits:** `Operation Dream Job` continues leveraging fake `LinkedIn`/`WhatsApp` recruitment lures alongside trojanized tools, `DLL` sideloading (`T1574.001`), watering-hole attacks (`SyncHole`/`FlashHole`), and `CVE-2026-68820` (`Dream Job 2026`).
- **Defensive Focus:** Prioritize out-of-band recruitment verification, `AppLocker`/`WDAC`, and behavioral `Sysmon`/`EDR` correlation (`EID 1, 3, 7` + Security `EID 4698`).
