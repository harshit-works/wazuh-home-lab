# Rule 100108: PowerShell Script Block Logging (Informational)

| | |
|---|---|
| **Rule ID** | 100108 |
| **Level** | 3 (informational) |
| **Detects** | Every PowerShell script block (Windows Event ID 4104) |
| **MITRE ATT&CK** | T1059.001 (PowerShell) |
| **Log source** | Windows 10 agent, `Microsoft-Windows-PowerShell/Operational` |
| **Status** | Tested and working |

## What it does
It raises a low-level alert every time PowerShell runs a command, and puts the
**command text in the alert**. It gives analysts visibility into what was run, and
it is the base for Rule 100109.

## Why I built it
My earlier rule, 100100, detects PowerShell using Sysmon Event ID 1. It fired on
the harmless command `Get-Date`, but the alert showed only `powershell.exe` and
its path, not the command. Sysmon Event ID 1 logs process creation, not commands
typed inside a session that is already open. Script Block Logging fills that gap.


## The rule
```xml
<rule id="100108" level="3">
  <if_group>windows</if_group>
  <field name="win.system.eventID">^4104$</field>
  <description>PowerShell script block: $(win.eventdata.scriptBlockText)</description>
  <mitre><id>T1059.001</id></mitre>
</rule>
```

## Result
Command run: `Write-Output "..."` in PowerShell on the Windows VM.
Rule 100108 fired at level 3, with the command text in the alert description.


<details>
<summary><b>How it works</b></summary>

- `if_group windows` attaches the rule to Windows events.
- `eventID ^4104$` selects only Script Block Logging events.
- `$(win.eventdata.scriptBlockText)` inserts the command text into the alert.

</details>

<details>
<summary><b>Setup steps</b></summary>

**1. Enable Script Block Logging (Windows, Administrator PowerShell)**
```powershell
New-Item -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" -Force
New-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" -Name EnableScriptBlockLogging -PropertyType DWord -Value 1 -Force
```

**2. Check that Event ID 4104 is generated**
```powershell
Write-Output "SBL-TEST-123"
wevtutil qe "Microsoft-Windows-PowerShell/Operational" /q:"*[System[(EventID=4104)]]" /c:5 /rd:true /f:text
```

**3. Tell the Wazuh agent to read the log**
Add this to `C:\Program Files (x86)\ossec-agent\ossec.conf`, above the single
`</ossec_config>` tag, and keep the existing Sysmon block:
```xml
<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```
```powershell
Restart-Service WazuhSvc
```

**4. Add the rule on the manager**
Add the rule above to `/var/ossec/etc/rules/local_rules.xml`, then:
```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

</details>

<details>
<summary><b>Troubleshooting notes</b></summary>

- **Agent stopped after editing ossec.conf.** The log showed
  `ERROR (1226): Error reading XML file`. Cause: two `</ossec_config>` tags.
  Fix: removed the extra one.
- **Rules file error about nested groups.** The new rules were pasted inside an
  existing `<group>`. Fix: closed that group first, then started a new one.
- **Searching for 4104 events returned nothing at first.** The cause was not
  fully proven. The log is busy, and every typed command also creates a
  `prompt` event. Using `wevtutil` with a unique marker word worked.
- **No "Analyzing event log" line in `ossec.log`.** My assumption is that this
  agent version does not log that line. End-to-end testing on the manager
  confirmed collection instead.

</details>

<details>
<summary><b>Known limitations</b></summary>

- Matches every 4104 event, so it is noisy. Each typed command also produces a
  `prompt` event.
- Level 3 is informational, not a detection by itself.
- Not yet false-positive tested. [ADD RESULTS WHEN DONE]

</details>
