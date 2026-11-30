# Home SOC Lab
A persistent, virtualized Security Operations Center (SOC) laboratory designed for practical cybersecurity training, security monitoring, incident investigation, and detection engineering.

**Project period:** November 23–30, 2026  
**Project type:** Independent cybersecurity portfolio project  
**Platform:** VMware Workstation Pro  
**Security monitoring platform:** Wazuh 4.14.10

**AI ASSISTANCE:** I have developed this project with AI-assisted technical guidance, troubleshooting, and documentation. 
All practical implementation, laboratory testing, and investigations were performed by me, with the documentation reviewed and edited before committing, for accuracy.

## Project Overview
The objective of this project was to design, deploy, and validate a functional SOC environment that supports controlled security investigations across Linux and Windows systems.
The laboratory was built from the ground up, covering network architecture, virtual infrastructure, centralized security monitoring, endpoint integration, firewall configuration, and detection validation.
Beyond its initial development, the environment serves as a permanent platform for continued cybersecurity education and future security projects.

## Network Architecture
![Home SOC Lab Network Architecture](architecture/home-soc-lab-architecture.png)

The laboratory operates on a dedicated host-only virtual network with static IP addressing. Temporary NAT connectivity is available for maintenance and software installation.

## Infrastructure

| Hostname | Operating System | IP Address | Role |
|---|---|---|---|
| soc-wazuh-01 | Ubuntu Server 24.04 LTS | 192.168.50.10 | Centralized security monitoring |
| soc-endpoint-01 | Ubuntu Desktop 26.04 | 192.168.50.20 | Monitored Linux endpoint |
| soc-endpoint-02 | Windows 11 Pro | 192.168.50.30 | Monitored Windows endpoint |
| soc-attacker-01 | Kali Linux | 192.168.50.100 | Controlled attack simulation |

### Technology Stack
- VMware Workstation Pro
- Wazuh Manager, Indexer, Dashboard and Filebeat
- Wazuh Linux and Windows agents
- Ubuntu Server and Desktop
- Windows 11 Pro
- Kali Linux
- OpenSSH
- Uncomplicated Firewall (UFW)
- Linux Journald
- Windows Event Log
- MITRE ATT&CK Framework
- Draw.io

## Implemented Capabilities
- Host-only virtual network architecture
- Static IPv4 addressing
- Centralized security event monitoring
- Linux and Windows endpoint integration
- Endpoint inventory and vulnerability visibility
- Authentication event monitoring
- Restricted SSH connectivity
- Endpoint firewall configuration
- Security alert investigation and classification
- Native detection rule analysis
- Controlled brute-force detection validation
- Authentication event correlation
- Operational documentation and snapshot management
  
## Operational Environment
The Wazuh Dashboard provides centralized security monitoring across Linux and Windows endpoints.

![Wazuh Dashboard](screenshots/01-wazuh-dashboard.png)

### Active Monitored Endpoints

![Active Wazuh Agents](screenshots/02-active-agents.png)

## Security Investigations

| Investigation | Description |
|---|---|
| [001 — AppArmor Denial](investigations/001-apparmor-denial.md) | Analysis of Linux mandatory access control alerts and benign security events |
| [002 — Authentication Failures](investigations/002-authentication-failures.md) | Investigation of repeated local authentication failures followed by successful authentication |
| [003 — SSH Brute Force](investigations/003-ssh-brute-force.md) | Controlled remote authentication simulation and high-severity event correlation |

## Detection Engineering
Existing Wazuh detection rules were examined and experimentally validated before considering custom rule development.
The controlled SSH authentication simulation successfully triggered the following native detection rules:

| Rule ID | Detection | Severity |
|---|---|---|
| 5760 | SSH authentication failure | 5 |
| 5763 | SSH brute-force activity | 10 |
| 40112 | Multiple authentication failures followed by successful authentication | 12 |

The results demonstrated the ability to correlate individual authentication events into higher-severity security alerts.
Custom rules were not introduced because existing detection capabilities satisfied the tested requirements. This decision reduced unnecessary duplication and maintenance overhead.

[Read the detection validation report](detection-engineering/native-rule-validation.md)

## Technical Documentation
- [Infrastructure and configuration](documentation/infrastructure.md)
- [Architectural design decisions](documentation/design-decisions.md)
- [Laboratory operational procedures](documentation/lab-operations.md)
- [Known limitations and future improvements](documentation/known-limitations.md)

## Skills Developed

### Infrastructure and Networking
- Virtual machine deployment and management
- Virtual network configuration
- Static IP addressing and routing
- TCP/IP connectivity validation
- Network boundary and firewall management

### Security Operations
- Security event analysis
- Alert triage and classification
- Authentication log investigation
- Event correlation and timeline reconstruction
- MITRE ATT&CK technique interpretation
- Incident escalation reasoning

### Engineering Practices
- Technical troubleshooting
- Architecture design and documentation
- Resource management
- Configuration validation
- Detection coverage assessment
- Maintainability and scope management

## Known Limitations
This laboratory is an educational environment and is not intended to represent a production-ready SOC.
Current limitations include host-only network isolation boundaries, hardware resource constraints, certificate trust configuration, clock synchronization, and limited detection coverage testing.
These limitations are documented alongside potential future improvements.

## Future Development
The initial infrastructure project establishes a foundation for continued practical learning.
Potential future activities include:

- Custom detection rule development
- Advanced security investigations
- Enhanced endpoint telemetry
- Network traffic monitoring
- Security automation using Python
- Active Directory monitoring
- OT and ICS security integration
- Simulated space infrastructure and satellite ground segment security monitoring
- Delay-Tolerant Networking (DTN) security experimentation

## Security and Ethical Considerations
All attack simulations were performed against authorized virtual machines within the designated laboratory environment.
The project does not involve unauthorized access to external systems.
Credentials, private keys, and sensitive configuration data are excluded from this repository.
