# Wazuh SIEM – Windows 10 Security Monitoring and Threat Detection

## Project Overview

This project focuses on deploying and configuring **Wazuh SIEM 4.14.11** to monitor a Windows 10 endpoint and detect suspicious security activities in a virtualized laboratory environment.

The laboratory was developed using Oracle VirtualBox 7.2.22, with Windows 11 as the host operating system.

Three attack scenarios were simulated to evaluate Wazuh's detection capabilities:
- Brute-force login attempts.
- File Integrity Monitoring (FIM).
- Suspicious local account creation and administrator group modification.

## Objectives

- Deploy and configure Wazuh SIEM.
- Connect a Windows 10 endpoint to the Wazuh manager.
- Monitor Windows security events.
- Detect suspicious activities through Wazuh rules.
- Analyze alerts and security events.
- Understand SIEM availability and reliability challenges.

## Laboratory Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 Pro |
| Hypervisor | Oracle VirtualBox 7.2.22 |
| SIEM | Wazuh 4.14.11 |
| Wazuh Server | Amazon Linux 2023 |
| Endpoint | Windows 10 Pro |
| Wazuh Agent | WIN10-LAB |
| Network | VirtualBox NAT |
| Wazuh Server IP | 10.0.50.3 |
| Windows 10 IP | 10.0.50.4 |

## Attack Scenarios and Detection Results

### 1. Brute-Force Attack

**MITRE ATT&CK:** T1110 – Brute Force

Multiple failed Windows authentication attempts were simulated using PowerShell.

**Detection results:**
- Rule 60122: Logon Failure.
- Rule 60204: Multiple Windows Logon Failures.
- Maximum severity level: 10.

### 2. File Integrity Monitoring (FIM)

**MITRE ATT&CK:**
- T1565 – Data Manipulation.
- T1070.004 – File Deletion.

File creation, modification and deletion activities were performed in the monitored directory `C:\TP-FIM`.

**Detection results:**
- Rule 550: Integrity checksum changed.
- Rule 554: File added.
- Rule 553: File deleted.
- Maximum severity level: 7.

### 3. Suspicious Account Creation

**MITRE ATT&CK:**
- T1136.001 – Create Local Account.
- T1098 – Account Manipulation.

A test account was created, added to the local Administrators group and subsequently disabled.

**Detection results:**
- Rule 60109: User account enabled or created.
- Rule 60110: User account changed.
- Rule 60111: User account disabled or deleted.
- Rule 60154: Administrators Group Changed.
- Maximum severity level: 12.

## Results

All three simulated scenarios were successfully detected by Wazuh.

| Test | Attack Scenario | Maximum Alert Level | Result |
|---|---|---:|---|
| 1 | Brute Force | 10 | Detected |
| 2 | File Integrity Monitoring | 7 | Detected |
| 3 | Suspicious Account Creation | 12 | Detected |

The Wazuh dashboard confirmed that the Windows 10 agent was active and successfully transmitting security events.

## Challenges and Solutions

During deployment, several technical challenges were encountered:

- VirtualBox performance degradation caused by Hyper-V and VBS.
- Wazuh Indexer startup timeout.
- Virtual machine disk corruption following an improper shutdown.
- Network configuration between virtual machines.
- Windows endpoint agent enrollment.

The issues were investigated and addressed through systemd timeout adjustments, VM re-importation, network reconfiguration and improved VM backup procedures.

## Technologies and Tools

- Wazuh SIEM 4.14.11
- Oracle VirtualBox
- Windows 10 / Windows 11
- Amazon Linux 2023
- PowerShell
- MITRE ATT&CK
- File Integrity Monitoring (FIM)
- System and security event monitoring

## Repository Structure

```text
Wazuh-SIEM-Lab/
│
├── README.md
├── report/
│   └── CYB6033-Lab-Report.pdf
│
├── screenshots/
│   └── [Lab screenshots]
│
├── scripts/
│   ├── t1.ps1
│   ├── t2.ps1
│   └── t3.ps1
│
└── logs/
    └── [Selected sanitized logs]
```

## Conclusion

This laboratory demonstrates how Wazuh SIEM can monitor a Windows endpoint, correlate security events and detect suspicious activities.

The project provided practical experience in SIEM deployment, endpoint monitoring, security event analysis, attack simulation and incident detection.

**Academic Project:** CYB6033 – Cyber Threat Intelligence and Cyberattack Risk Analysis.
