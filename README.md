# 🛡️ Detection Engineering Lab

![Focus](https://img.shields.io/badge/Focus-Detection%20Engineering-blue)
![Telemetry](https://img.shields.io/badge/Telemetry-Sysmon-lightgrey)
![Framework](https://img.shields.io/badge/Mapped%20to-MITRE%20ATT%26CK-red)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-orange)
![Type](https://img.shields.io/badge/Type-Blue%20Team-informational)

An ATT&CK-based detection engineering lab using Windows Sysmon telemetry and safe simulated activity to build, test, and document endpoint detections.

> **TL;DR** — Five endpoint detections built and validated against Sysmon telemetry, each mapped to MITRE ATT&CK and backed by evidence — a repeatable detect → test → map → document workflow.

---

## 📌 Overview

This project demonstrates an ATT&CK-based detection engineering lab using Windows Sysmon telemetry and safe simulated activity.

The lab validates multiple detections by generating test activity, reviewing Sysmon events, mapping behavior to MITRE ATT&CK, and documenting detection logic with evidence.

---

## 🧰 Tools Used

- Windows PowerShell
- Sysmon
- Windows Event Logs
- Wazuh agent
- MITRE ATT&CK
- GitHub

---

## 🎯 Detection Use Cases

| Detection | Data Source | MITRE ATT&CK |
|---|---|---|
| Suspicious PowerShell Execution | Sysmon Event ID 1 | T1059.001 |
| Encoded PowerShell Command | Sysmon Event ID 1 | T1059.001 / T1027 |
| Scheduled Task Persistence | Sysmon Event ID 1 | T1053.005 |
| Suspicious Process Chain | Sysmon Event ID 1 | T1059 / T1033 |
| Network Utility Execution | Sysmon Event ID 1 | T1105 / T1016 |

---

## 🧠 Skills Demonstrated

- Detection engineering
- Endpoint telemetry analysis
- Sysmon event validation
- MITRE ATT&CK mapping
- Suspicious PowerShell detection
- Persistence detection
- Process chain analysis
- Network utility detection
- Security documentation

---

## 📁 Project Structure

| Folder/File | Description |
|---|---|
| detections | Detection write-ups |
| test-cases | Safe test commands and validation steps |
| evidence | Detection results CSV |
| screenshots | Detection evidence screenshots |
| notes | Methodology and MITRE mapping |
| detection-report.md | Professional lab report |

---

## 📸 Screenshots

### Sysmon Running

![Sysmon Running](screenshots/01-sysmon-running.png)

### Suspicious PowerShell Detection

![Suspicious PowerShell Detection](screenshots/02-powershell-detection.png)

### Encoded PowerShell Detection

![Encoded PowerShell Detection](screenshots/03-encoded-command-detection.png)

### Scheduled Task Detection

![Scheduled Task Detection](screenshots/04-scheduled-task-detection.png)

### Suspicious Process Chain Detection

![Suspicious Process Chain Detection](screenshots/05-process-chain-detection.png)

### Network Utility Detection

![Network Utility Detection](screenshots/06-network-utility-detection.png)

---

## 🔑 Security Takeaway

Detection engineering requires more than writing detection logic. Effective detections should be tested, validated with telemetry, mapped to attacker behavior, and documented with evidence. This project demonstrates a repeatable workflow for building and validating endpoint detections.

---

*Author: Josh · Detection Engineering portfolio project*
