# DG Interns Hub – Week 4

## SIEM in Practice: Splunk, Wazuh and Log Ingestion

### 1. Project Overview

The objective of Week 4 was to understand SIEM architecture, collect endpoint and network logs, perform security searches, create detection rules, generate alerts and investigate suspicious activities.

The practical implementation focused on Splunk Enterprise, Splunk Universal Forwarder, Windows Security logs, Sysmon and Ubuntu authentication logs.

### 2. Objectives

- Understand SIEM architecture and log ingestion.
- Learn Splunk Search Processing Language (SPL).
- Collect Windows and Linux security logs.
- Create security detection searches.
- Configure scheduled alerts.
- Build a SOC monitoring dashboard.
- Investigate suspicious activities and document triage findings.
- Understand Wazuh architecture, agents, decoders and rules.

### 3. Lab Environment

| Component | Details |
|---|---|
| SIEM Platform | Splunk Enterprise 10.6.1.1 |
| Operating System | Ubuntu Server 24.04 LTS |
| Windows Endpoint | Windows 11 |
| Forwarder | Splunk Universal Forwarder |
| Endpoint Monitoring | Sysmon |
| Attacker Machine | Kali Linux |
| Linux Log Source | `/var/log/auth.log` |
| Splunk Index | `lab` |
| Splunk Receiving Port | 9997 |

### 4. Network Configuration

| Machine | IP Address |
|---|---|
| Ubuntu Splunk Server | 192.168.144.130 |
| Windows VMware Network Adapter | 192.168.144.1 |
| Kali Linux | 192.168.144.128 |

Network communication between Windows and the Splunk server was verified using TCP port 9997.

### 5. Practical Implementation

#### A. Splunk Installation

- Installed Splunk Enterprise on Ubuntu.
- Configured a dedicated Splunk service user.
- Started and verified the Splunk service.
- Created the `lab` index.
- Enabled the receiving port 9997.

#### B. Windows Log Ingestion

- Installed Splunk Universal Forwarder on Windows 11.
- Configured the forwarding destination as `192.168.144.130:9997`.
- Configured Windows Security log collection.
- Configured Sysmon Operational log collection.
- Verified successful event ingestion in Splunk.

#### C. Linux Log Ingestion

- Configured Splunk to monitor `/var/log/auth.log`.
- Added the Splunk user to the `adm` group for log access.
- Configured the `linux_secure` sourcetype.
- Verified Ubuntu authentication events in the `lab` index.

### 6. SPL Detections

Five SPL searches were prepared:

1. Failed Windows logons – Event ID 4625.
2. PowerShell process creation – Sysmon Event ID 1.
3. New user account creation – Event ID 4720.
4. SSH authentication failures grouped by source IP.
5. Rare parent-child process combinations.

The searches were saved separately in the `Detections/SPL_Searches` folder.

**Detection validation note:** The initial Event ID 4625 search did not return a matching event during the lab test. The search was prepared, but successful detection of a 4625 event was not confirmed.

### 7. Scheduled Alerts

Two scheduled alerts were configured:

- Week4 – SSH Brute Force Detection.
- Week4 – PowerShell Process Detection.

The alerts use scheduled SPL searches and the Add to Triggered Alerts action.

### 8. SOC Monitoring Dashboard

A four-panel Splunk dashboard was created.

The panels display:

1. Total security events over time.
2. SSH failed logins by source IP.
3. PowerShell process execution.
4. New Windows user account creation.

Dashboard name: **Week 4 SOC Monitoring Dashboard**

### 9. Attack-to-Alert Investigation

The practical exercises included:

- SSH password-guessing simulation using Hydra against the laboratory Ubuntu SSH server.
- Nmap scanning of the laboratory target.
- Analysis of authentication and network-related activity.

The SSH brute-force detection was mapped to:

**MITRE ATT&CK T1110 – Brute Force**

### 10. SOC Triage Notes

Three investigation notes were prepared:

- SSH Brute Force.
- PowerShell Process Execution.
- New Windows User Account Creation.

Each note includes Who, What, When, Where, Why, verdict and next steps.

### 11. TryHackMe Training

The following rooms were completed:

1. Introduction to SIEM.
2. Splunk: Exploring SPL.

Separate writeups and completion evidence are stored in the `Writeups` folder.

### 12. Theory and Documentation

Eight separate theory documents were prepared covering:

- SIEM architecture and components.
- Log ingestion methods.
- SPL basics.
- Wazuh architecture, decoders and rules.
- Detection outcomes and alert tuning.
- Brute-force detection and MITRE ATT&CK T1110.
- Correlation rules, thresholds, baselines and allowlists.
- SOC tiers and the alert lifecycle.

### 13. Cheat Sheets

Two cheat sheets were created:

- SPL Command – Meaning – Example.
- SIEM Alert – Likely Cause – First Check.

### 14. LinkedIn Activity

Two LinkedIn posts were published:

- Concept post: Why Logs Alone Are Not Enough – What a SIEM Adds.
- Weekly post: Week 4 – SIEM in Practice.

LinkedIn post URLs:

- Concept Post: [Insert actual LinkedIn post URL]
- Weekly Post: [Insert actual LinkedIn post URL]

### 15. Tools and Technologies

- Splunk Enterprise
- Splunk Universal Forwarder
- Sysmon
- Ubuntu Linux
- Windows 11
- Kali Linux
- Hydra
- Nmap
- TryHackMe
- SPL

### 16. Wazuh Implementation Scope

Due to available hardware resources, Splunk was selected as the primary SIEM for the full practical implementation.

Wazuh architecture, agents, decoders and rules were studied in the theoretical documentation. A complete Wazuh deployment and custom-rule test are not claimed as completed practical work.

### 17. Folder Structure

```text
DG Interns Hub
└── Week 4
    ├── Notes
    ├── Writeups
    ├── Findings
    │   ├── Splunk
    │   ├── Windows
    │   ├── Sysmon
    │   ├── Ubuntu
    │   ├── Attack-to-Alert
    │   ├── Alerts
    │   └── Triage
    ├── Detections
    │   ├── SPL_Searches
    │   ├── Scheduled_Alerts
    │   ├── Dashboard
    │   └── Wazuh_Rule
    ├── Cheat Sheet
    ├── README.md
    ├── Week_4_Report.pdf
    └── Week_4_Presentation.pptx
```

### 18. Conclusion

Week 4 provided practical experience with SIEM installation, endpoint log collection, Linux authentication monitoring, SPL searches, scheduled alerts and dashboard development.

The implementation demonstrated how security events can be collected from different systems and analyzed centrally using Splunk.

It also improved my understanding of detection logic, MITRE ATT&CK mapping, alert investigation and SOC documentation.

The project established a practical foundation for further learning in SIEM engineering, threat detection and Security Operations Center activities.
