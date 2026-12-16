# 🛠️ Vulnerability Mitigation Plans

[![CVSS](https://img.shields.io/badge/CVSS-v3.1-red)](https://www.first.org/cvss/)
[![ISO 27002](https://img.shields.io/badge/ISO/IEC-27002:2022-004880)](https://www.iso.org/standard/75652.html)
[![CIS](https://img.shields.io/badge/CIS_Controls-v8.1-1D3A5F)](https://www.cisecurity.org/controls)
[![NIST CSF](https://img.shields.io/badge/NIST-CSF_2.0-005EA2)](https://www.nist.gov/cyberframework)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-success)]()

> Closing the technical auditor's cycle: starting from the vulnerabilities detected with **Nessus** and **OpenVAS** ([Challenge 2](https://github.com/Cataliniwis/escaneo-vulnerabilidades-nessus-vs-openvas)) and manually exploited ([Challenge 1](https://github.com/Cataliniwis/pentest-web-rce-escalada-suid)), I wrote **7 mitigation plans** prioritized by severity, each with context, technical steps, validation, resources, framework mapping and residual risk.

> 🔒 Isolated lab in NAT mode. Generic IP addresses.

---

## 📋 Table of contents

- [Vulnerabilities addressed](#-vulnerabilities-addressed)
- [Structure of each plan](#-structure-of-each-plan)
- [Prioritization](#-prioritization)
- [Framework mapping](#-framework-mapping)
- [Mitigation plans](#-mitigation-plans)
- [Author](#-author)

---

## 🚨 Vulnerabilities addressed

| # | Vulnerability | Severity | CVSS | Treatment | Source |
|---|---|---|---|---|---|
| 1 | Ubuntu 16.04 — End of life (SEoL) | 🔴 Critical | 10.0 | Remediation | Nessus |
| 2 | RCE in `/ping/` — OS Command Injection | 🟠 High | 7.5 | Remediation | OpenVAS |
| 3 | Terrapin in SSH (CVE-2023-48795) | 🟡 Medium | 5.9 | Mitigation | Nessus |
| 4 | Anonymous FTP enabled | 🟡 Medium | 6.4 | Mitigation | OpenVAS |
| 5 | Cleartext HTTP (login without TLS) | 🟡 Medium | 4.8 | Remediation | OpenVAS |
| 6 | Weak MAC algorithms in SSH | 🟢 Low | 2.6 | Mitigation | OpenVAS |
| 7 | TCP Timestamps enabled | 🟢 Low | 2.6 | Mitigation | OpenVAS |

> **Remediation** = permanent fix (patch or replacement). **Mitigation** = a palliative measure that reduces the risk without removing the root cause.

---

## 📐 Structure of each plan

Each of the 7 plans follows the same professional format:

- **Name and CVE/identifier** · Severity and CVSS · Host/port · Base CWE
- **Framework mapping** (ISO/IEC 27002:2022, CIS Controls v8.1, NIST CSF 2.0, OWASP Top 10)
- **Context** — why it matters
- **Type of solution** — remediation or mitigation
- **Technical steps** — concrete commands
- **Validation** — how to confirm the measure worked (repeat the scan)
- **Resources required** — time, personnel, tools
- **Residual risk**

---

## 🎯 Prioritization

```mermaid
flowchart TD
    A["Plan 1 · Update the OS<br/>(prerequisite for everything else)"] --> B[Plan 2 · Fix the RCE<br/>urgent and independent]
    B --> C["Plans 3-5 · Medium severity<br/>Terrapin · FTP · HTTP without TLS"]
    C --> D[Plans 6-7 · Low risk<br/>SSH MAC · TCP Timestamps]
```

1. **Unsupported Ubuntu 16.04** is the prerequisite: without a patched OS, every other mitigation sits on an insecure base.
2. The **RCE in `/ping/`** is urgent and independent of the OS update.
3. The **medium-severity** ones (unauthorized access or *man-in-the-middle*) are resolved in the short term.
4. The **low-risk configurations** can go to the medium term with no operational impact.

---

## 📚 Framework mapping

Each plan links to recognized frameworks, for example:

| Vulnerability | ISO/IEC 27002:2022 | CIS v8.1 | NIST CSF 2.0 | Others |
|---|---|---|---|---|
| Unsupported OS | 8.8 Vulnerability management | Control 2 | ID.AM-2 / PR.IP-12 | CWE-1104 |
| RCE `/ping/` | 8.28 Secure coding | Control 16 | PR.IP-2 / DE.CM-8 | OWASP A03:2021 · CWE-78 |
| Terrapin SSH | 8.20 / 8.24 | Control 12 | PR.DS-2 | CVE-2023-48795 · CWE-354 |
| Anonymous FTP | 8.3 / 5.17 | Control 6 | PR.AC-1 | CWE-306 |
| HTTP without TLS | 8.24 / 5.14 | Control 3.10 | PR.DS-2 | OWASP A02:2021 · CWE-319 |

---

## 📄 Mitigation plans

The full document with the 7 plans, including all their fields, is in:

📁 [`planes/`](./planes) — one Markdown file per plan.

**Examples of technical steps:**

- **Plan 1 (OS):** snapshot → evaluate `do-release-upgrade` → migrate to Ubuntu 22.04/24.04 LTS → `unattended-upgrades`.
- **Plan 2 (RCE):** remove `/ping/` or rewrite it with `filter_var($ip, FILTER_VALIDATE_IP)` and `escapeshellarg()`; `disable_functions` in `php.ini`; ModSecurity.
- **Plan 5 (HTTP without TLS):** `a2enmod ssl`, certificate, 301 redirect to HTTPS and an HSTS header.

---

## 👩‍💻 Author

**Catalina Rebolledo Rojas** · [@Cataliniwis](https://github.com/Cataliniwis)

*Red Team Diploma — Security Auditing, Challenge 3* · 2026

**Related work:** [Challenge 1 — Web pentest](https://github.com/Cataliniwis/pentest-web-rce-escalada-suid) · [Challenge 2 — Nessus vs. OpenVAS](https://github.com/Cataliniwis/escaneo-vulnerabilidades-nessus-vs-openvas)

---

## 📄 License

This project is distributed under the MIT License. See [LICENSE](./LICENSE).

---

> ⚠️ **Disclaimer:** academic work in an isolated, controlled lab, in line with the diploma's ethical framework and Chile's Law 21.459 of 2022 on computer crime. IP addresses and any sensitive data were replaced.
