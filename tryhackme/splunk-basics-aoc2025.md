# TryHackMe: Splunk Basics — Did you SIEM? (Advent of Cyber 2025)

| Field | Details |
|---|---|
| **Platform** | [TryHackMe](https://tryhackme.com/room/splunkforloganalysis-aoc2025-x8fj2k4rqp) |
| **Author** | obskurus ([tryhackme.com/p/obskurus](https://tryhackme.com/p/obskurus)) |
| **Difficulty** | Medium |
| **Category** | Blue Team / SOC Log Analysis |
| **Topics** | SIEM Triage, Splunk SPL, Web Attack Correlation, SQLi & C2 Beacon Detection |
| **Tools** | Splunk Enterprise, Search Processing Language (SPL) |

---

## Table of Contents
1. [Scenario & Data Sources](#1-scenario--data-sources)
2. [Step 1: Identifying Anomalous User-Agents & Attacker IP](#2-step-1-identifying-anomalous-user-agents--attacker-ip)
3. [Step 2: Pinpointing the Peak Attack Window](#3-step-2-pinpointing-the-peak-attack-window)
4. [Step 3: Detecting Automated SQL Injection & Path Traversal](#4-step-3-detecting-automated-sql-injection--path-traversal)
5. [Step 4: Correlating Firewall Logs for Web Shell & C2 Activity](#5-step-4-correlating-firewall-logs-for-web-shell--c2-activity)
6. [SOC Analyst Takeaways & Detection Rules](#6-soc-analyst-takeaways--detection-rules)

---

## 1. Scenario & Data Sources

Following a suspected web server compromise at *The Best Festival Company*, logs are pre-ingested into Splunk under `index=main` across two primary sourcetypes:
- `web_traffic` — HTTP access logs (`client_ip`, `user_agent`, URI, query parameters, status codes)
- `firewall_logs` — Perimeter network flow records (source/destination IPs, actions, bytes transferred)

---

## 2. Step 1: Identifying Anomalous User-Agents & Attacker IP

Automated scanners and exploitation frameworks typically leave non-browser `user_agent` strings. Filter out standard browser traffic to surface automated tooling:

```spl
index=main sourcetype=web_traffic user_agent!=*Mozilla* user_agent!=*Chrome* user_agent!=*Safari* user_agent!=*Firefox*
| stats count by client_ip, user_agent
| sort -count
```

### Finding
- **Primary Attacker IP:** `198.51.100.55`
- **Tooling Signature:** Automated SQL injection user-agent strings (including `Havij`) appear in high volume from `198.51.100.55`.

---

## 3. Step 2: Pinpointing the Peak Attack Window

Use `timechart` to aggregate daily event counts and isolate when the attack occurred:

```spl
index=main sourcetype=web_traffic
| timechart span=1d count
| sort -count
```

### Finding
- **Peak Attack Date:** `2025-10-12` shows a clear traffic spike corresponding to automated enumeration and exploitation activity.

---

## 4. Step 3: Detecting Automated SQL Injection & Path Traversal

Pivot specifically on the attacker IP (`198.51.100.55`) and inspect requested URIs and payloads:

```spl
index=main sourcetype=web_traffic client_ip="198.51.100.55"
| table _time, method, uri_path, uri_query, status, user_agent
| sort _time
```

Look for attack progression indicators:
1. **Reconnaissance & Path Traversal:** Probing sensitive files and directory traversal patterns (`../`).
2. **Time-Based Blind SQL Injection:** Payloads such as `id=1 AND SLEEP(5)--` driven by `Havij`.
3. **Web Shell Upload / Execution:** Requests targeting newly created executable endpoints returning `200 OK`.

---

## 5. Step 4: Correlating Firewall Logs for Web Shell & C2 Activity

Pivot to `firewall_logs` to determine whether the compromised web server initiated outbound Command-and-Control (C2) connections or data exfiltration toward `198.51.100.55`:

```spl
index=main sourcetype=firewall_logs (src_ip="198.51.100.55" OR dest_ip="198.51.100.55")
| stats sum(bytes_out) as total_bytes_out, count by src_ip, dest_ip, dest_port, action
| sort -total_bytes_out
```

By correlating HTTP compromise timestamps in `web_traffic` with outbound `ALLOWED` flows and byte counts in `firewall_logs`, the analyst confirms post-exploitation C2 communication and scopes the incident timeline for containment.

---

## 6. SOC Analyst Takeaways & Detection Rules

* **Detect Non-Browser Tooling Early:** Build scheduled Splunk alerts for high-frequency requests matching known scanner/SQLi signatures (`Havij`, `sqlmap`, `nikto`, `ffuf`) or missing standard `User-Agent` headers.
* **Correlate Web + Network Telemetry:** Never triage `web_traffic` in isolation—always check egress `firewall_logs` around suspicious `200`/`500` HTTP bursts to catch reverse shells, web shells, and C2 beaconing.
* **WAF & Input Validation:** Enforce parameterized SQL queries server-side and deploy WAF rules blocking time-based SQLi (`SLEEP(`, `BENCHMARK(`) and path traversal sequences.
