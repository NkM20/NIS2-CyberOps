# NIS 2 — Cybersecurity Compliance & Operations

An integrated cybersecurity operations project simulating a real-world SME environment under the **NIS 2 Directive**. Developed as part of the *Cybersecurity Compliance and Operations* course in the Master's in Informatics at IPB.

## Overview

This project covers the full cybersecurity operational lifecycle for a fictional SME (**FlexiFab**) — from infrastructure design to incident response. The entire environment runs in a virtualized lab with segmented networks, monitored endpoints, and deliberately vulnerable services for security testing.

## Architecture

```
                    ┌─────────────┐
                    │   pfSense   │
                    │  (Firewall) │
                    └──────┬──────┘
           ┌───────────────┼───────────────┐
           │               │               │
     ┌─────┴─────┐  ┌─────┴─────┐  ┌─────┴─────┐
     │  VLAN 10  │  │  VLAN 20  │  │  VLAN 30  │
     │ User Zone │  │Production │  │ Data Zone │
     │ Win11/Kali│  │ Web Server│  │ PostgreSQL│
     └───────────┘  └───────────┘  └───────────┘
                                         │
                                   ┌─────┴─────┐
                                   │  VLAN 40  │
                                   │  SecOps   │
                                   │Wazuh/IRIS │
                                   └───────────┘
```

### Network Segmentation (VLANs)

| VLAN | Network | Purpose | Security Level |
|------|---------|---------|----------------|
| WAN | 172.16.100.128 | Internet Access | Untrusted |
| VLAN 10 | 172.16.10.0/24 | User Zone | Low |
| VLAN 20 | 172.16.20.0/24 | Production Zone | Medium |
| VLAN 30 | 172.16.30.0/24 | Data Zone | High |
| VLAN 40 | 172.16.40.0/24 | SecOps Zone | Critical |

## Project Scope

### 1. Planning & Infrastructure Design
- Segmented network with pfSense firewall and strict inter-VLAN rules
- FlexiFab web application (Apache) with intentional vulnerabilities for testing

### 2. Risk Analysis (ISO/IEC 27005 & NIST CSF)
- Qualitative risk assessment using Likelihood × Impact matrix
- Aligned with Portuguese CNCS guidelines and NIS 2 Art. 21
- Risk register covering SQL injection, broken authentication, data leaks, network exposure

### 3. Asset & Vulnerability Management
- Network asset inventory and VLAN-based security zones
- Granular pfSense firewall rules enforcing least-privilege traffic control
- Wazuh agents deployed on all systems for centralized monitoring

### 4. Security Monitoring (SIEM)
- **Wazuh** for log collection, event correlation, and alerting
- **NetBox** for infrastructure documentation
- Real-time alert generation for exploitation attempts

### 5. Vulnerability Assessment
- **OpenVAS** scanning across all VLANs
- CVE identification and severity classification
- Controlled assessment in segmented environment

### 6. Auditing & Penetration Testing
- **External auditing** via lecturer-provided VPN (simulated real-world pentest)
- **Internal vulnerability identification** and exploitation
- Regulatory compliance assessment against NIS 2 requirements

### 7. Incident Response & Digital Forensics
- Incident response framework (detection, containment, eradication, recovery)
- **DFIR-IRIS** for incident management and case tracking
- Evidence collection and forensic analysis

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| **pfSense** | Firewall, VLAN routing, traffic control |
| **Wazuh** | SIEM, log monitoring, alerting |
| **OpenVAS** | Vulnerability scanning |
| **DFIR-IRIS** | Incident response & case management |
| **NetBox** | Infrastructure documentation |
| **Kali Linux** | Penetration testing |
| **VirtualBox** | Lab virtualization |

## Frameworks & Standards

- **NIS 2 Directive** — EU cybersecurity regulation compliance
- **ISO/IEC 27005** — Risk management methodology
- **ISO/IEC 27001** — Information security management
- **NIST CSF** — Cybersecurity Framework (Identify, Protect, Detect, Respond)
- **CNCS/QNRCS** — Portuguese National Cybersecurity Reference Framework

## Documentation

See [`NIS2_Cybersecurity_Operations_Report.pdf`](NIS2_Cybersecurity_Operations_Report.pdf) for the full project report including:
- Infrastructure diagrams and VLAN configurations
- Risk assessment matrices and treatment strategies
- Firewall rule tables
- Vulnerability scan results
- Penetration testing evidence
- Incident response procedures and forensic analysis

## Team

- Fernando Marques (a44841)
- Adriano Pinto (a56539)
- Bruno Lobo (a54916)

*Master in Informatics — Instituto Politécnico de Bragança, 2025/2026*
