# Mobile & E-Wallet API Security Assessment

> **[Open Full Assessment Report (PDF)](./Mobile_API_EWallet_Security_Assessment_Report.pdf)** *(Sanitized API assessment report mapped to OWASP API Top 10 2023)*

## Overview
Sanitized black-box API security assessment report prepared by **Al-Baraa Ghurab** evaluating authentication throttling and API response data minimization on an anonymized financial application (**Target Application — Wallet A**).

## Objectives
- Test OTP and login endpoints for automated brute-force resilience and resource-consumption controls.
- Evaluate unauthenticated / invalid-user API responses for unnecessary internal financial schema disclosure.
- Document practical exploitation verification and layered OWASP-aligned remediation guidance.

## Tools & Technologies
- `Burp Suite` (`Proxy`, `Repeater`, `Intruder`)
- Standards Reference: `OWASP API Security Top 10 (2023)`

## Brief Methodology
1. Intercepted OTP and user-lookup API requests in `Burp Suite Proxy` and replayed randomized `UserID`/MSISDN payloads via `Intruder` (`100+` requests) and `Repeater`.
2. Evaluated server status codes, response timing, headers, CAPTCHA enforcement, and serialized JSON fields returned on unregistered-user errors.
3. Permanently redacted target IP addresses, endpoints, phone numbers (MSISDNs), and omitted empty checklist sections prior to publication.

## Key Findings
- **API4:2023 — Unrestricted Resource Consumption (`High`):** Unlimited OTP/login attempts succeeded with `HTTP 200 OK` across `100+` `Intruder` payloads without rate limiting (`429 Too Many Requests`), account lockout, throttling delays, or CAPTCHA challenges.
- **API3:2023 — Excessive Data Exposure (`Medium to High`):** Invalid or unauthenticated lookup requests returning `"ResCode": 8` consistently leaked internal financial property names (`Balance`, `Loan`, `Collections`, `InTransfers`, `OutTransfers`, `RecievedAccumelator`), aiding enumeration and BOLA chaining.
