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

This repository organizes original cybersecurity investigations, forensic analyses, threat intelligence reports, malware reverse-engineering studies, and reusable technical templates by **Al-Baraa Ghurab** (**Cybersecurity Professional**).

> **Note:** Each investigation directory provides a concise English executive summary (`README.md`) paired with the complete original report in PDF format. My personal portfolio website is maintained separately at [baraaghurab.me](https://baraaghurab.me).

## Investigation Index

### SOC Investigations
| Investigation | Focus & Key Tools | Summary & Report |
| --- | --- | --- |
| **Windows EVTX Forensic Investigation** | `123` events across `9` EVTX extracts (`Hayabusa`, `Chainsaw`, `EvtxECmd`, `Sigma`) | [README](./soc-investigations/windows-evtx-forensic-investigation/README.md) · [PDF](./soc-investigations/windows-evtx-forensic-investigation/Windows_EVTX_Forensic_Investigation_Report.pdf) |

### Digital & Network Forensics
| Investigation | Focus & Key Tools | Summary & Report |
| --- | --- | --- |
| **Windows Memory Forensics (`MemoryDump_Lab2`)** | `Volatility 3`, `Artifact Engine`, KeePass & Chrome SQLite recovery | [README](./digital-forensics/windows-memory-forensics/README.md) · [PDF](./digital-forensics/windows-memory-forensics/Memory_Forensics_Writeup.pdf) |
| **Network Case 5 — Phishing & Miuref/Boaxxe C2** | `Wireshark`, `dpkt`, PNG-masqueraded PE/PHP recovery, non-TLS C2 | [README](./digital-forensics/network-forensics-case5-miuref-delivery/README.md) · [PDF](./digital-forensics/network-forensics-case5-miuref-delivery/Case5_Network_Forensics_Report.pdf) |
| **Network Case 6 — LokiBot SMB & HTTP C2** | `Wireshark`, `Scapy`, `dpkt`, SMB gap reconstruction, `Suricata` | [README](./digital-forensics/network-forensics-case6-lokibot-smb-c2/README.md) · [PDF](./digital-forensics/network-forensics-case6-lokibot-smb-c2/Case6_Network_Forensics_Report.pdf) |
| **Network Case 7 — Mole Ransomware Redirect Chain** | `Wireshark`, `dpkt`, HTTP `302` / `Meta Refresh` / TLS SNI | [README](./digital-forensics/network-forensics-case7-mole-delivery/README.md) · [PDF](./digital-forensics/network-forensics-case7-mole-delivery/Case7_Network_Forensics_Report.pdf) |

### Threat Intelligence
| Investigation | Focus & Key Tools | Summary & Report |
| --- | --- | --- |
| **Lazarus Group (`G0032`) Threat Profile** | OSINT synthesis, `Operation Dream Job`, `SyncHole`, `MITRE ATT&CK` | [README](./threat-intelligence/lazarus-group-threat-profile/README.md) · [PDF](./threat-intelligence/lazarus-group-threat-profile/Lazarus_Group_Threat_Intelligence_Report.pdf) |
| **Fake Windows 11 Downloads Campaign** | Malvertising, TDS cloaking, `VirusTotal`, `Hybrid Analysis`, `ANY.RUN` | [README](./threat-intelligence/fake-windows11-downloads-campaign/README.md) · [PDF](./threat-intelligence/fake-windows11-downloads-campaign/Fake_Windows_11_Downloads_CTI.pdf) |

### Malware Analysis
| Investigation | Focus & Key Tools | Summary & Report |
| --- | --- | --- |
| **RustyBuer Loader (`6.exe`) Reverse Engineering** | `NSIS`, `7x XOR`, `AES-256-CBC`, `FLARE-VM`, `Cutter`, `RC4`, `YARA`/`Sigma` | [README](./malware-analysis/rustybuer-loader-analysis/README.md) · [PDF](./malware-analysis/rustybuer-loader-analysis/RustyBuer_Malware_Analysis_Report.pdf) |

### Penetration Testing
- [`penetration-testing/`](./penetration-testing/) — Authorized web, mobile, network, and Active Directory security assessments *(ready for upcoming case studies)*.

## Reusable Write-Up Templates

Discipline-specific Markdown templates are maintained under [`templates/`](./templates/):
- [SOC Investigation](./templates/soc-investigation.md) · [Digital Forensics](./templates/digital-forensics.md) · [Network Forensics](./templates/network-forensics.md) · [Threat Intelligence](./templates/threat-intelligence.md) · [Malware Analysis](./templates/malware-analysis.md) · [Penetration Testing](./templates/penetration-testing.md)

## Standards & Exclusions

- Raw packet captures, memory dumps, disk images, and live malware binaries are excluded via [`.gitignore`](./.gitignore).
- This repository remains **private** pending final publication approval.
