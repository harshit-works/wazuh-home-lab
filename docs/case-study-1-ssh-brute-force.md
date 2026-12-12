# Case Study 1: SSH Brute-Force Attack Detection
## MITRE ATT&CK Technique T1110-Brute Force 
**1. Introduction**
A brute-force attack is a type of cyberattack in which an attacker repeatedly attempts different passwords to gain unauthorized access to a system.

In this project, I simulated repeated failed SSH login attempts against an Ubuntu server and used Wazuh to detect suspicious authentication activity.

**2. Lab Enviroment**
| Component | Configuration | 
|:--:|:--:|
| SIEM | Wazuh 4.7.5 |
| Attacker | Kali Linux |
| Target | Ubantu Linux |
| Attacker IP | 192.168.56.102 |
| Target IP | 192.168.56.104 |
| log source | /var/log/auth.log |

**3. Attack Simulation**

- I used Kali Linux to generate repeated failed SSH login attempts against the Ubuntu server.
- The failed authentication events were recorded in the Ubuntu authentication log (/var/log/auth.log).
- The purpose was to simulate a brute-force attack and generate security events for investigation.

**4. Detection Using Wazuhn**
I created a custom Wazuh rule:

- Rule ID: 100104
- Base rule: 5760
- Threshold: 5 failed attempts
- Time window: 60 seconds
- MITRE ATT&CK: T1110

**5. Log Analysis Using Python**
5. Log Analysis Using Python

I developed a Python script named ssh_analyzer.py to analyze SSH authentication logs.

The script:

- Reads authentication log entries.
- Extracts source IP addresses.
- Counts failed login attempts.
- Checks for repeated failures within a time window.
- Identifies potential brute-force activity.

The script successfully read the authentication log and counted failed attempts. Its threshold-based alert still requires final verification.

**6. Recommended Security Response**
If this activity occurred in a real environment, a security analyst should:

- Investigate the source IP and affected account.
- Check whether any login attempt was successful.
- Review authentication logs for additional suspicious activity.
- Apply appropriate IP blocking or rate limiting.
- Enforce strong passwords and multi-factor authentication where supported.
- Monitor the system for further suspicious activity.
