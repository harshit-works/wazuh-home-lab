# Atomic Red Team Validation

Controlled MITRE ATT&CK simulations run on the Windows 10 agent
(Atomic Red Team, Invoke-AtomicRedTeam 2.3.0) to validate my custom Wazuh rules.
Defender stayed enabled, with an exclusion for the `C:\AtomicRedTeam` folder only.

| Technique | Atomic test | Windows evidence | Wazuh rule | Status |
|---|---|---|---|---|
| T1059.001 PowerShell | 17 | Process command line | 100100, 100108 | Done |
| T1053.005 Scheduled Task | TBD | Event 4698 / Sysmon | TBD | Pending |
| T1136.001 Local Account | TBD | Event 4720 | TBD | Pending |
| T1547.001 Registry Run Key | TBD | Sysmon registry events | 100106 | Pending |
