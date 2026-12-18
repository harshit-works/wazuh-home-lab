# Rule 100108 – PowerShell Script Block Logging

## Overview
Detects PowerShell Script Block Logging events (Windows Event ID 4104) to provide visibility into PowerShell script and command execution.

## Objective
Improve PowerShell visibility by collecting script-block content that may not be available through Sysmon Process Creation events (Event ID 1).

## Log Source
- Windows PowerShell Operational Log
- Event ID: 4104

## Detection Details
- Rule ID: 100108
- Severity Level: 3
- MITRE ATT&CK: T1059.001 – PowerShell

## Testing
Executed normal PowerShell commands and verified that Wazuh generated Rule 100108 alerts containing script-block information.

## Evidence
Screenshots will be added after completing the evidence collection process.
