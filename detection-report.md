\# Detection Engineering Lab Report



\## Executive Summary



This project demonstrates a detection engineering workflow using Windows Sysmon telemetry and safe simulated attacker-like behavior.



The lab validates detections for suspicious PowerShell execution, encoded PowerShell commands, scheduled task creation, suspicious process chains, and network utility execution.



The goal is to show how security engineers can create, test, validate, and document detections mapped to MITRE ATT\&CK.



\## Lab Environment



| Component | Purpose |

|---|---|

| Windows endpoint | System used to generate test activity |

| Sysmon | Endpoint telemetry collection |

| PowerShell | Safe test execution |

| Wazuh | Optional log forwarding and alert visibility |

| GitHub | Documentation and portfolio evidence |



\## Detection Summary



| Test ID | Detection | Data Source | Event ID | MITRE ATT\&CK | Status |

|---|---|---|---|---|---|

| TEST-01 | Suspicious PowerShell Execution | Sysmon | 1 | T1059.001 | Detected |

| TEST-02 | Encoded PowerShell Command | Sysmon | 1 | T1059.001 / T1027 | Detected |

| TEST-03 | Scheduled Task Persistence | Sysmon | 1 | T1053.005 | Detected |

| TEST-04 | Suspicious Process Chain | Sysmon | 1 | T1059 / T1033 | Detected |

| TEST-05 | Network Utility Execution | Sysmon | 1 | T1105 / T1016 | Detected |



\## Key Findings



\### Suspicious PowerShell Execution



PowerShell was executed with `-NoProfile` and `-ExecutionPolicy Bypass`, generating Sysmon process creation telemetry.



\### Encoded PowerShell Command



PowerShell was executed with `-EncodedCommand`, generating telemetry useful for detecting obfuscated command execution.



\### Scheduled Task Persistence



A scheduled task was created using `schtasks.exe`, generating process creation telemetry associated with persistence behavior.



\### Suspicious Process Chain



PowerShell launched `cmd.exe`, which executed `whoami`, simulating post-exploitation discovery behavior.



\### Network Utility Execution



Network utilities such as `curl.exe` and `nslookup.exe` were executed to validate detection of command-line network activity.



\## Security Engineering Value



This lab demonstrates how detections can be validated through repeatable testing. Each detection includes a test command, expected telemetry, MITRE ATT\&CK mapping, and screenshot evidence.



\## Conclusion



The detection lab successfully validated multiple endpoint detection use cases using Sysmon telemetry. This project demonstrates practical detection engineering skills, including telemetry generation, detection validation, ATT\&CK mapping, and evidence-based reporting.

