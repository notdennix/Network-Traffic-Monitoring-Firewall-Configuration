# Network Traffic Monitoring & Firewall Configuration

A home lab that simulates a small real-world network: a pfSense firewall controlling traffic, Security Onion monitoring it, Kali Linux generating test traffic and simulated attacks, and an Active Directory domain as the monitored environment.

## Objectives

- Monitor and analyze network traffic using Security Onion
- Configure and manage firewall rules with pfSense
- Generate test traffic and simulate attacks using Kali Linux
- Build and join machines to an Active Directory domain for realistic monitoring

## Tools & Technologies

| Area | Tools |
| --- | --- |
| Virtualization | VMware Workstation |
| Firewall | pfSense |
| Monitoring / detection | Security Onion |
| Attack simulation | Kali Linux |
| Directory services | Active Directory |
| SIEM | Splunk (Universal Forwarder) |

## Lab Architecture

```text
Kali Linux (test traffic / attacks)
        │
        ▼
pfSense (WAN/LAN firewall, rules)
        │
        ▼
LAN ── Active Directory domain (users + joined machines)
        │
        └── Security Onion (traffic monitoring & detection)
```

## Steps Taken

### 1. Environment setup
- Installed pfSense as a VM with two NICs (WAN/LAN)
- Installed Security Onion with the appropriate NIC configuration for traffic monitoring
- Installed Kali Linux and verified network connectivity through the firewall

### 2. Firewall & domain configuration
- Configured pfSense interfaces and firewall rules
- Built an Active Directory lab domain
- Added a user to the Active Directory domain

### 3. Security monitoring with Splunk
Splunk is one of the most widely used SIEMs in cybersecurity — it aggregates logs and datasets from many sources and correlates them for searching, parsing, and indexing.

- Installed Ubuntu Server (default profile) with OpenSSH server
- Forwarded Windows event logs to Splunk using the Universal Forwarder

## Skills Demonstrated

- Firewall rule configuration (pfSense)
- Network traffic monitoring and analysis (Security Onion)
- Attack simulation and traffic generation (Kali Linux)
- Active Directory domain setup and user management
- Log forwarding into a SIEM (Splunk Universal Forwarder)
- Virtualized lab design (VMware Workstation)

## Related Project

- [Splunk SIEM Detection Lab](https://github.com/notdennix/Splunk-SIEM-Detection-Lab) — detection rules, dashboards, and a sample investigation built on the log pipeline from this lab.

## Author

Dennis Falade — IT Support / Workstation Deployment Technician building toward SOC and systems roles.
