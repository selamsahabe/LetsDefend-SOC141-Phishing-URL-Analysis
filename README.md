# LetsDefend-SOC141-Phishing-URL-Analysis
LetsDefend SOC141 - Phishing URL Detected Write-up

## 🚨 Alert Overview

An automated High-severity proxy alert was triggered because a corporate host successfully reached out to an external domain flagged as an active phishing landing page.

### 📊 Incident Metrics

| Field | Value |
| :--- | :--- |
| **Alert ID / Event ID** | 86 |
| **Rule Name** | SOC141 - Phishing URL Detected |
| **Severity** | High |
| **Category** | Proxy / Phishing |
| **Target User** | `ellie` |
| **Source Host** | `EmilyComp` (`172.16.17.49`) |
| **Destination Domain** | `mogagrocol.ru` (`91.189.114.8`) |
| **Device Action** | Allowed |
| **MITRE ATT&CK** | [T1566 - Phishing](https://mitre.org) |

---

## 🔍 Log Investigation & Traffic Analysis

Since the perimeter security control logged the device action as **Allowed**, this meant the connection was not blocked, requiring an immediate manual verification of the traffic.

### 📌 Attack Vector & Footprint
By correlating the proxy and firewall logs, the user interaction details were identified:
* **Request URL:** `http://mogagrocol.ru/wp-content/plugins/akismet/fv/index.php?email=ellie@letsdefend.io`
* **User-Agent:** `Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/79.0.3945.88 Safari/537.36`

### 🛑 Evidence of Compromise (Why it was True Positive)
1. **Malicious Verification:** Running the destination domain/URL against threat intelligence databases and [VirusTotal](https://virustotal.com) confirmed it was an active credential-harvesting phishing page tailored with the user's email parameter (`ellie@letsdefend.io`).
2. **Successful Access:** The logs clearly showed that user `ellie` loaded the link from `EmilyComp`, meaning the user was successfully exposed to the phishing infrastructure.

---

## 💡 Lessons Learned & Playbook Logic (My Thought Process)

* **High-Severity Triage:** When a phishing link status is `Allowed` and confirmed `Accessed`, time is critical. Waiting for secondary payloads or credential submissions can lead to a full domain account takeover.
* **Containment First:** Immediate network isolation of the affected workstation is mandatory to prevent potential token theft, session hijacking, or lateral movement.

---

## 🎯 Remediation & Incident Response Actions

I successfully resolved the case with a **100% Playbook Score (10/10)** by performing the following core containment steps:

* **Host Isolation:** Immediately isolated `EmilyComp` (`172.16.17.49`) from the corporate network to contain the workstation and prevent further interaction or callback behavior.
* **IOC Blocklisting:** Extracted the malicious domain `mogagrocol.ru` and its resolved IP `91.189.114.8`, pushing them into our perimeter firewall and proxy blocklists.

**Final Status:** True Positive | Host Isolated | IOCs Blocked.
