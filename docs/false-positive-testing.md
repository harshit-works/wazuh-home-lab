# False Positive Testing – Wazuh SOC Home Lab

## Purpose
The purpose of this testing is to check whether my Wazuh detection rules also generate alerts during normal, legitimate activities.

This helps me understand false positives and improve detection accuracy.

## Rule 100100 – PowerShell Execution

**Test Performed:** Executed the normal PowerShell command `Get-Date` on the Windows machine.

**Expected Activity:** Display the current date and time.

**Alert Generated:** Yes

**Classification:** Benign activity

**Observation:** Wazuh triggered Rule 100100 even though the PowerShell command was harmless. This shows that the rule detects PowerShell execution, not only malicious commands.

**Conclusion:** The rule works as designed, but it can also alert on legitimate PowerShell usage.

---

## Further Testing

Results for Rules 100101–100107 will be added here as testing is completed. 
