# Hi, I'm Graham Han 👋

PhD candidate in Natural Language Processing at **Queensland University of Technology**, Brisbane.
Security researcher with **13 published CVEs**; I build open-source tools for **security**, **networking** and **the web**, and I take photographs on the side.

[![Email](https://img.shields.io/badge/Email-XueMian888%40Gmail.com-D14836?logo=gmail&logoColor=white)](mailto:XueMian888@Gmail.com) [![Photography](https://img.shields.io/badge/Photography-p.zli.li-black?logo=camera&logoColor=white)](https://p.zli.li) [![Followers](https://img.shields.io/github/followers/xuemian168?label=Followers&logo=github)](https://github.com/xuemian168?tab=followers)

Open to collaborating on open-source security, networking and cloud projects.

## Featured projects

| Project | What it does | |
|---|---|---|
| **[android-locker](https://github.com/xuemian168/android-locker)** | Compare bootloader unlock, kernel source and warranty policies across Android manufacturers · [a.zli.li](https://a.zli.li) | ![stars](https://img.shields.io/github/stars/xuemian168/android-locker?style=flat-square&label=★) |
| **[domain-scanner](https://github.com/xuemian168/domain-scanner)** | Find available domain names in bulk — Go CLI and web UI, registry-accurate via RDAP · listed in [Awesome Go](https://github.com/avelino/awesome-go) · [zli.li](https://zli.li) | ![stars](https://img.shields.io/github/stars/xuemian168/domain-scanner?style=flat-square&label=★) |
| **[qqpet_automation](https://github.com/xuemian168/qqpet_automation)** | QQ Pet (retro) for macOS — reverse engineered, telemetry removed, auto-care CLI | ![stars](https://img.shields.io/github/stars/xuemian168/qqpet_automation?style=flat-square&label=★) |
| **[bazi-skill](https://github.com/xuemian168/bazi-skill)** | BaZi / Zi Wei charting skill for Claude Code and Codex, with true solar time | ![stars](https://img.shields.io/github/stars/xuemian168/bazi-skill?style=flat-square&label=★) |
| **[kuno](https://github.com/xuemian168/kuno)** | Multilingual blog CMS — Go backend, Next.js frontend, Docker deployment | ![stars](https://img.shields.io/github/stars/xuemian168/kuno?style=flat-square&label=★) |
| **[waterfall](https://github.com/xuemian168/waterfall)** | Photography portfolio platform with photo tools · [p.zli.li](https://p.zli.li) | ![stars](https://img.shields.io/github/stars/xuemian168/waterfall?style=flat-square&label=★) |

### Security research & tools

**13 CVEs** (plus one GitHub advisory) disclosed through coordinated vulnerability disclosure. Severity is the highest CVSS score published by NVD, the CNA or GitHub.

| Year | Product | Vulnerability | Severity (CVSS) | ID | Role |
|---|---|---|---|---|---|
| 2026 | OpenClaw | Zip Slip path traversal in tar extraction | 🔴 Critical 9.8 | [CVE-2026-28453](https://www.cve.org/CVERecord?id=CVE-2026-28453) | Reporter |
| 2026 | PDM | Code execution via project `.pdm-plugins` | 🟠 High 8.4 | [CVE-2026-47781](https://www.cve.org/CVERecord?id=CVE-2026-47781) | Reporter |
| 2026 | Ruijie EG105G-P | Command injection (diagnose `params.target`) | 🟠 High 8.3 | [CVE-2026-12197](https://www.cve.org/CVERecord?id=CVE-2026-12197) | Reporter |
| 2026 | GPAC MP4Box | Heap buffer overflow in NHML parsing | 🟠 High 7.8 | [CVE-2026-33144](https://www.cve.org/CVERecord?id=CVE-2026-33144) | Reporter |
| 2026 | New API | SQL LIKE wildcard injection DoS | 🟠 High 7.1 | [CVE-2026-25591](https://www.cve.org/CVERecord?id=CVE-2026-25591) | Reporter |
| 2026 | OpenClaw | Web fetch DoS via unbounded response parsing | 🟡 Medium 6.9 | [CVE-2026-28394](https://www.cve.org/CVERecord?id=CVE-2026-28394) | Reporter |
| 2026 | PDM | Symlink-following config writes | 🟡 Medium 6.8 | [CVE-2026-47763](https://www.cve.org/CVERecord?id=CVE-2026-47763) | Reporter |
| 2026 | GPAC MP4Box | Heap buffer overflow | 🟡 Medium | [GHSA-76gw-pgvh-hvq5](https://github.com/gpac/gpac/security/advisories/GHSA-76gw-pgvh-hvq5) | Reporter |
| 2025 | BookLore | Media API authentication bypass | 🟠 High 8.7 | [CVE-2025-62614](https://www.cve.org/CVERecord?id=CVE-2025-62614) | Reporter |
| 2025 | Liketea | SQL injection via `lng`/`lat` parameters | 🟠 High 7.5 | [CVE-2025-13121](https://www.cve.org/CVERecord?id=CVE-2025-13121) | Reporter |
| 2025 | ezbookkeeping | Nested JSON/XML import DoS | 🟡 Medium 6.5 | [CVE-2025-65519](https://www.cve.org/CVERecord?id=CVE-2025-65519) | Reporter |
| 2025 | EverShop | Order information IDOR | 🟡 Medium 6.3 | [CVE-2025-12919](https://www.cve.org/CVERecord?id=CVE-2025-12919) | Reporter |
| 2025 | Kuno | Stored XSS | 🟡 Medium 5.4 | [CVE-2025-61681](https://www.cve.org/CVERecord?id=CVE-2025-61681) | Maintainer, patch author |
| 2025 | Kuno | SSRF | 🟡 Medium 5.1 | [CVE-2025-61768](https://www.cve.org/CVERecord?id=CVE-2025-61768) | Maintainer, patch author |

**Security tools** (the CVE scanners cover vulnerabilities found by others):

- **[CVE-2025-30208](https://github.com/xuemian168/CVE-2025-30208)** — Scanner for Vite file-read vulnerabilities (CVE-2025-30208, CVE-2025-31125, CVE-2025-32395)
- **[CVE-2025-3248](https://github.com/xuemian168/CVE-2025-3248)** — Scanner for the Langflow CVE-2025-3248 vulnerability
- **[ollama_scanner](https://github.com/xuemian168/ollama_scanner)** — Find and interact with exposed Ollama services
- **[osDetector](https://github.com/xuemian168/osDetector)** — TCP/IP stack fingerprinting OS detection in Go, after nmap's approach

### Small web tools

- **[oi.zli.li](https://oi.zli.li)** — Reversible text obfuscation using only `O 0 I l` ([source](https://github.com/xuemian168/oi1))
- **[oui.zli.li](https://oui.zli.li)** — MAC address vendor lookup (OUI database)
- **[h.zli.li](https://h.zli.li)** — Hangzhou: a programming language written in the Hangzhou dialect ([source](https://github.com/xuemian168/hangzhou-lang))

## Certifications

- **Security** — Huawei ICT Certified Expert (HCIE) · NSFOCUS Security Consultant (NSSP-Solution) · NSFOCUS Security Engineer (NSSP-Service)
- **Cloud & networking** — Alibaba Cloud Architect (ACE) · Huawei Cloud Expert · Huawei Certified Routing & Switching Engineer (HCIP)
- **CTF** — Hack The Box Try CTF global rank 3rd (Nov 2025) · TryHackMe Hackfinity Battle 2025 global top 206

<details>
<summary>Certificates</summary>
<br>
<img src="https://github.com/user-attachments/assets/fc062d14-8ae6-4fb2-8957-ada4b0f702e3" alt="Alibaba Cloud ACE certificate" width="420"/>
<img src="https://github.com/user-attachments/assets/99b99860-fec7-4e89-9137-188e7b8e4b7b" alt="TryHackMe Hackfinity Battle 2025 certificate" width="420"/>
</details>

## Awards

- Hack The Box Try CTF — global rank 3rd (as of 11 Nov 2025)
- Judge's Choice, First Prize — QUT Photography Award 2025
- Shortlisted — UNESCO International Year of Quantum Science and Technology 2025 Photography Competition
- International Merit Student — Queensland University of Technology
- Huawei Cloud Outstanding Campus Ambassador — 2023, 2024 (Pioneer Youth)
- Huawei Cloud Annual Excellence Leadership Award — 2021
- Contracted photographer — Visual China

## GitHub stats

<div align="center">

<img src="https://github-readme-stats-fast.vercel.app/api?username=xuemian168&show_icons=true&theme=radical" alt="GitHub stats" height="165"/>
<img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=xuemian168&layout=compact&theme=radical" alt="Top languages" height="165"/>

</div>
