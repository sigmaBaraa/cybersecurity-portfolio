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

This repository organizes original cybersecurity investigations, forensic analyses, threat intelligence reports, malware reverse-engineering studies, security assessments, monitoring architectures, risk management case studies, network engineering designs, and reusable technical templates by **Al-Baraa Ghurab** (**Cybersecurity Professional**).

> **Note:** Each project directory provides a concise English executive summary (`README.md`) paired with the complete sanitized technical report in PDF format. My personal portfolio website is maintained separately at [baraaghurab.me](https://baraaghurab.me).

## Investigation & Project Index

### Penetration Testing
| Assessment | Focus & Key Tools | Summary & Report |
| --- | --- | --- |
| **Black-Box Penetration Testing (Targets A–C)** | Exposed `Apache Solr` (SSRF `CVE-2021-27905` / XSS), `Wazuh`, `OpenSSH` (`CVE-2018-15473`), `RabbitMQ` (`Nmap`, `Burp Suite`, `Metasploit`) | [README](./penetration-testing/black-box-penetration-testing/README.md) · [PDF](./penetration-testing/black-box-penetration-testing/Black_Box_Penetration_Testing_Report.pdf) |
| **Mobile & E-Wallet API Security Assessment (`Wallet A`)** | `OWASP API4:2023` OTP rate limiting &amp; `OWASP API3:2023` financial schema exposure (`Burp Suite`) | [README](./penetration-testing/mobile-api-ewallet-assessment/README.md) · [PDF](./penetration-testing/mobile-api-ewallet-assessment/Mobile_API_EWallet_Security_Assessment_Report.pdf) |

### SOC Investigations
| Investigation | Focus & Key Tools | Summary & Report |
| --- | --- | --- |
| **Windows EVTX Forensic Investigation** | `123` events across `9` EVTX extracts (`Hayabusa`, `Chainsaw`, `EvtxECmd`, `Sigma`) | [README](./soc-investigations/windows-evtx-forensic-investigation/README.md) · [PDF](./soc-investigations/windows-evtx-forensic-investigation/Windows_EVTX_Forensic_Investigation_Report.pdf) |
| **Windows Event Log IR Analysis (Hayabusa Triage)** | `272` EVTX files / `1,504` prioritized detections across `15+` lab hosts (`Hayabusa 3.9.0`, `PowerShell`) | [README](./soc-investigations/windows-event-log-ir-hayabusa/README.md) · [PDF](./soc-investigations/windows-event-log-ir-hayabusa/Windows_Event_Log_Incident_Response_Hayabusa.pdf) |

### Security Monitoring
| Project | Focus & Key Tools | Summary & Report |
| --- | --- | --- |
| **Suricata Network Security Monitoring with Elastic Stack** | Passive `Suricata` IDS (`eth0` &amp; PCAP) &rarr; `eve.json` &rarr; Docker `Filebeat` / `Elasticsearch` / `Kibana` | [README](./security-monitoring/suricata-elastic-stack-monitoring/README.md) · [PDF](./security-monitoring/suricata-elastic-stack-monitoring/Suricata_Network_Security_Monitoring_Elastic_Stack.pdf) |

### Digital & Network Forensics
| Investigation | Focus & Key Tools | Summary & Report |
| --- | --- | --- |
| **Windows Memory Forensics (`MemoryDump_Lab2`)** | `Volatility 3`, `Artifact Engine`, KeePass & Chrome SQLite recovery | [README](./digital-forensics/windows-memory-forensics/README.md) · [PDF](./digital-forensics/windows-memory-forensics/Memory_Forensics_Writeup.pdf) |
| **Network Case 5 — Phishing & Miuref/Boaxxe C2** | `Wireshark`, `dpkt`, PNG-masqueraded PE/PHP recovery, non-TLS C2 | [README](./digital-forensics/network-forensics-case5-miuref-delivery/README.md) · [PDF](./digital-forensics/network-forensics-case5-miuref-delivery/Case5_Network_Forensics_Report.pdf) |
| **Network Case 6 — LokiBot SMB & HTTP C2** | `Wireshark`, `Scapy`, `dpkt`, SMB gap reconstruction, `Suricata` | [README](./digital-forensics/network-forensics-case6-lokibot-smb-c2/README.md) · [PDF](./digital-forensics/network-forensics-case6-lokibot-smb-c2/Case6_Network_Forensics_Report.pdf) |
| **Network Case 7 — Mole Ransomware Redirect Chain** | `Wireshark`, `dpkt`, HTTP `302` / `Meta Refresh` / TLS SNI | [README](./digital-forensics/network-forensics-case7-mole-delivery/README.md) · [PDF](./digital-forensics/network-forensics-case7-mole-delivery/Case7_Network_Forensics_Report.pdf) |
| **Network Traffic Analysis — Disguised HTTP Payload (`wireshark.pcap`)** | `Wireshark`, `VirusTotal`, `PEStudio`, `DIE`, `Strings` (`savory[.]com[.]bd` / `Ztvfo.png`) | [README](./digital-forensics/network-traffic-analysis-http-payload/README.md) · [PDF](./digital-forensics/network-traffic-analysis-http-payload/Network_Traffic_Analysis_Report.pdf) |

### Threat Intelligence
| Investigation | Focus & Key Tools | Summary & Report |
| --- | --- | --- |
| **Lazarus Group (`G0032`) Threat Profile** | OSINT synthesis, `Operation Dream Job`, `SyncHole`, `MITRE ATT&CK` | [README](./threat-intelligence/lazarus-group-threat-profile/README.md) · [PDF](./threat-intelligence/lazarus-group-threat-profile/Lazarus_Group_Threat_Intelligence_Report.pdf) |
| **Fake Windows 11 Downloads Campaign** | Malvertising, TDS cloaking, `VirusTotal`, `Hybrid Analysis`, `ANY.RUN` | [README](./threat-intelligence/fake-windows11-downloads-campaign/README.md) · [PDF](./threat-intelligence/fake-windows11-downloads-campaign/Fake_Windows_11_Downloads_CTI.pdf) |

### Malware Analysis
| Investigation | Focus & Key Tools | Summary & Report |
| --- | --- | --- |
| **RustyBuer Loader (`6.exe`) Reverse Engineering** | `NSIS`, `7x XOR`, `AES-256-CBC`, `FLARE-VM`, `Cutter`, `RC4`, `YARA`/`Sigma` | [README](./malware-analysis/rustybuer-loader-analysis/README.md) · [PDF](./malware-analysis/rustybuer-loader-analysis/RustyBuer_Malware_Analysis_Report.pdf) |
| **Stage-0 Dropper (`000.exe`) & Injector (`werflt.exe`)** | `PEStudio`, `DIE`, `FLOSS`, `capa`, `Procmon`, `Ghidra`, `x32dbg`, `FakeNet-NG`, `YARA` | [README](./malware-analysis/werflt-stage0-dropper-injector/README.md) · [PDF](./malware-analysis/werflt-stage0-dropper-injector/Malware_Analysis_Stage0_Dropper_Injector_Report.pdf) |

### Risk Management & Governance
| Study | Focus & Frameworks | Summary & Report |
| --- | --- | --- |
| **stc Group Cybersecurity Risk Assessment** | Public-information case study: `12` assets, `12` risk scenarios, `18` controls, `RACI` &amp; `KRIs` (`ISO/IEC 27001`, `NCA ECC`) | [README](./risk-management/stc-cybersecurity-risk-assessment/README.md) · [PDF](./risk-management/stc-cybersecurity-risk-assessment/STC_Cybersecurity_Risk_Management_Report.pdf) |

### Network Engineering
| Design | Focus & Key Technologies | Summary & Report |
| --- | --- | --- |
| **Foody Company Enterprise Network Design** | Simulated 3-floor campus: `VLANs 10–80`, `Router-on-a-Stick`, `OSPFv2`, `DHCP`, `VTY` &rarr; `SSH` recommendation | [README](./network-engineering/foody-enterprise-network-design/README.md) · [PDF](./network-engineering/foody-enterprise-network-design/Foody_Enterprise_Network_Design_Report.pdf) |

## Reusable Write-Up Templates

Discipline-specific Markdown templates are maintained under [`templates/`](./templates/):
- [SOC Investigation](./templates/soc-investigation.md) · [Digital Forensics](./templates/digital-forensics.md) · [Network Forensics](./templates/network-forensics.md) · [Threat Intelligence](./templates/threat-intelligence.md) · [Malware Analysis](./templates/malware-analysis.md) · [Penetration Testing](./templates/penetration-testing.md)

## Standards & Exclusions

- Raw packet captures, memory dumps, disk images, and live malware binaries are excluded via [`.gitignore`](./.gitignore).
- Public reports undergo target anonymization, academic-metadata cleanup, and permanent redaction checks prior to publication.
