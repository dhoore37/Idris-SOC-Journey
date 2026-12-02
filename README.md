# Idris-SOC-Journey
# 🛡️ 90-Day SOC Analyst Portfolio

Welcome to my Security Operations Center (SOC) portfolio. Following my completion of the **Google Cybersecurity Certificate**, I built this repository to document my hands-on alert triage, homelab engineering, and incident response investigations during the **90-Day SOC Accelerator Program**.

## 🔧 Core Tools & Technologies
* **SIEM & EDR:** Splunk Enterprise, Microsoft Sentinel, Microsoft Defender XDR, Sysmon
* **Network & Packet Analysis:** Suricata, Zeek, Wireshark
* **Malware & OSINT Triage:** REMnux, FlareVM, VirusTotal, AbuseIPDB, Any.Run
* **Frameworks:** MITRE ATT&CK, Cyber Kill Chain, NIST Incident Response

## 🏗️ Homelab Architecture
* **[View Full Homelab Setup & Diagram](./01-Homelab-Architecture/README.md)**
* Built a virtualized SOC environment on Windows 11 Pro hosting Ubuntu Server (Splunk, Suricata, Zeek), Windows endpoints with Sysmon log forwarding, and isolated malware analysis VMs.

## 📂 Incident Investigation Reports

| Case # | Incident Type | Primary Tools Used | MITRE ATT&CK | Report Link |
| :--- | :--- | :--- | :--- | :--- |
| **01** | Phishing Email Triage | Email Headers, VirusTotal, Any.Run | T1566 (Phishing) | [Read Report](./02-Incident-Investigations/Case-01-Phishing-Analysis.md) |
| **02** | Suspicious Authentication | Splunk, Windows Event Logs / `auth.log` | T1110 (Brute Force) | *In Progress* |
| **03** | Endpoint Malware Execution | Splunk, Sysmon, FlareVM | T1059 (Command Execution) | *In Progress* |

## 🔍 Detection Queries & Cheat Sheets
* **[Splunk SPL Detection Library](./03-Detection-Rules-and-Queries/Splunk-SPL-Queries.md)** — Custom search queries for suspicious process creation, failed logins, and network anomalies.

## 📫 Connect With Me
* **LinkedIn:** [[Your LinkedIn URL]](https://www.linkedin.com/feed/foryou/?contentTrackingId=tvLqHV1dQT6C4Y18mK1luA%3D%3D&viewName=premium-nav-upsell-text&upsellOrderOrigin=Tracking%3Av1%3Apremium_nav_upsell_text%3ANav%3AIn-Product)
* **Certifications:** Google Cybersecurity Certificate
