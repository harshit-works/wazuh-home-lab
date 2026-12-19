# Rule 100100 — PowerShell Execution Detection

**Detection:** Detects PowerShell process execution using Sysmon Event ID 1.

**Wazuh Rule ID:** `100100`

**Severity:** Level 7

**MITRE ATT&CK:** T1059.001 — PowerShell

## Evidence

- `alert.png` — Wazuh alert showing the detection.
- `event-detail.png` — Sysmon event details showing the PowerShell process.

## Test performed & Detection result

**What I did:** Executed PowerShell on the Windows test machine.

**What alerted:** Wazuh triggered Rule ID 100100 – PowerShell execution (MITRE T1059.001).

## Result

Detection successfully tested in the Wazuh SOC home lab.

## False-Positive Testing

### Test: Benign PowerShell Execution

**Objective:** Verify how Rule 100100 responds to a legitimate PowerShell process launch.

**Command executed:**
```powershell
powershell.exe -NoProfile -Command "Get-Date"
```

**Expected behaviour:** Rule 100100 should detect the creation of a new PowerShell process.

**Observed result:**
- Wazuh generated an alert for Rule 100100.
- Sysmon Event ID 1 recorded the process creation.
- The command line showed `-NoProfile -Command Get-Date`.
- The parent process information was also available.

**Analysis:**

The alert was expected because Rule 100100 detects PowerShell process execution, regardless of whether the command is malicious or legitimate.

This test confirmed that the detection rule was working correctly. It was not a false positive because the rule accurately detected the activity it was designed to monitor.

**Evidence:** `100100-benign-powershell-execution.png`
