# Enterprise Network Monitoring & Incident Response Lab

## Overview

This project is a hands-on enterprise network lab designed to demonstrate practical skills in network infrastructure, monitoring, troubleshooting, incident response, packet analysis, and basic automation.

The lab combines a simulated enterprise network built using Cisco Packet Tracer with a separate Linux monitoring environment running on VMware.

The project focuses on practical implementation, troubleshooting, incident documentation, and building a portfolio of infrastructure and security operations skills.

## Objectives

- Design and build a simulated enterprise network
- Configure network devices and endpoints
- Implement basic network services
- Monitor system availability and performance
- Configure monitoring triggers and alerts
- Simulate and investigate network and system incidents
- Troubleshoot issues using a structured methodology
- Analyze network traffic using Wireshark
- Review Linux system and authentication logs
- Document incidents and root causes
- Develop Python-based system monitoring automation
- Schedule automated monitoring tasks using cron
- Maintain project documentation using Git and GitHub

## Technologies

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network topology design and simulation |
| Wireshark | Network packet analysis |
| Ubuntu Server | Linux monitoring environment |
| Zabbix | Infrastructure and performance monitoring |
| Zabbix Agent 2 | Collects monitoring data |
| MariaDB | Zabbix database |
| Apache | Web server for Zabbix frontend |
| Python | System health monitoring and automation |
| Linux Cron | Scheduled execution of monitoring scripts |
| Git | Version control |
| GitHub | Project hosting and portfolio documentation |
| VMware | Virtualization environment |

## Architecture

The project is organized into two separate lab environments.

### 1. Enterprise Network Environment

The simulated enterprise network is designed and configured using Cisco Packet Tracer.

**Components:**

- Cisco 2911 Router — default gateway and DHCP configuration
- Cisco 2960 Switch — connects network devices
- Three client PCs — simulated user endpoints
- One application server — DNS and HTTP services

**Network design:**

- Network: `192.168.10.0/24`
- Default Gateway: `192.168.10.1`
- Application Server: `192.168.10.20`

### 2. Monitoring Environment

A separate Ubuntu Server virtual machine is used for monitoring and automation activities.

**Components:**

- Ubuntu Server 26.04.1 LTS
- Zabbix Server 7.0.32
- Zabbix Agent 2
- MariaDB
- Apache
- Python system health monitoring script

The monitoring environment runs on VMware and is used to monitor system-level metrics, review logs, validate alerts, and perform automation exercises.

### Architecture Diagram

![Enterprise Network Topology](architecture/network-topology-v1.png)

The Packet Tracer topology file is available at:

`architecture/enterprise-network-lab-day2.pkt`

**Note:** The Packet Tracer network and VMware monitoring server are maintained as separate lab environments. The project demonstrates network configuration, monitoring, troubleshooting, incident investigation, and automation across these environments.

## Initial Network Topology

The initial simulated network consists of:

- 1 Cisco 2911 router
- 1 Cisco 2960 switch
- 3 client PCs
- 1 application server

### Network Addressing

| Parameter | Value |
|---|---|
| Network | `192.168.10.0/24` |
| Default Gateway | `192.168.10.1` |

### Devices and IP Addresses

| Device | IP Address |
|---|---|
| EDGE-RTR | `192.168.10.1` |
| CLIENT-01 | `192.168.10.11` |
| CLIENT-02 | `192.168.10.12` |
| CLIENT-03 | `192.168.10.13` |
| APP-SRV | `192.168.10.20` |

## Project Progress

The project is being developed through multiple phases covering network infrastructure, monitoring, troubleshooting, incident response, and automation.

### Completed Activities

| Day | Activity | Status |
|---|---|---|
| Day 1 | Git and GitHub project setup | Completed |
| Day 2 | Enterprise network topology using Packet Tracer | Completed |
| Day 3 | IP addressing and network planning | Completed |
| Day 4 | DHCP configuration | Completed |
| Day 5 | DNS and HTTP configuration | Completed |
| Day 6 | Network traffic analysis using Wireshark | Completed |
| Day 7 | DNS resolution failure incident investigation | Completed |
| Day 8 | Ubuntu monitoring server setup | Completed |
| Day 9 | Zabbix installation and agent monitoring | Completed |
| Day 10 | CPU and memory monitoring; filesystem discovery investigation | Completed |
| Day 11 | Network interface monitoring and dashboard configuration | Completed |
| Day 12 | CPU trigger configuration and alert validation | Completed |
| Day 13 | High CPU utilization incident investigation and report | Completed |
| Day 14 | Python system health monitoring and logging | Completed |
| Day 15 | Automated monitoring using Linux cron | Completed |
| Day 16 | Linux system and service log monitoring | Completed |
| Day 17 | SSH authentication log and security event investigation | Completed |
| Day 18 | Python monitoring enhancement with overall health status | Completed |

