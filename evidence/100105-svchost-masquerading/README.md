# Evidence – Suspicious svchost.exe Execution

## Overview
This evidence demonstrates the detection of a process named `svchost.exe` executing outside its legitimate Windows directory.

## Detection Details
- **Custom Wazuh Rule:** 100105
- **MITRE ATT&CK:** T1036.005 – Match Legitimate Name or Location
- **Detection:** Suspicious svchost.exe execution outside System32 and SysWOW64.
- **Severity:** Level 10

## Test Procedure
1. Copied Windows Notepad (`notepad.exe`).
2. Renamed the copy to `svchost.exe`.
3. Placed it inside `C:\Temp`.
4. Executed the file on the Windows 10 VM.
5. Checked the resulting alert in Wazuh Discover.

## Test Result
**Status: Successful**

Wazuh detected the test process using custom Rule 100105.

- **Executable path:** `C:\Temp\svchost.exe`
- **Wazuh Rule ID:** 100105
- **Result:** Suspicious execution successfully detected.

## Screenshot Evidence

| Screenshot | Description |
|---|---|
| `01-rule-100105-alert.png` | Wazuh Discover showing Rule 100105 alert |

## Safety Note
This test used a harmless copy of Notepad renamed to `svchost.exe`. No actual malware was used.
