# Threat Intelligence Report: [Topic / Campaign / Actor]

| Field | Value |
| --- | --- |
| **Report ID** | `CTI-YYYY-NNN` |
| **Date** | `YYYY-MM-DD` |
| **TLP** | `[TLP:CLEAR / TLP:GREEN / TLP:AMBER]` |
| **Confidence Level** | `[High / Moderate / Low]` |
| **Subject** | `[Threat Actor / Campaign / Malware Family / Vulnerability]` |

## 1. Bottom Line Up Front (BLUF)
`[Concise 3–5 sentence intelligence summary covering what changed, who/what is affected, confidence assessment, and recommended defensive action.]`

## 2. Scope & Collection Sources
- **Intelligence Scope:** `[Timeframe, target sectors/technologies, and analytical focus]`
- **Sources & Tools:** `[Open-source advisories, VirusTotal, Shodan, sandbox telemetry, OSINT platforms]`

## 3. Threat Context & Adversary TTPs
- **Delivery & Execution Tradecraft:** `[Initial access vectors, staging, persistence, and evasion patterns]`
- **Infrastructure Patterns:** `[Hosting characteristics, ASN trends, domain conventions]`

### MITRE ATT&CK Mapping
| Tactic | Technique | ID | Context |
| --- | --- | --- | --- |
| `[Tactic]` | `[Technique]` | `TXXXX` | `[How observed]` |

## 4. Actionable Indicators (Defanged)
- **Domains / URLs:** `malicious-example[.]tld`
- **IP Addresses:** `203[.]0[.]113[.]45`
- **File Hashes (SHA-256):** `[64-char hex]`

## 5. Detection Opportunities
```yara
/* Optional YARA or SIEM hunting logic */
```

## 6. Defensive Recommendations & Assessment Limitations
- `[Prioritized defensive controls mapped to observed TTPs]`
- `[Analytical gaps, attribution caveats, and confidence rationale]`
