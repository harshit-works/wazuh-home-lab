<div align="center">

# 🛡️ Wazuh SOC Home Lab

**Detecting suspicious Windows and Linux activity with custom Wazuh rules**

![Wazuh](https://img.shields.io/badge/Wazuh-4.7.5-005571?style=for-the-badge)
![Sysmon](https://img.shields.io/badge/Sysmon-Windows%2010-0078D6?style=for-the-badge)
![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-Mapped-c8102e?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-Log%20Analysis-3776AB?style=for-the-badge)

[Detections](evidence) • [Architecture](#-architecture) • [Case Study](docs/case-study-1-ssh-brute-force.md) • [Troubleshooting](docs/troubleshooting-log.md) 

</div>

---

## 📌 Overview

A virtual Security Operations Center lab where I simulate suspicious activity, detect it with custom rules, and map each detection to MITRE ATT&CK.

| **8**<br/>custom rules | **2**<br/>operating systems monitored | **6**<br/>ATT&CK techniques mapped |
|:---:|:---:|:---:|

## 🎯 Detections

| Rule | Detection | MITRE ATT&CK | Evidence |
|:---:|---|---|:---:|
| `100100` | PowerShell execution | T1059.001 PowerShell | [View](evidence/100100-powershell) |
| `100101` | Suspicious PowerShell arguments | T1059.001 PowerShell | [View](evidence/100101-suspicious-powershell) |
| `100102` | Execution from a Temp folder | T1204 User Execution | [View](evidence/100102-temp-folder) |
| `100103` | Repeated Windows failed logins | T1110 Brute Force | [View](evidence/100103-windows-bruteforce) |
| `100104` | SSH brute force (5 failures in 60s, same IP) | T1110 Brute Force | [View](evidence/100104-linux-ssh-bruteforce) |
| `100105` | `svchost.exe` outside its legitimate folder | T1036.005 Masquerading | [View](evidence/100105-svchost-masquerading) |
| `100106` | Registry Run key modification | T1547.001 Run Keys | [View](evidence/100106-registry-persistence) |
| `100107` | Windows service installation | T1543.003 Windows Service | [View](evidence/100107-windows-service-persistence) |

📄 Rule source: [`local_rules.xml`](rules/local_rules.xml)

> An alert means the activity deserves investigation, not that it is proven malicious.

## 🧭 Architecture

```mermaid
flowchart LR
    K["Kali Linux<br/>Attacker<br/>192.168.56.102"]
    W["Windows 10<br/>Sysmon + Wazuh Agent<br/>192.168.56.101"]
    subgraph U["Ubuntu 192.168.56.104"]
        S["SSH service"]
        M["Wazuh Manager"]
        I["Indexer"]
        D["Dashboard"]
        S --> M --> I --> D
    end
    K -- "SSH brute force" --> S
    W -- "Windows + Sysmon events" --> M
    classDef attacker fill:#c8102e,color:#fff,stroke:#c8102e
    classDef endpoint fill:#0078D6,color:#fff,stroke:#0078D6
    classDef siem fill:#005571,color:#fff,stroke:#005571
    class K attacker
    class W endpoint
    class S,M,I,D siem
```

## 🔄 Detection Workflow

**Simulate** ➜ **Collect** ➜ **Detect** ➜ **Verify** ➜ **Document**

## 🧰 Tools

| Tool | Purpose |
|---|---|
| Wazuh 4.7.5 | SIEM, detection rules, dashboard |
| Sysmon | Windows process and registry telemetry |
| VirtualBox | Isolated lab network |
| Kali Linux | Attack simulation |
| Python | SSH log analysis |

## 🐍 SSH Log Analyzer

A Python script that reads Linux authentication logs and identifies failed SSH logins by source IP.

> **Known limitation:** the threshold alert has not yet been verified.

## 🧠 Skills Demonstrated

`Detection Engineering` `SIEM` `Log Analysis` `MITRE ATT&CK` `Sysmon` `Linux` `Windows` `Python` `Troubleshooting`

## False-Positive Testing Summary

| Rule ID | Benign activity tested | Result |
|---|---|---|
| 100100 | Normal PowerShell `Get-Date` execution | Alert generated as expected |
| 100101 | Normal PowerShell commands | 0 alerts |
| 100102 | Normal PowerShell activity | 0 alerts |
| 100103 | Successful Windows login | 0 alerts |
| 100104 | Successful SSH login | 0 alerts |
| 100105 | Genuine `svchost.exe` activity | 0 alerts |
| 100106 | Reading normal Registry Run entries | 0 alerts |
| 100107 | Listing Windows services | 0 alerts |

**Conclusion:** Benign activity tests did not trigger unexpected alerts for Rules 100101–100107. Rule 100100 correctly detected PowerShell execution, even when the command was harmless, because the rule detects PowerShell process creation regardless of intent.

## 🚀 Roadmap

- [ ] Add case studies for registry persistence and masquerading
- [ ] Tune rules to reduce false positives
- [ ] Block SSH brute force with Wazuh Active Response
- [ ] Test detections with Atomic Red Team
- [ ] Add network detection with Suricata

---

<div align="center">
<sub>All simulations were run on my own machines in an isolated lab, for learning purposes.</sub>
</div>
