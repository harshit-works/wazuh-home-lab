# Case Study 2: Detecting Windows Scheduled Task Creation

## 1. Objective
Investigate and detect the creation of a Windows Scheduled Task using Wazuh and custom detection rules.

## 2. Lab Environment
- Windows 10: Wazuh Agent and Sysmon
- Ubuntu: Wazuh Manager and Dashboard
- Atomic Red Team: T1053.005 – Scheduled Task/Job

## 3. MITRE ATT&CK Mapping
- **Technique:** T1053.005 – Scheduled Task
- **Tactic:** Persistence, Execution

## 4. Detection Method
Windows Security Event ID 4698 records the creation of a scheduled task.

A custom Wazuh rule (100110) was created to detect this event.

## 5. Troubleshooting
- Initially, the expected scheduled task creation event was not being detected.
- Checked Windows audit settings and found that the relevant auditing was disabled.
- Enabled success and failure auditing for Other Object Access Events.
- Verified that Event ID 4698 appeared in the Windows Security log.
- Corrected the Wazuh rule's parent rule and Event ID matching pattern.
- Restarted the Wazuh Manager and verified the alert.

## 6. Result
Wazuh successfully detected scheduled task creation and generated an alert using custom rule 100110.

## 7. Key Learning
I learned that detection depends on more than writing a Wazuh rule. Windows auditing, event collection, rule hierarchy, and correct event matching must all work together.
