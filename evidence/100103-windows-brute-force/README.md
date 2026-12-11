# Rule 100103 – Windows Brute-Force Detection

This rule detects multiple failed Windows login attempts from the same IP address within 60 seconds.

- **Rule ID:** 100103
- **Severity:** 10
- **Windows Event ID:** 4625 (Failed Logon)
- **Frequency:** 5 events within 60 seconds
- **MITRE ATT&CK:** T1110 – Brute Force

## Evidence

### 1. Wazuh Alert (`alert.png`)
Shows the custom Rule 100103 alert generated in the Wazuh Dashboard after repeated failed login attempts.

### 2. Event Details (`event-detail.png`)
Shows the Windows failed-login event details, including Event ID 4625 and source information.

## Result

Successfully generated and verified Rule 100103 alerts in the Wazuh Dashboard.
