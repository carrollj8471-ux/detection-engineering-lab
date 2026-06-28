\# Detection: Suspicious Process Chain



\## Detection Objective



Identify suspicious parent-child process relationships where PowerShell launches command-line utilities.



\## Data Source



\- Windows Sysmon

\- Sysmon Event ID 1: Process Creation

\- Windows endpoint telemetry

\- Wazuh Windows agent logs, if forwarded



\## Detection Logic



Look for process creation events where PowerShell launches command-line interpreters or discovery utilities.



\## Suspicious Indicators



| Indicator | Reason |

|---|---|

| `powershell.exe` | Scripting engine commonly used for execution |

| `cmd.exe /c` | Command shell execution |

| `whoami` | Account discovery command |

| PowerShell launching cmd.exe | Suspicious parent-child process chain |



\## MITRE ATT\&CK Mapping



| Tactic | Technique |

|---|---|

| Execution | T1059 - Command and Scripting Interpreter |

| Discovery | T1033 - System Owner/User Discovery |



\## Test Command



```powershell

powershell.exe -NoProfile -ExecutionPolicy Bypass -Command "cmd.exe /c whoami"

