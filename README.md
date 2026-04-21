# SOC-08 — Baseline vs Attack Deviation Detection (Elastic SIEM + Sysmon)

---

## 📌 Project Overview

This project demonstrates behavioral detection by comparing normal system activity (baseline) with malicious activity using Elastic SIEM, Sysmon, and Winlogbeat.

Instead of relying on predefined signatures, this project focuses on identifying anomalies such as encoded PowerShell execution, abnormal process behavior, and suspicious command-line activity.

This approach reflects real-world SOC threat hunting and advanced detection engineering.

---

## 🎯 Project Objectives

• Establish baseline system behavior  
• Simulate encoded PowerShell attack  
• Analyze process and command-line logs  
• Identify behavioral deviations  
• Develop anomaly-based detection strategy  
• Perform SOC investigation  

---

## 🏗️ Lab Architecture

| Machine | Role |
|---------|------|
| Kali Linux | Attacker |
| Windows 10 | Victim |
| Windows 11 | Elastic SIEM |

---

## ⚔️ Attack Simulation

• Normal system activity executed (baseline)  
• Encoded PowerShell command executed  
• Obfuscated command-line activity generated  
• Suspicious process behavior observed  

---

## 🔍 Logging Configuration

| Event ID | Description |
|----------|-------------|
| Event ID 1 | Process Creation |
| Event ID 3 | Network Connection |

---

## ⚙️ Detection Strategy

Baseline Behavior:
• Normal processes (explorer.exe, chrome.exe)  
• Simple readable commands  
• Standard parent-child relationships  

Attack Behavior:
• Encoded PowerShell execution  
• Obfuscated command-line arguments  
• Abnormal parent-child processes  
• Suspicious execution patterns  

---

## 📊 Indicators of Suspicious Activity

| Indicator | Description |
|----------|-------------|
Encoded Command | Base64 PowerShell  
Process | powershell.exe  
Behavior | Obfuscated execution  
Parent Process | Unusual chain  

---

## 🛡️ MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|--------|-----------|----|
Execution | PowerShell | T1059.001  
Defense Evasion | Obfuscated Files or Information | T1027  
Discovery | System Information Discovery | T1082  

---

## 📈 Skills Demonstrated

• Behavioral Analysis  
• Threat Hunting  
• Detection Engineering  
• Log Analysis  
• Anomaly Detection  
• SOC Investigation  

---

## 👨‍💻 Author

Pratham Tamboli  
Cybersecurity | SOC Analyst | Detection Engineering
