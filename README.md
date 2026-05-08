# 🔍 Network Traffic Analysis Using Wireshark & Zeek

<div align="center">

![Security](https://img.shields.io/badge/Domain-Cybersecurity-red?style=for-the-badge&logo=shield&logoColor=white)
![Wireshark](https://img.shields.io/badge/Tool-Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Zeek](https://img.shields.io/badge/Tool-Zeek-00457C?style=for-the-badge&logoColor=white)
![Kali Linux](https://img.shields.io/badge/OS-Kali_Linux-557C94?style=for-the-badge&logo=kali-linux&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

> **Detecting real-world cyber threats through packet-level and behavioral network analysis in a controlled lab environment.**

</div>

---

## 📌 Project Overview

This project explores how **Wireshark** and **Zeek** can be used together to monitor network traffic, detect anomalies, and identify potential cyber threats — all within a simulated lab environment.

Threats like **port scanning**, **SSH brute force attacks**, **DNS tunneling**, and **protocol anomalies** were simulated and successfully detected using a combination of packet-level inspection (Wireshark) and behavioral log analysis (Zeek).

| 👤 Author | Prabhat Kumar Yadav |
|---|---|
| 🏫 Institution | United College of Engineering & Research, Prayagraj (AKTU) |
| 🧑‍🏫 Supervisor | Mr. Ayush Kumar |
| 📅 Date | August 2025 |
| 🎓 Program | IBM PBEL Cybersecurity Virtual Internship |

---

## 🎯 Objectives

- Capture and analyze live network traffic in a lab environment
- Detect suspicious patterns, protocol anomalies, and indicators of compromise (IoCs)
- Understand how Wireshark and Zeek complement each other in threat detection
- Document findings and recommend mitigation strategies

---

## 🧰 Tools & Technologies

| Tool | Purpose |
|---|---|
| **Wireshark** | GUI-based packet capture & protocol-level analysis |
| **Zeek (Bro)** | Network behavior analysis & structured log generation |
| **Nmap** | Port scan simulation |
| **Kali Linux** | Attack simulation environment |
| **Virtual Machines** | Isolated lab network setup |

---

## 🏗️ Lab Setup

```
[ Attacker VM ] ──────┐
                       ├──── [ Virtual Switch / Mirrored Port ] ──── [ Monitoring System ]
[ Victim VM ]  ───────┘                                              (Wireshark + Zeek)
```

- Virtual machines configured to simulate a client-server network
- Traffic generated via: web browsing, file transfers, SSH login attempts, simulated attacks
- Monitoring system captured all traffic from a mirrored virtual switch port

---

## ⚙️ Methodology

### Step 1 — Environment Setup
Installed and configured **Wireshark** and **Zeek** on the monitoring VM. Set up isolated network with attacker and victim machines.

### Step 2 — Traffic Capture
Captured live packets from the virtual switch using Wireshark's live capture mode, while Zeek ran in parallel generating structured logs.

### Step 3 — Attack Simulation
Simulated the following threats:
- 🔴 **Port Scanning** — using `Nmap`
- 🔴 **SSH Brute Force** — repeated failed login attempts
- 🔴 **DNS Tunneling** — crafted DNS queries with unusually long subdomains
- 🔴 **HTTP Anomalies** — malformed packets and suspicious requests

### Step 4 — Analysis
| Tool | What Was Analyzed |
|---|---|
| Wireshark | TCP flags, SYN floods, malformed packets, protocol anomalies |
| Zeek | `conn.log`, `ssh.log`, `dns.log`, `weird.log`, `notice.log` |

---

## 🚨 Threats Detected

### 🔎 1. Port Scanning
- **Tool:** Wireshark + Nmap logs
- **How detected:** High volume of SYN packets targeting multiple ports in rapid succession
- **IoC:** Multiple half-open TCP connections (SYN without ACK response)

### 🔎 2. SSH Brute Force Attack
- **Tool:** Zeek `ssh.log`
- **How detected:** Repeated failed authentication attempts from a single source IP
- **IoC:** High frequency of `auth_attempts` with `success = false`

### 🔎 3. DNS Tunneling
- **Tool:** Zeek `dns.log`
- **How detected:** Unusually long subdomain strings in DNS queries — a classic data exfiltration technique
- **IoC:** DNS query lengths far exceeding normal thresholds

### 🔎 4. Protocol Anomalies
- **Tool:** Wireshark
- **How detected:** TCP retransmissions, out-of-order packets, malformed HTTP headers
- **IoC:** Packet flags inconsistent with normal communication patterns

---

## 📊 Key Findings

```
✅ Port scan detected       → Source IP flagged, SYN flood pattern confirmed
✅ Brute force detected     → 50+ failed SSH attempts in under 60 seconds
✅ DNS tunneling detected   → Subdomain length > 100 chars in multiple queries  
✅ Protocol anomalies found → 12 malformed packets, 3 TCP retransmission clusters
```

---

## 🛡️ Recommendations

1. **Deploy Zeek** on live networks for real-time continuous monitoring
2. **Automate log correlation** — parse Zeek logs using Python scripts and feed into SIEM tools
3. **Set alert thresholds** — flag IPs with >10 failed SSH attempts per minute
4. **Combine detection methods** — use both signature-based and behavior-based detection
5. **Train security teams** to interpret network anomalies and Zeek log patterns

---

## 📁 Repository Structure

```
📦 Network-Traffic-Analysis
 ┣ 📂 pcap-files/          # Sample captured packet files
 ┣ 📂 zeek-logs/           # Zeek generated logs (conn, ssh, dns, weird)
 ┣ 📂 scripts/             # Attack simulation & log parsing scripts
 ┣ 📂 reports/             # Full project report (PDF)
 ┣ 📄 README.md
```

---

## 📚 References

- [Wireshark Official Docs](https://www.wireshark.org/docs/)
- [Zeek Official Docs](https://docs.zeek.org/)
- NIST SP 800-94 — Guide to Intrusion Detection and Prevention Systems

---

## 👨‍💻 Author

**Prabhat Kumar Yadav**
B.Tech Computer Science | UCER Prayagraj (AKTU)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/prabhat0kumar1yadav)
[![Gmail](https://img.shields.io/badge/Gmail-Mail_Me-red?style=flat-square&logo=gmail)](mailto:prabhatkr.eng@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat-square&logo=github)](https://github.com/Chintu9627)

---

<div align="center">

⭐ **If this project helped you learn something, drop a star!** ⭐

</div>
