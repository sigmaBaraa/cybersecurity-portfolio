# Network Forensics Investigation — Case 5: Phishing Delivery & Miuref/Boaxxe C2

> **[Open Full Original Report (PDF)](./Case5_Network_Forensics_Report.pdf)** *(Arabic — original Wireshark captures, packet evidence, timelines, and IoC tables preserved)*

## Overview & Scenario
Network forensics investigation of six PCAP captures (`case5-part1.pcap`–`part6.pcap`) and six phishing `.eml` files centered on Windows host `Chevotarevich-PC` (`172.16.1.126`, `2016-07-05` to `2016-07-06 UTC`), tracing an infection chain from email attachment delivery through multi-stage payload staging and C2 communication.

## Investigation Objectives
- Reconstruct the phishing delivery vector and safely decode obfuscated JavaScript/PHP attachments without execution.
- Recover HTTP-delivered payloads, verify MIME/header spoofing, and map outbound C2 and automated network traffic.
- Compile an evidence-backed UTC timeline, MITRE ATT&CK mapping, and IoC inventory.

## Tools Used
- `Wireshark`, `Python 3.12` (`dpkt`, `email`, `zipfile`, `re`, `base64`, `gzip`, `pefile`, `hashlib`)

## Brief Methodology
1. Verified MD5/SHA-256 hashes across all 13 original PCAP/EML/CSV assets (`case5-part1.pcap`: `9,130` packets, `6,400,374` bytes).
2. Extracted `FedEx_ID_00000611231.doc.js` statically and reassembled `958` obfuscated chunks without calling `eval`.
3. Reassembled TCP/HTTP streams from `184[.]107[.]174[.]122`, `185[.]118[.]67[.]195`, and `136[.]243[.]110[.]83`, inspecting extracted PE32 headers and PHP source statically.

## Key Findings
- **Spoofed Phishing & Double-Extension Script:** `case5-email4.eml` delivered a `.doc.js` dropper hidden inside a ZIP archive.
- **PNG-Masqueraded Payloads:** Five `GET /counter/?...&rnd=01..05` responses returned `Content-Type: image/png` while delivering four `Windows PE32` binaries (`a1.exe`, `a2.exe`, `a.exe`, `php4ts.dll`) and `a.php` (containing repeating XOR `.crypted` logic alongside a `0.45810 BTC` ransom-note generator).
- **Miuref/Boaxxe C2 & Ad-Fraud Traffic:** Identified `winsrw[.]com` DNS queries, encoded `HTTP` traffic to `185[.]118[.]67[.]195`, two non-TLS binary sessions to `136[.]243[.]110[.]83:443`, outbound `TCP SYN` fan-out (`62` SYNs to `59` IPs), and `VIEWAD`/`imp` ad requests.
