# Evidence – Windows Service Installation Detection

## Overview
This project demonstrates the detection of newly installed Windows services using a custom Wazuh detection rule.

Windows services run programs in the background. Attackers may abuse malicious services to maintain persistence on compromised systems.

## Detection Details
- **Custom Wazuh Rule:** 100107
- **Parent Rule:** 61138
- **MITRE ATT&CK:** T1543.003 – Windows Service
- **Windows Event ID:** 7045
- **Severity Level:** 10
- **Event Source:** Windows System Logs

## Test Procedure
1. Opened PowerShell as Administrator on the Windows 10 VM.
2. Created a harmless test service named `WazuhLabTestService`.
3. Used Notepad as the service executable path.
4. Windows generated Event ID 7045.
5. Wazuh received the event and evaluated it against custom Rule 100107.

## Detection Result

**Status: Successful**

Wazuh detected the Windows service installation using custom Rule 100107.

The custom rule uses the built-in parent rule 61138 to identify new Windows service installations.

## MITRE ATT&CK Mapping

**T1543.003 – Windows Service**

Attackers can create or modify Windows services to execute programs in the background and maintain persistence.

## Test performed & Detection result

**What I did:** Created a test Windows service to simulate service-based persistence.

**What alerted:** Wazuh triggered Rule ID 100107 – New Windows service installed (MITRE T1543.003).

## Screenshots

| Screenshot | Description |
|---|---|
| `01-windows-service-creation.png` | PowerShell showing successful test service creation |
| `02-wazuh-rule-100107.png` | Wazuh Discover showing the custom Rule 100107 alert |

## Safety Note
This test used a harmless Notepad executable as the service path. No actual malware was used.
