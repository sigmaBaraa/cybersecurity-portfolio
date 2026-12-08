# Network Traffic Analysis & Disguised HTTP Payload Investigation (`wireshark.pcap`)

> **[Open Full Report (PDF)](./Network_Traffic_Analysis_Report.pdf)** *(Arabic — clean RTL formatting with all 15 original Wireshark, VirusTotal, PEStudio, DIE, and Strings screenshots preserved)*

## Overview
Digital and network forensics investigation prepared by **Al-Baraa Ghurab** analyzing a `919 KB` packet capture (`wireshark.pcap`, `1,049` packets over `301.924` seconds on `2023-01-06`) containing a disguised malicious file transfer masquerading as a PNG image (`Ztvfo.png`) over unencrypted HTTP.

## Objectives
- Characterize protocol distribution, active IPv4 endpoints, and dominant TCP conversations inside `wireshark.pcap`.
- Reconstruct the `DNS` &rarr; `TCP` &rarr; `HTTP` delivery chain and safely extract the transferred HTTP object without executing it.
- Validate the extracted payload's true nature statically using magic bytes, entropy, strings, and reputation intelligence.

## Tools & Technologies
- `Wireshark` (`Protocol Hierarchy`, `Endpoints`, `Conversations`, `Follow HTTP Stream`, `Export Objects`, `Expert Information`)
- Static & Reputation Triage: `VirusTotal`, `PEStudio`, `Detect It Easy (DIE)`, `findstr`, `strings64.exe`

## Brief Methodology
1. Verified packet capture hashes (`SHA-256: 204e689582e37a0a4164687dacbbc3fd0765e627b2a1bee0f7df744cc19f639d`) and analyzed protocol ratios (`99.0%` IPv4, `95.1%` TCP; HTTP accounting for `73.7%` of bytes).
2. Reconstructed stream `tcp.stream eq 0` from local host `192.168.1.27` resolving `savory[.]com[.]bd` (`45.56.99.101`) via local DNS `192.168.1.1` and requesting `GET /sav/Ztvfo.png`.
3. Extracted `Ztvfo.png` (`664,576` bytes) via `Export Objects` and inspected header bytes, entropy, type detection, and VirusTotal signatures statically.

## Key Findings
- **Disguised Payload Delivery:** Although served with `HTTP 200 OK` and `Content-Type: image/png`, `Ztvfo.png` begins with `1E 3C F8 64...` rather than the standard PNG signature (`89 50 4E 47 0D 0A 1A 0A`) and lacks `IHDR`/`IDAT` chunks.
- **High Entropy & Trojan Reputation:** `PEStudio` measured entropy at `7.682` (compressed/encrypted data), `DIE` reported `Unknown / NOEXEC` (`PNG [by extension]`), and `VirusTotal` flagged `11/62` detections (`Trojan`, `SHA-256: 90d977ca0a3331d78005912d2b191d26e33fa2c6ef17602d6173164ba83fd85e`).
- **Containment Recommendations:** Isolate `192.168.1.27` for memory/host triage, block `45.56.99.101` and `savory[.]com[.]bd`, deploy IoC hashes to EDR/SIEM, and inspect dynamic execution strictly inside an isolated sandbox.
