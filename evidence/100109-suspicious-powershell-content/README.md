# Rule 100109: Suspicious PowerShell Content

| | |
|---|---|
| **Rule ID** | 100109 |
| **Level** | 10 (high) |
| **Detects** | PowerShell script text containing download, decode or dynamic-execution keywords |
| **MITRE ATT&CK** | T1059.001 (PowerShell) |
| **Depends on** | Rule 100108 (child rule) |
| **Log source** | Windows 10 agent, `Microsoft-Windows-PowerShell/Operational` (Event ID 4104) |
| **Status** | Tested and working. False-positive testing in progress |

## What it does
It raises a **high-level alert** when PowerShell script text contains words
attackers commonly use. The alert includes the command text.

| Keyword | Why it matters |
|---|---|
| `downloadstring` | Downloads content from a URL |
| `invoke-expression`, `iex` | Runs a string as code |
| `frombase64string` | Decodes hidden or encoded content |

## The rule
```xml
<rule id="100109" level="10">
  <if_sid>100108</if_sid>
  <field name="win.eventdata.scriptBlockText" type="pcre2">(?i)downloadstring|invoke-expression|\biex\b|frombase64string</field>
  <description>Suspicious PowerShell content (download, decode or dynamic execution)</description>
  <mitre><id>T1059.001</id></mitre>
</rule>
```

## Result
Test command (harmless, it only prints text), run on the Windows VM:
```powershell
iex "write-Output ECE-TEST-2"
```
- Rule 100109 fired once at level 10 on the `iex` script block.
- The inner command that `iex` ran matched Rule 100108 (level 3) only.

So normal commands give a low-level alert and keyword commands give a high-level one.


<details>
<summary><b>How it works</b></summary>

- `if_sid 100108` makes it a child of Rule 100108, so it only runs on Script
  Block Logging events.
- The regex is PCRE2 and case-insensitive (`(?i)`). `\biex\b` matches `iex`
  as a whole word, so it will not match words that merely contain those letters.

</details>

<details>
<summary><b>How to test it</b></summary>

Windows VM, PowerShell:
```powershell
iex "write-Output ECE-TEST-2"
```
Ubuntu manager, after about 10 seconds:
```bash
sudo grep -c '"id":"100109"' /var/ossec/logs/alerts/alerts.json
sudo grep '"id":"100109"' /var/ossec/logs/alerts/alerts.json
```
Always test the rules file before restarting:
```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

</details>

<details>
<summary><b>Troubleshooting notes</b></summary>

- **`analysisd -t` error: Bad attribute closing for type='pcre2' (line 102).**
  Cause: a missing `>` after `type="pcre2"`. Fix: added it.
- **A stray `<group>sysmon,persistence,windows,</group>` line** was copied into the rule.
  It would have tagged the alert as a persistence alert. Fix: removed it.
- **`tail -1: command not found`.** A copy-paste split the command at the `|`
  character. Fix: ran it as one line.

</details>

<details>
<summary><b>False-positive testing</b></summary>

Keyword rules will also fire on harmless admin activity. Planned test:
```powershell
Get-Date
Get-Process
Get-Help Invoke-Expression
```
Expected (assumption, not yet confirmed): only `Get-Help Invoke-Expression`
triggers 100109, because the command contains a keyword even though it only
shows help text.


</details>

<details>
<summary><b>Known limitations</b></summary>

- A keyword match is a signal to investigate, not proof of an attack.
- Attackers can avoid simple keywords, for example by splitting strings.
- The keyword list is small and can be extended.

</details>
