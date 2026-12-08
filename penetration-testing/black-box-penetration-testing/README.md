# Black-Box Penetration Testing Report (Sanitized)

> **[Open Full Sanitized Report (PDF)](./Black_Box_Penetration_Testing_Report.pdf)** *(24 pages — permanent target redactions applied across text and screenshots)*

## Overview
Sanitized black-box security assessment report prepared by **Al-Baraa Ghurab** covering reconnaissance, service enumeration, controlled non-destructive vulnerability verification, and remediation guidance across three exposed internet-facing target hosts (**Target A**, **Target B**, and **Target C**) spanning four distinct services (`Apache Solr`, `Wazuh Dashboard`, `OpenSSH`, and `RabbitMQ Management`).

## Objectives
- Discover exposed management and application interfaces through active port scanning and OSINT/banner enumeration.
- Validate security misconfigurations, authentication weaknesses, and input-handling flaws through controlled verification.
- Deliver prioritized short-term mitigations, long-term hardening actions, and cleanup/persistence monitoring guidance while permanently redacting all target identifiers and sensitive artifacts.

## Tools & Technologies
- `Nmap`, `Burp Suite`, `Metasploit Framework` (`auxiliary/scanner/ssh/ssh_enumusers`)
- `curl`, `jq`, `FOFA` / `Shodan` reconnaissance references
- Assessed technologies: `Apache Solr 8.7.0`, `Wazuh Dashboard`, `OpenSSH 7.6p1 Ubuntu 4`, `RabbitMQ Management 3.8.9`

## Brief Methodology
1. Conducted external service discovery (`Nmap`) and passive service banner lookups against anonymized Targets A, B, and C.
2. Verified unauthenticated API/UI exposure, timing-based account enumeration (`CVE-2018-15473`), SSRF (`CVE-2021-27905`), Stored XSS, and credential/broker configuration exposure using controlled non-destructive checks.
3. Permanently redacted all IP addresses, ASNs, callback hosts, credentials, hashes, internal queues, and third-party branding prior to publication.

## Key Findings
- **Target A — Apache Solr (`Critical`):** Unauthenticated `/replication` handler exposed `masterUrl` SSRF (`CVE-2021-27905`), while unencoded `/update` &rarr; `/select` API handling allowed Stored XSS (`High`).
- **Target A — RabbitMQ Management (`Critical`):** Management UI accessible via default `guest` context with exposed user lists, 968 queues, and `/api/definitions` credential hashes/topology exports.
- **Target B — Wazuh Dashboard (`High`):** Publicly exposed management interface accepting default/weak administrative credentials enabling full cluster, policy, API key, and user management access.
- **Target C — OpenSSH 7.6p1 (`High`):** Vulnerable to `CVE-2018-15473` username enumeration, allowing validation of `28` system accounts (`root`, `www-data`, etc.).
