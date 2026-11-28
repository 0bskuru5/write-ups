# Security Write-Ups

A collection of penetration testing, CTF, OSINT, and Blue Team / SOC investigation write-ups by **obskurus** ([GitHub](https://github.com/0bskuru5) · [TryHackMe](https://tryhackme.com/p/obskurus) · [CyberTalents](https://cybertalents.com/members/YOTHOR/profile)).

Each write-up is structured around **methodology and teaching clarity**: reconnaissance, root-cause exploitation or log analysis, privilege escalation, and defensive remediation.

---

## Platforms

| Platform | Focus Areas | Featured Write-Ups | Directory |
|---|---|---|---|
| **TryHackMe** | Web/API, Linux & Windows PrivEsc, OSINT, Splunk SIEM | 8 rooms (`Mr Robot CTF`, `Kenobi`, `Vulnversity`, `Simple CTF`, `Pickle Rick`, `Blue`, `OhSINT`, `Splunk Basics`) | [tryhackme/](./tryhackme/README.md) |

---

## Core Topics Covered

- **Offensive Security & CTFs:** Service enumeration (`nmap`, `gobuster`, `smbclient`), web vulnerabilities (file upload bypass, SQLi, WordPress exploitation), OSINT pivoting, and privilege escalation (`SUID`, `PATH` hijacking, `sudo` misconfigurations).
- **Blue Team & SOC Operations:** SIEM log triage in Splunk (SPL), anomalous user-agent detection, SQLi & C2 egress correlation, and detection engineering notes.
- **Defensive Remediation:** Practical hardening checklists and mitigation guidance included in every walkthrough.

---

## Repository Structure

```text
write-ups/
├── README.md
└── tryhackme/
    ├── README.md
    ├── mr-robot.md
    ├── kenobi.md
    ├── vulnversity.md
    ├── simple-ctf.md
    ├── pickle-rick.md
    ├── blue.md
    ├── ohsint.md
    └── splunk-basics-aoc2025.md
```

---

> **Disclaimer:** All write-ups in this repository document authorized lab environments and educational CTF challenges. Dynamic target flags are redacted where appropriate.
