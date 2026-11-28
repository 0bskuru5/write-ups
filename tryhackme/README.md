# TryHackMe Write-Ups

Hands-on penetration testing, network exploitation, OSINT, and Blue Team / SIEM walkthroughs for TryHackMe rooms completed on [tryhackme.com/p/obskurus](https://tryhackme.com/p/obskurus).

Each write-up documents the full methodology—enumeration, exploitation or log investigation, privilege escalation, and defensive remediation—with an emphasis on clarity and reproducibility.

## Rooms (8 Featured)

| Room | Difficulty | Category | Key Techniques & Tools | Walkthrough |
|---|---|---|---|---|
| **Mr Robot CTF** | Medium | Web & Linux CTF | `nmap`, `robots.txt`, `fsocity.dic`, `wpscan`, WordPress theme shell, `john`, SUID `nmap --interactive` | [mr-robot.md](./mr-robot.md) |
| **Kenobi** | Easy | Network & Linux CTF | `smbclient`, NFS `/var` mount, ProFTPD 1.3.5 `mod_copy` (`SITE CPFR`/`CPTO`), SUID `PATH` hijacking | [kenobi.md](./kenobi.md) |
| **Vulnversity** | Easy | Web & Linux | `nmap`, `gobuster`, Burp Intruder upload bypass (`.phtml`), SUID `systemctl` escalation | [vulnversity.md](./vulnversity.md) |
| **Simple CTF** | Easy | Web & Linux CTF | `nmap`, `gobuster`, CMS Made Simple 2.2.8 (`CVE-2019-9053`), SSH (`2222`), `sudo vim` | [simple-ctf.md](./simple-ctf.md) |
| **Pickle Rick** | Easy | Web & Linux CTF | Source inspection, `gobuster`, `robots.txt`, command panel filter bypass, `sudo -l` | [pickle-rick.md](./pickle-rick.md) |
| **Blue** | Easy | Network & Windows | `nmap` NSE (`smb-vuln-ms17-010`), EternalBlue, `hashdump`, John the Ripper, SMBv1 hardening | [blue.md](./blue.md) |
| **OhSINT** | Easy | OSINT | `exiftool` metadata extraction, Twitter/X & GitHub pivoting, WiGLE BSSID lookup, HTML inspection | [ohsint.md](./ohsint.md) |
| **Splunk Basics — Did you SIEM?** | Medium | Blue Team & SOC | Splunk SPL, `web_traffic` & `firewall_logs` triage, anomalous user-agent detection, C2 analysis | [splunk-basics-aoc2025.md](./splunk-basics-aoc2025.md) |
