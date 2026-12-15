# Evidence – Windows Registry Run Key Persistence

## Overview
This project demonstrates the detection of Windows Registry Run Key modifications using a custom Wazuh detection rule.

Registry Run keys allow programs to start automatically when a user logs in. Attackers may abuse these keys to maintain persistence on a compromised system.

## Detection Details
- **Custom Wazuh Rule:** 100106
- **MITRE ATT&CK:** T1547.001 – Registry Run Keys / Startup Folder
- **Event Source:** Sysmon
- **Event ID:** 13 – Registry value set
- **Parent Rule:** 92302
- **Severity Level:** 12

## Test Procedure
1. Used Windows PowerShell to create a Registry Run key entry.
2. Added a harmless Notepad executable as the startup program.
3. Sysmon recorded the Registry modification.
4. Wazuh received the event and matched it against custom Rule 100106.

## Detection Result

**Status: Successful**

Wazuh successfully detected the Registry Run key modification using custom Rule 100106.

The detection rule uses a regular expression to match Windows Registry paths, including paths containing multiple backslashes.

## MITRE ATT&CK Mapping

**T1547.001 – Registry Run Keys / Startup Folder**

This technique describes how attackers can configure programs to execute automatically when a user logs in.

## Test performed & Detection result

**What I did:** Modified a Windows Registry Run key to simulate a persistence technique.

**What alerted:** Wazuh triggered Rule ID 100106 – Registry Run key modification (MITRE T1547.001).

## Screenshots

| Screenshot | Description |
|---|---|
| `01-registry-test.png` | Windows Registry test using PowerShell |

## Safety Note
This test used Windows Notepad as a harmless executable. No actual malware was used.
