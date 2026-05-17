# Mini SOC Lab using Splunk, Windows, Kali Linux & VirtualBox

## Project Overview

This project demonstrates the design and implementation of a fully isolated Security Operations Center (SOC) lab environment using VirtualBox, Splunk Enterprise, Ubuntu Server, Windows, and Kali Linux.

The primary objective of this lab was to simulate a real-world blue-team monitoring environment capable of:

* Centralized log collection
* SIEM deployment
* Windows event monitoring
* Security event analysis
* SPL (Search Processing Language) practice
* Threat monitoring
* Basic attack simulation preparation

The lab was intentionally configured in a completely isolated internal network to ensure safe experimentation without exposing traffic to the internet or the host machine.

> **Note on Screenshots & Configuration Values:** The IP addresses, hostnames, and specific configuration values documented in this README (such as `10.10.10.x`) are generalized placeholder values intended to illustrate the lab's structure clearly. As a result, the values you see in the embedded screenshots may differ slightly as they reflect the live execution of the lab.

---

# Architecture

## Virtual Machines Used

| VM            | Purpose                     |
| ------------- | --------------------------- |
| Ubuntu Server | Splunk Enterprise SIEM      |
| Windows 10/11 | Victim machine + Log source |
| Kali Linux    | Attacker machine            |

---

# Network Design

All virtual machines were connected through an isolated VirtualBox Internal Network.

## Internal Network Configuration

```text
Network Name: lab-net
Mode: Internal Network
```

## Static IP Configuration

| Machine              | IP Address  |
| -------------------- | ----------- |
| Ubuntu Splunk Server | 10.10.10.10 |
| Kali Linux           | 10.10.10.11 |
| Windows Machine      | 10.10.10.20 |

---

# Architecture Diagram

```text
                 [ Kali Linux ]
                     Attacker
                          |
                          |
                   Internal Network
                        (lab-net)
                          |
        ----------------------------------------
        |                                      |
        |                                      |
[ Ubuntu Server ]                    [ Windows 10/11 ]
  Splunk Enterprise                    Victim Machine
      10.10.10.10                         10.10.10.20
```

---

# Objectives

The goals of this project were:

* Build an isolated cybersecurity lab
* Deploy and configure Splunk Enterprise
* Configure centralized log ingestion
* Monitor Windows Event Logs using Splunk
* Practice Splunk Search Processing Language (SPL)
* Understand SOC workflows and SIEM operations
* Prepare a scalable environment for future threat hunting and attack simulation

---

# Technologies Used

| Category          | Technology                               |
| ----------------- | ---------------------------------------- |
| Virtualization    | VirtualBox                               |
| SIEM Platform     | Splunk Enterprise                        |
| Operating Systems | Ubuntu Server, Windows 10/11, Kali Linux |
| Log Forwarding    | Splunk Universal Forwarder               |
| Query Language    | SPL (Search Processing Language)         |
| Networking        | Internal VirtualBox Network              |
| Scripting         | Bash, PowerShell                         |

---

# Hardware Specifications

## Host Machine

| Component | Specification   |
| --------- | --------------- |
| RAM       | 16 GB           |
| CPU       | 10 Cores        |
| Storage   | SSD Recommended |

## VM Resource Allocation

| VM            | CPU       | RAM  |
| ------------- | --------- | ---- |
| Ubuntu Splunk | 2–4 Cores | 8 GB |
| Windows       | 2 Cores   | 4 GB |
| Kali Linux    | 2 Cores   | 4 GB |

---

# Phase 1 — Lab Setup

## Step 1 — Install VirtualBox

Oracle VirtualBox was installed on the host machine to create and manage the virtual lab environment.

---

## Step 2 — Create Virtual Machines

Three separate VMs were created:

* Ubuntu Server VM
* Windows 10/11 VM
* Kali Linux VM

![VirtualBox Overview](screenshots/virtualbox_overview.png)

---

## Step 3 — Configure Internal Network

Each VM was configured with:

```text
Adapter 1 → Internal Network → lab-net
```

This ensured:

* VM-to-VM communication
* No internet access
* No communication with the host machine
* Safe attack simulation environment

![Internal Network Configuration](screenshots/internal_network.png)

---

## Step 4 — Configure Static IP Addresses

### Ubuntu

```bash
sudo nano /etc/netplan/01-netcfg.yaml
```

