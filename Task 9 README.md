# Task 9: Network Scanning & Enumeration

## 🚩 Project Overview
This task involved conducting a comprehensive network scan to identify active hosts, open ports, and running services. Using **Nmap**, I mapped the attack surface of a designated target to understand how attackers perform reconnaissance before an attack.

## 🛠️ Tools Used
* **Nmap:** For port scanning, OS detection, and service enumeration.
* **Target:** `scanme.nmap.org` (Authorized Testing Target).

## 🔍 Methodology
The scanning process followed these steps:
1.  **Host Discovery:** Verified the target was online.
2.  **Port Scanning:** Used TCP Connect and SYN scans to find open ports.
3.  **Service Enumeration:** Used the `-sV` flag to query specific application versions.
4.  **OS Fingerprinting:** Used the `-O` flag to identify the underlying operating system.

## 💻 Commands Executed
### 1. Aggressive Scan (OS + Services)
```bash
sudo nmap -A scanme.nmap.org