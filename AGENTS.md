# Repository Maintenance Guidelines (`cybersecurity-portfolio`)

## 1. Visual Identity & Professional Title

- **Design Direction:** Match the `sigmaBaraa` profile's Modern Professional (75%) + Cyber Terminal (25%) identity (`#0a101a`, `#0f172a`, `#131e30`, `#38bdf8`, `#4ade80`).
- **Official Professional Title:** Always use **Cybersecurity Professional** across `README.md`, `assets/banner.svg`, metadata, and write-ups. Keep **Security Engineering** strictly as a technical focus area, not a claimed job title.
- **Portfolio Separation:** This repository stores technical investigations, case studies, security assessments, and write-ups; it is distinct from the personal website at `https://baraaghurab.me`.

## 2. Adding Case Studies, Write-Ups & Templates

- **Use Discipline Templates:** Base new write-ups on the tailored templates in `templates/` (`soc-investigation.md`, `digital-forensics.md`, `network-forensics.md`, `threat-intelligence.md`, `malware-analysis.md`, `penetration-testing.md`) rather than forcing identical sections across unrelated disciplines.
- **Authentic Work Only:** Never publish placeholder/empty case studies as completed work, and never invent findings, timestamps, hashes, credentials, or screenshots.
- **Category Navigation:** When adding a completed write-up inside `soc-investigations/`, `digital-forensics/`, `threat-intelligence/`, `malware-analysis/`, or `penetration-testing/`, update the root `README.md` index table and category status accurately.

## 3. Sanitization, Privacy & Proprietary Material Rules

- **Authorized Environments Only:** Publish only work from authorized labs or approved assessments.
- **Mandatory Redaction & Defanging:** Defang all malicious URLs/IPs/domains (`hxxp`, `[.]`), redact internal hostnames, client identities, real credentials, and personal information before committing.
- **Binary & Dump Restrictions:** Never commit raw PCAPs, disk/memory dumps, live malware binaries, or `.env`/key files (enforced by `.gitignore`). Never publish proprietary or confidential training/exam materials.

## 4. Git Workflow, Verification & Publication Controls

- **Privacy-Safe Commit Identity:** Keep repo-local Git identity configured to `Al-Baraa Ghurab <220933600+sigmaBaraa@users.noreply.github.com>`.
- **Safe Remote Sync:** Check `git fetch origin` and `git status` before pushing; never force-push or rewrite published history without explicit approval.
- **Pre-Push Checks:** Run `gitleaks dir . --no-banner --redact` and `gitleaks git . --no-banner --redact`, verify relative Markdown/asset links, validate SVG XML if modified, and preserve `LICENSE` and `ATTRIBUTION.md`.
- **Private-by-Default Rule:** Keep `sigmaBaraa/cybersecurity-portfolio` **PRIVATE** until real case studies have been added, sanitized, reviewed, and explicitly approved for public release.
