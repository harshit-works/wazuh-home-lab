# Evidence – SSH Brute-Force Detection (Rule 100104)

This folder contains evidence collected during the SSH brute-force detection lab.

| Screenshot | Description |
|---|---|
| 01-kali-ssh-attempts.png | Failed SSH login simulation |
| 02-wazuh-rule-100104.png | Wazuh brute-force detection alert |
| 03-ubuntu-auth-log.png | Ubuntu authentication logs |
| 04-python-analyzer.png | Python SSH log analyzer output |

**MITRE ATT&CK:** T1110 – Brute Force

**Detection:** Wazuh custom Rule 100104

## Test performed & Detection result

**What I did:** Generated repeated failed SSH login attempts from Kali Linux against the Ubuntu machine.

**What alerted:** Wazuh triggered Rule ID 100104 – Linux SSH brute-force detection (MITRE T1110).
