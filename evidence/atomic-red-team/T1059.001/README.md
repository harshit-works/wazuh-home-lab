# T1059.001: PowerShell (Atomic Red Team test 17)

## Technique
MITRE ATT&CK T1059.001 (Command and Scripting Interpreter: PowerShell).
Attackers use PowerShell to run commands, and they often encode the command
(`-e` / `-EncodedCommand`) to hide it from simple inspection.

## Atomic test
- Test: T1059.001-17, "PowerShell Command Execution"
- Executor: command_prompt, no elevation required
- Behaviour simulated: runs `powershell.exe -e <encoded command>`, which prints
  `Hello, from PowerShell!`. It is harmless, but it looks like an obfuscated launch.

## Commands used (Windows 10, user `victim`)
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
Import-Module Invoke-AtomicRedTeam
Invoke-AtomicTest T1059.001 -TestNumbers 17 -ShowDetails   # read only, nothing runs
Invoke-AtomicTest T1059.001 -TestNumbers 17                # execute
```

## Detection results
| Wazuh rule | What it detects | Result |
|---|---|---|
| 100100 | PowerShell process creation | Fired. `data.win.eventdata.commandLine` contained `-e` |
| 100108 | PowerShell Script Block Logging (Event ID 4104) | Fired |

## Evidence
- `atomic-execution.png`: test output in PowerShell
- `wazuh-alerts.png`: Wazuh Discover showing rules 100100 and 100108

## Observations
- The encoded argument was visible in the process command line, so rule 100100
  gives a usable detection of encoded PowerShell launches.
- Script Block Logging events were collected and alerted through rule 100108.
- Limitation: the 100108 alert I inspected showed a function named
  `Stop-ExecutionLog`. I did not confirm that it was the Atomic payload,
  so I only claim that 4104 events were collected, not that the payload was captured.
- Rule 100100 alerts on any PowerShell process creation, so it is a visibility rule,
  not a malicious-only rule.

## What I learned
- How to run Atomic tests safely (inspect with `-ShowDetails` before executing).
- That process-creation logging and script-block logging see different parts of the same activity.
