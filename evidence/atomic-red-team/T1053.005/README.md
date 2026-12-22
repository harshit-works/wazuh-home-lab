# T1053.005 – Scheduled Task Creation Detection

## 1. Objective

Detect Windows scheduled task creation using Wazuh and map the activity to MITRE ATT&CK technique T1053.005 (Scheduled Task/Job: Scheduled Task).

## 2. Lab Environment

- Wazuh Manager: Ubuntu VM (v4.7.5)
- Endpoint: Windows 10 VM
- Wazuh Agent: v4.7.5
- Simulation tool: Atomic Red Team
- Atomic module: Invoke-AtomicRedTeam v2.3.0

## 3. Attack Simulation

Used Atomic Red Team to simulate scheduled task creation.

Command:

```powershell
Invoke-AtomicTest T1053.005 -TestNumbers 1
```

The test attempted to create two scheduled tasks:

- `T1053_005_OnLogon` – launches Calculator when a user logs on.
- `T1053_005_OnStartup` – launches Calculator during system startup.

The OnLogon task was successfully created. The second task encountered an existing-task/access-denied issue.

## 4. Windows Event Logging

Initially, Windows auditing was disabled for Other Object Access Events.

Enabled auditing using:

```powershell
auditpol /set /subcategory:"Other Object Access Events" /success:enable /failure:enable
```

Windows generated Security Event ID **4698**, indicating scheduled task creation.

Verified locally using:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4698} -MaxEvents 5
```

## 5. Custom Wazuh Detection Rule

Created custom rule ID `100110` in:

`/var/ossec/etc/rules/local_rules.xml`

```xml
<rule id="100110" level="7">
  <if_sid>60103</if_sid>
  <field name="win.system.eventID">^4698$</field>
  <description>Windows Scheduled Task Created</description>
  <mitre>
    <id>T1053.005</id>
  </mitre>
  <group>persistence,</group>
</rule>
```

Validated the configuration and restarted the Wazuh Manager.

## 6. Troubleshooting

During testing, the scheduled task already existed, causing an access-denied error when Atomic Red Team attempted to replace it.

Also investigated why the event was not initially appearing in Wazuh Discover.

Confirmed that:
- Windows generated Event ID 4698.
- The Wazuh Agent was configured to collect the Security event channel.
- The raw event reached the Wazuh Manager and appeared in `archives.json`.
- Corrected the parent rule ID and the event ID regex before validating the final detection.

This troubleshooting helped identify the difference between Windows event generation, Wazuh event collection, and Wazuh alert generation.

## 7. Result

**Detection successful.**

Wazuh custom rule `100110` detected scheduled task creation and mapped it to MITRE ATT&CK T1053.005.

- Event ID: 4698
- Custom rule: 100110
- Alert level: 7
- Technique: T1053.005 – Scheduled Task

## 8. Cleanup

Removed the test scheduled tasks after collecting evidence:

```powershell
schtasks /delete /tn "T1053_005_OnLogon" /f
schtasks /delete /tn "T1053_005_OnStartup" /f
```

## 9. Key Learning

Learned how Windows scheduled tasks can be used for persistence, how Windows Security auditing records task creation, and how custom Wazuh rules can detect and map this activity to MITRE ATT&CK.
