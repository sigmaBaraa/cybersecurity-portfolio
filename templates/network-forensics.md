# Network Forensics Investigation: [Capture / Incident Name]

| Field | Value |
| --- | --- |
| **Case ID** | `NET-YYYY-NNN` |
| **Capture File** | `[capture-name.pcap]` |
| **Capture SHA-256** | `[SHA-256 hash]` |
| **Capture Window (UTC)** | `YYYY-MM-DD HH:MM:SS – HH:MM:SS UTC` |

## 1. Objectives & Scope
- **Investigation Objective:** `[Identify anomalous traffic, C2 channels, data exfiltration, or lateral movement]`
- **Traffic Scope:** `[Subnets, protocols, and capture point analyzed]`

## 2. Tools & Methodology
- **Tools Used:** `[e.g., Wireshark, TCPdump, tshark]`
- **Workflow:** `[Protocol hierarchy review -> endpoint/conversation profiling -> stream reconstruction -> payload extraction]`

## 3. Traffic Overview & Anomaly Discovery
- **Top Talkers & Protocols:** `[Summary of dominant protocols, ports, and unusual port/protocol mismatches]`
- **DNS / HTTP / TLS Observations:** `[Anomalous queries, suspicious User-Agents, self-signed or irregular JA3/certificates]`

```bash
# Example analysis filter used
tshark -r sample.pcap -Y "http.request || dns.flags.response == 0"
```

## 4. Deep Packet & Stream Analysis
- **Suspicious Flow Breakdown:** `[Stream IDs, source/destination pairs, reconstructed sessions, extracted objects]`
- **Payload / Exfiltration Evidence:** `[Redacted payload findings or file transfer hashes]`

## 5. Network Indicators & Timeline
| Timestamp (UTC) | Source -> Destination | Protocol / Port | Observation |
| --- | --- | --- | --- |
| `YYYY-MM-DD HH:MM:SS` | `10.0.0.10 -> 198[.]51[.]100[.]5` | `HTTPS / 443` | `[Beacon / payload fetch]` |

## 6. Conclusions & Network Remediation
- `[Summary of confirmed malicious or anomalous network activity]`
- `[Firewall/DNS blocking, IDS/IPS signature updates, and segmentation recommendations]`
