# 🛡️ Wazuh SOC Home Lab

A virtual Security Operations Center lab for simulating suspicious activity, detecting it with custom Wazuh rules, and mapping each detection to MITRE ATT&CK.


![Wazuh](https://img.shields.io/badge/Wazuh-4.7.5-005571?style=flat-square)
![Sysmon](https://img.shields.io/badge/Sysmon-Windows%2010-0078D6?style=flat-square)
![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-mapped-c8102e?style=flat-square)
![Status](https://img.shields.io/badge/status-in%20progress-orange?style=flat-square)


## Objectives

- Collect and analyze Windows and Linux logs in a central SIEM
- Write and troubleshoot custom Wazuh detection rules
- Simulate attacks safely and verify that each one raises an alert
- Build a basic Python tool for SSH log analysis

## Architecture

```mermaid
flowchart LR
    K["Kali Linux<br/>Attacker<br/>192.168.56.102"]
    W["Windows 10<br/>Sysmon + Wazuh Agent<br/>192.168.56.101"]
    subgraph U["Ubuntu 192.168.56.104"]
        S["SSH service<br/>auth logs"]
        M["Wazuh Manager"]
        I["Wazuh Indexer"]
        D["Wazuh Dashboard"]
        S --> M --> I --> D
    end
    K -- "SSH brute force" --> S
    W -- "Windows and Sysmon events" --> M
```

All machines run in VirtualBox on an isolated lab network.

## Tools

| Tool | Use |
|---|---|
| Wazuh 4.7.5 | Log collection, detection rules, dashboard |
| Sysmon | Detailed Windows process and registry telemetry |
| VirtualBox | Lab virtualization |
| Kali Linux | Attack simulation |
| Python | SSH authentication log analysis |

## Detection rules

Source: [`rules/local_rules.xml`](rules/local_rules.xml)

| Rule ID | Detection | MITRE ATT&CK |
|---|---|---|
| 100100 | PowerShell execution | T1059.001 PowerShell |
| 100101 | Suspicious PowerShell arguments | T1059.001 PowerShell |
| 100102 | Process executed from a Temp folder | T1204 User Execution |
| 100103 | Repeated Windows failed logins | T1110 Brute Force |
| 100104 | Linux SSH brute force (5 failures in 60s, same source IP) | T1110 Brute Force |
| 100105 | `svchost.exe` running outside its legitimate directory | T1036.005 Masquerading |
| 100106 | Registry Run key modification | T1547.001 Registry Run Keys |
| 100107 | Windows service installation | T1543.003 Windows Service |

A match means the activity deserves investigation. It does not prove the activity is malicious.

## Detection workflow

1. **Simulate** a harmless version of the technique.
2. **Collect** the event through the Wazuh agent or the manager's own logs.
3. **Detect** it with decoders and custom rules.
4. **Verify** the alert in Discover, filtering by `rule.id`.
5. **Document** the evidence, and any troubleshooting.

Test procedures and results: [`docs/test-plan.md`](docs/test-plan.md)

## Sample alerts

<!-- Add 3 or 4 screenshots, for example:
![SSH brute force alert](evidence/100104-linux-ssh-bruteforce/alert.png)
-->

## Python SSH log analyzer

[`python/ssh_analyzer.py`](python/ssh_analyzer.py) reads Linux authentication logs and identifies failed SSH login attempts by source IP address.

**Current limitation:** the threshold alert has not yet been verified.

## Skills demonstrated

- SIEM deployment and agent configuration
- Windows and Linux log analysis
- Detection engineering with custom XML rules
- MITRE ATT&CK mapping
- Troubleshooting detection failures
- Python scripting

## Troubleshooting

Problems met and how they were fixed: [`docs/troubleshooting-log.md`](docs/troubleshooting-log.md)

## Disclaimer

All simulations were run on machines I own, in an isolated lab, for learning purposes.