## Monitoring Environment

| Parameter | Configuration |
|---|---|
| Monitoring Platform | Zabbix 7.0.32 |
| Operating System | Ubuntu Server 26.04.1 LTS |
| Monitoring Agent | Zabbix Agent 2 |
| Database | MariaDB |
| Web Server | Apache |
| Virtualization | VMware |
| Network Interface | `ens33` |

## Monitoring Capabilities

The monitoring environment includes the following validated capabilities:

- CPU utilization monitoring
- Memory utilization monitoring
- Server availability monitoring
- Network interface monitoring
- Incoming and outgoing network traffic monitoring
- Network packet errors and discards monitoring
- Zabbix dashboard visualization
- CPU threshold trigger configuration
- Alert generation and recovery validation

Filesystem discovery was investigated during the project. Its successful configuration has not been confirmed.

## Python System Health Monitoring

A Python script was developed to monitor system resource utilization on the Ubuntu server.

**Script location:**

` scripts/system_health_check.py`

### Metrics Collected

- CPU utilization
- Memory utilization
- Disk utilization

### Configured Thresholds

| Metric | Threshold |
|---|---|
| CPU | 80% |
| Memory | 85% |
| Disk | 85% |

The script reports normal or warning status based on the configured thresholds.

It also generates a consolidated system health summary containing the current CPU, memory, and disk readings.

### Logging

The script writes timestamped monitoring entries to:

`system_health.log`

The log includes individual resource status messages and the overall system health summary.

### Automation

The script is scheduled using Linux cron to execute every five minutes.

```bash
*/5 * * * * /usr/bin/python3 /home/gangster/system_health_check.py
```

The scheduled execution was verified by observing timestamped log entries at five-minute intervals.

## Incident Reports

The project includes documented incident investigation exercises.

| Incident ID | Incident | Focus |
|---|---|---|
| INC-001 | DNS Resolution Failure | DNS troubleshooting and root cause analysis |
| INC-002 | Zabbix Agent Unavailable | Monitoring service troubleshooting |
| INC-003 | High CPU Utilization | CPU alert investigation and recovery validation |

Incident reports are stored in the `incidents/` directory.

## Linux Log Monitoring and Security Investigation

Linux logging tools were used to review system and authentication activity.

Activities included:

- Reviewing system warnings and errors using `journalctl`
- Inspecting SSH service logs
- Reviewing authentication events in `/var/log/auth.log`
- Identifying successful SSH authentication
- Searching for failed password attempts and invalid usernames
- Reviewing `sudo` and cron-related activity

The investigation commands returned no matching failed-password or invalid-user events in the searched log output during the exercise.

## Repository Structure

```text
enterprise-network-monitoring-lab/
│
├── architecture/
│   ├── enterprise-network-lab-day2.pkt
│   └── network-topology-v1.png
│
├── configurations/
│
├── documentation/
│   ├── dhcp.md
│   ├── dns.md
│   ├── ip-addressing.md
│   ├── monitoring.md
│   └── wireshark-analysis.md
│
├── incidents/
│   ├── INC-001-DNS-Resolution-Failure.md
│   ├── INC-002-zabbix-agent-unavailable.md
│   └── INC-003-High-CPU-Utilization.md
│
├── monitoring/
│
├── scripts/
│   └── system_health_check.py
│
├── wireshark/
│   ├── arp-analysis.png
│   ├── dns-analysis.png
│   └── icmp-analysis.png
│
├── enterprise-network-monitoring-lab.txt
└── README.md
```

## Learning Outcomes

Through this project, I have gained practical experience in:

- Network topology design and IP addressing
- DHCP, DNS, and HTTP configuration
- Network traffic analysis using Wireshark
- Linux server administration
- Zabbix installation and monitoring configuration
- Monitoring trigger and alert validation
- Incident investigation and documentation
- Linux system and authentication log analysis
- Python-based system monitoring
- Cron-based task scheduling
- Git and GitHub project management

## Future Improvements

Planned improvements include:

- Completing and validating filesystem discovery in Zabbix
- Expanding monitoring and alerting scenarios
- Improving Python monitoring and reporting
- Adding further incident investigation exercises
- Completing final project documentation and portfolio review

## Author

Ganesh