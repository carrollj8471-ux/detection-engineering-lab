\# Test Case 04: Suspicious Process Chain



\## Objective



Validate detection of PowerShell launching command-line utilities.



\## Test Command



```powershell

powershell.exe -NoProfile -ExecutionPolicy Bypass -Command "cmd.exe /c whoami"

