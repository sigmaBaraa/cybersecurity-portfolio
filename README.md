<div align="center">
  <img src="./assets/banner.svg" alt="Cybersecurity Portfolio — Al-Baraa Ghurab, Cybersecurity Professional" width="100%" />

  <p>
    <a href="https://github.com/sigmaBaraa">GitHub Profile</a> &nbsp;·&nbsp;
    <a href="https://baraaghurab.me">Website</a> &nbsp;·&nbsp;
    <a href="https://linkedin.com/in/al-baraa-ghurab">LinkedIn</a> &nbsp;·&nbsp;
    <a href="https://haska.tech">HASKA</a>
  </p>
</div>

## Overview

This repository serves as a structured technical archive for cybersecurity investigations, analytical case studies, authorized penetration testing write-ups, and detection engineering documentation by **Al-Baraa Ghurab** (**Cybersecurity Professional**).

> **Note:** This repository focuses exclusively on technical investigations and case studies. My personal portfolio website is hosted separately at [baraaghurab.me](https://baraaghurab.me).

## Investigation Categories

| Category | Focus Area | Status |
| --- | --- | --- |
| [SOC Investigations](./soc-investigations/) | SIEM alert triage, log correlation, detection tuning, and incident response | Ready for upcoming write-ups |
| [Digital Forensics](./digital-forensics/) | Host artifact analysis, file system forensics, and network packet (PCAP) investigations | Ready for upcoming write-ups |
| [Threat Intelligence](./threat-intelligence/) | CTI briefs, adversary TTP profiling, MITRE ATT&CK mapping, and IoC reporting | Ready for upcoming write-ups |
| [Malware Analysis](./malware-analysis/) | Static/dynamic malware analysis, reverse engineering, and YARA rule development | Ready for upcoming write-ups |
| [Penetration Testing](./penetration-testing/) | Authorized web, mobile, network, and Active Directory security assessments | Ready for upcoming write-ups |

## Reusable Write-Up Templates

Standardized, discipline-specific Markdown templates are maintained under [`templates/`](./templates/) to ensure consistent technical rigor across future publications:

- [SOC Investigation Template](./templates/soc-investigation.md)
- [Digital Forensics Investigation Template](./templates/digital-forensics.md)
- [Network Forensics Investigation Template](./templates/network-forensics.md)
- [Threat Intelligence Report Template](./templates/threat-intelligence.md)
- [Malware Analysis Report Template](./templates/malware-analysis.md)
- [Penetration Testing Case Study Template](./templates/penetration-testing.md)

## Ethical & Publication Standards

- All offensive assessments, malware samples, and forensic artifacts documented in this repository originate from authorized lab environments or approved engagements.
- Network indicators are defanged and sensitive host, credential, or client details are redacted prior to publication.
- Proprietary training materials and raw forensic dumps/live binaries are strictly excluded via [`.gitignore`](./.gitignore).
