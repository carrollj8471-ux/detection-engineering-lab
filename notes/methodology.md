\# Detection Engineering Methodology



\## Overview



This project validates detection engineering concepts using safe simulated activity on a Windows endpoint.



The lab uses Sysmon telemetry to generate and validate detections for suspicious PowerShell execution, encoded commands, scheduled task creation, suspicious process chains, and network utility execution.



\## Methodology



1\. Define the detection objective.

2\. Generate safe test activity.

3\. Collect endpoint telemetry from Sysmon.

4\. Validate relevant event IDs and command-line evidence.

5\. Map the behavior to MITRE ATT\&CK.

6\. Document the detection logic, test case, evidence, and security value.



\## Data Sources



| Source | Purpose |

|---|---|

| Sysmon Event ID 1 | Process creation telemetry |

| Sysmon Event ID 5 | Process termination telemetry |

| Windows PowerShell | Safe test activity generation |

| Wazuh Agent | Optional alert/event forwarding |



\## Security Engineering Value



Detection engineering is most effective when detections are tested, validated, and documented. This project demonstrates a repeatable process for generating telemetry, confirming detection coverage, and mapping activity to attacker techniques.

