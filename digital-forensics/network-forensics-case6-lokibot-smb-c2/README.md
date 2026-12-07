# Network Forensics Investigation — Case 6: LokiBot SMB Transfer & HTTP C2

> **[Open Full Original Report (PDF)](./Case6_Network_Forensics_Report.pdf)** *(Arabic — original packet captures, protocol offsets, timelines, and Suricata rule preserved)*

## Overview & Scenario
Network forensics investigation of `case6-part1.pcap` (`926,390` bytes, `1,433` packets, `2017-12-13 03:06:01–03:08:26 UTC`), capturing Windows host `HIGHASAKITE-PC` (`10.12.13.101`, user `benjamin.franklin`) retrieving an executable over external SMB and communicating with an external HTTP C2 server.

## Investigation Objectives
- Trace external SMB1 authentication and file-transfer traffic and reconstruct the complete executable payload across packet capture gaps.
- Decode LokiBot binary HTTP POST messages (`0x27` exfiltration and `0x28` C2 polling) and quantify C2 beaconing intervals.
- Author a targeted Suricata signature for network detection.

## Tools Used
- `Wireshark`, `TShark`, `capinfos`, `Python 3.12` (`Scapy`, `dpkt`, `pefile`, `hashlib`)

## Brief Methodology
1. Filtered `tcp.stream == 0` (`SMB1`), `frame.number == 10` (`NTLM`), `http.request`, and `http.response.code == 404`.
2. Correlated `MID`, `FID`, and read-offset headers across `37` SMB Read responses to fill `19` missing-byte gaps (`103,277` bytes).
3. Stripped `246`-byte HTTP headers from five `POST` streams and parsed Little-Endian LokiBot binary framing.

## Key Findings
- **Complete `ap2.exe` Reconstruction:** Rebuilt the full `286,720`-byte `PE32 x86` binary (`SHA-256: 9cdbdc5b917a4e8be41b8ec3fee3a59d2aafd5303857f43a61cd36bcae874cd7`) retrieved from `185[.]45[.]192[.]7:445` (`Guest` SMB1 session), matching published LokiBot hashes.
- **LokiBot HTTP Protocol (`185[.]82[.]202[.]75`):** Observed two `0x27` host-telemetry POSTs (`HIGHASAKITE-PC`, `benjamin.franklin`, OS `6.1`, `1280x720`; credential-length offsets `0x009D` and `0x00E0` were `0`) followed by three `0x28` C2 polling beacons at ~`60.62s` intervals to `/~zadmin/ap2/mime.php` (`User-Agent: Mozilla/4.08 (Charon; Inferno)`), all returning `HTTP 404`.
- **Detection Output:** Produced a `Suricata` HTTP rule matching the `POST` method, URI path, and `Charon; Inferno` User-Agent.
