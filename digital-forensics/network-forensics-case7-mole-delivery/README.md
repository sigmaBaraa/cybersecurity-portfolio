# Network Forensics Investigation — Case 7: Mole Ransomware Redirect Chain

> **[Open Full Original Report (PDF)](./Case7_Network_Forensics_Report.pdf)** *(Arabic — original HTTP/HTML evidence, SNI inspection, and timeline preserved)*

## Overview & Scenario
Network forensics investigation of `case7-part1.pcap` (`466,845` bytes, `629` packets, `2017-04-11 17:08:55–17:10:55 UTC`) capturing client host `10.4.11.102` traversing a multi-stage phishing redirection chain to a spoofed `Microsoft Word Online` lure linked to a Mole Ransomware campaign.

## Investigation Objectives
- Reconstruct DNS, HTTP redirect, gzipped HTML, and TLS SNI events from packet capture data.
- Recover the embedded lure page and payload hosting reference statically without visiting live URLs.
- Define evidentiary limits between confirmed network delivery and unverified host encryption.

## Tools Used
- `Wireshark`, `Python 3.12` (`dpkt`, `gzip`, `hashlib`)

## Brief Methodology
1. Extracted DNS queries and TCP HTTP streams via `dpkt`, decompressing gzipped HTTP bodies to inspect HTML content.
2. Examined TLS `Client Hello` SNI fields to correlate post-lure encrypted connections with extracted download URLs.
3. Cross-referenced observed indicators against published April 2017 `SANS ISC` and `Unit 42` campaign reporting.

## Key Findings
- **Two-Stage Redirect Chain:** Client accessed `uspsyvponyfu63[.]ideliverys[.]com/ysiwc47537447` (`47[.]91[.]88[.]133`), received `302` -> `404.html`, and parsed a `<meta http-equiv="Refresh">` redirect to `digitalecosystems[.]com/wp-content/plugins/counter/1.htm` (`194[.]30[.]251[.]100`).
- **Spoofed Word Online Lure:** `1.htm` mimicked `Microsoft Word Online - info.docx`, prompting an alleged plugin download from `hxxps://docs[.]google[.]com/uc?export=download&id=0Bxi0Ijyj-GyERDAtd2xaSXo2bHc`.
- **TLS Payload Handoff:** `15s` later, TLS SNI logs confirmed connections to `docs.google.com` and `doc-10-4o-docs.googleusercontent.com` (`385,496` bytes transferred; host execution/encryption cannot be verified from PCAP alone).