Configured static IP:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 10.10.10.10/24
```

Apply configuration:

```bash
sudo netplan apply
```

---

### Kali Linux

Configured static IP:

```text
10.10.10.11
```

---

### Windows

Configured static IP manually:

```text
10.10.10.20
```

![Static IP Configuration](screenshots/ip_addresses.png)

---

## Step 5 — Network Verification

Connectivity tests were performed:

### Example

```bash
ping 10.10.10.10
```

Results confirmed:

* Successful VM communication
* Proper internal segmentation
* No internet connectivity

---

# Phase 2 — Splunk Deployment & Log Ingestion

## Step 1 — Install Splunk Enterprise on Ubuntu

### Update Ubuntu

```bash
sudo apt update && sudo apt upgrade -y
```

---

### Download Splunk

```bash
wget -O splunk.deb 'https://download.splunk.com/products/splunk/releases/9.2.1/linux/splunk-9.2.1-94b76f0b8db1-linux-amd64.deb'
```

---

### Install Splunk

```bash
sudo dpkg -i splunk.deb
```

---

### Enable Boot Start

```bash
sudo /opt/splunk/bin/splunk enable boot-start
```

---

### Start Splunk

```bash
sudo /opt/splunk/bin/splunk start
```

An admin username and password were configured during setup.

---

# Step 2 — Access Splunk Web

Splunk Web was accessed from:

```text
http://10.10.10.10:8000
```

![Splunk Dashboard](screenshots/splunk_login_ubuntu.png)

---

# Step 3 — Configure Splunk Receiving Port

Inside Splunk Web:

```text
Settings → Forwarding and Receiving
```

Configured receiving port:

```text
9997
```

This port was used for log forwarding from the Windows machine.

![Splunk Receiving Port 9997](screenshots/splunk_receiving_port.png)

---

# Step 4 — Install Splunk Universal Forwarder

The Splunk Universal Forwarder was installed on the Windows VM.

Configured Splunk server:

```text
10.10.10.10:9997
```

---

# Step 5 — Configure Windows Event Log Forwarding

The following Windows Event Logs were configured for forwarding:

* Security Logs
* System Logs
* Application Logs

![Splunk Forwarder Configuration](screenshots/splunk_forwarder_configure.png)

---

## PowerShell Commands

### Security Logs

```powershell
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" add monitor "WinEventLog://Security"
```

---

### System Logs

```powershell
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" add monitor "WinEventLog://System"
```

---

### Application Logs

```powershell
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" add monitor "WinEventLog://Application"
```

---

### Restart Universal Forwarder

```powershell
Restart-Service SplunkForwarder
```

---

# Step 6 — Verify Log Ingestion

Splunk searches were used to verify successful ingestion.

## Security Logs

```spl
index=* source="WinEventLog:Security"
```

---

## System Logs

```spl
index=* source="WinEventLog:System"
```

---

## Application Logs

```spl
index=* source="WinEventLog:Application"
```

---

# SPL (Search Processing Language) Practice

Several SPL queries were practiced for event analysis and monitoring.

![SPL Search Results](screenshots/splunk_spl.png)

---

## View All Logs

```spl
index=*
```

---

## Search by Host

```spl
index=* host="WINDOWS-VM"
```

---

## Failed Login Attempts

```spl
index=* EventCode=4625
```

---

## Successful Logins

```spl
index=* EventCode=4624
```

---

## Search for PowerShell Activity

```spl
index=* powershell
```

---

## Count Events by Source

```spl
index=* | stats count by source
```

---

## Count Events by Host

```spl
index=* | stats count by host
```

---

## Top Event Codes

```spl
index=* | top EventCode
```

---

## Events Over Time

```spl
index=* | timechart count
```

---

## Display Selected Fields

```spl
index=* | table _time host source EventCode
```

---

# Skills Demonstrated

## SIEM & SOC Skills

* SIEM deployment
* Log ingestion
* Event monitoring
* Windows log analysis
* SPL querying
* Threat monitoring
* Blue-team fundamentals

---

## Infrastructure Skills

* Virtualization
* Network segmentation
* Static IP configuration
* Linux administration
* Windows administration

---

## Security Skills

* Windows Event Monitoring
* Event analysis
* Log correlation
* Internal network isolation
* Security telemetry collection

---

# Challenges Faced

Several technical challenges were encountered and resolved during implementation:

* Internal network configuration issues
* Windows Firewall restrictions
* Splunk receiving port configuration
* Universal Forwarder configuration issues
* Splunk service troubleshooting
* Event forwarding validation
* Port accessibility verification

---

# Future Improvements

Future enhancements planned for this lab include:

* Sysmon integration
* Threat hunting workflows
* Attack simulation
* Splunk dashboards
* Sigma rule implementation
* Suricata IDS integration
* Zeek network monitoring
* Automated alerting
* MITRE ATT&CK mapping

---

# Screenshots

All screenshots from the implementation have been appropriately embedded in the relevant sections above. The original files are stored in the `screenshots/` directory.

---

# GitHub Repository Structure

```text
Mini-SOC-Lab/
│
├── README.md
├── screenshots/
├── configs/
├── scripts/
└── documentation/
```

---

# Resume Description

## Short Version

Built a fully isolated SOC lab using Splunk Enterprise, VirtualBox, Windows, Kali Linux, and Ubuntu Server to practice SIEM deployment, centralized log collection, and security event analysis using SPL.

---

## Detailed Version

Designed and deployed a fully isolated Security Operations Center (SOC) lab using VirtualBox, Ubuntu Server, Windows, and Kali Linux. Configured Splunk Enterprise for centralized log ingestion and performed Windows event analysis using Splunk Search Processing Language (SPL). Implemented internal network segmentation, static IP configuration, and endpoint log forwarding through Splunk Universal Forwarder.

---

# Conclusion

This project demonstrates practical hands-on experience with:

* SIEM deployment
* Splunk administration
* Windows event monitoring
* Log ingestion pipelines
* SPL querying
* SOC infrastructure setup
* Security monitoring workflows

The lab establishes a strong foundation for future work in:

* Threat hunting
* Detection engineering
* Blue-team operations
* Security analytics
* Incident response
