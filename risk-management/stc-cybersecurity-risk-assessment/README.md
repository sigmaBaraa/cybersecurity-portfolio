# Cybersecurity Risk Management Report for stc Group

> **[Open Full Case Study Report (PDF)](./STC_Cybersecurity_Risk_Management_Report.pdf)** *(19 pages — public-information risk assessment, asset inventory, risk matrix, 18 controls, RACI, KRIs, and references)*

## Overview
Independent cybersecurity risk management case study prepared by **Al-Baraa Ghurab** evaluating enterprise cyber risks, critical assets, treatment strategies, governance roles, and Key Risk Indicators (KRIs) relevant to a national telecommunications and digital services provider (**stc Group**).

> **Independence & Scope Disclaimer:** This assessment is based strictly on publicly available corporate disclosures (e.g., stc 2024 Annual Report), sector threat intelligence (`ENISA`, `GSMA`, `NSA/CISA/FBI`), and hypothetical risk assumptions. It is **not** an internal audit, penetration test, compliance certification, or affiliation with stc Group.

## Objectives
- Identify and classify high-criticality telecommunications, digital platform, cloud, identity, and third-party assets (`A1`–`A12`).
- Map sector threat scenarios (`T1`–`T10`) and evaluate `12` inherent-risk scenarios (`R1`–`R12`) using a `1–25` likelihood-by-impact matrix.
- Propose risk treatment strategies, `18` practical technical/governance controls (`C1`–`C18`), a RACI responsibility model, and continuous KRI monitoring cadence.

## Frameworks & References
- `ISO/IEC 27001:2022` ISMS risk management alignment · Saudi `NCA ECC 2-2024` governance context
- Threat & Hardening References: `ENISA Threat Landscape 2024`, `GSMA Mobile Telecom Security Landscape 2024`, `NSA / CISA / FBI` Communications Infrastructure Guidance, stc Annual Report 2024 public disclosures

## Key Outcomes
- **Critical Inherent Risks (`Score 20`):** Service availability / DDoS attacks (`R1`), customer/subscriber data breaches (`R2`), phishing-driven credential compromise (`R3`), and privileged account or core network device compromise (`R4`).
- **Layered Treatment & Controls:** Prioritizes identity and privileged access management (`PAM`, phishing-resistant `MFA`), telecom network segmentation and device hardening, DDoS scrubbing/WAF, centralized SOC/SIEM logging, immutable backups, third-party assurance, and quarterly residual risk reviews.
