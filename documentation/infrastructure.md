# Infrastructure Documentation

## 1. Overview
The Home SOC Lab consists of four virtual machines deployed on a single physical workstation using VMware Workstation Pro.
The infrastructure provides centralized security monitoring, cross-platform endpoint telemetry and a controlled environment for security investigations and attack simulations.

## 2. Physical Host

| Component | Specification |
|---|---|
| Operating system | Windows 11 Pro |
| Processor | AMD Ryzen 9 7900 |
| CPU cores | 12 physical cores |
| Memory | 32 GB RAM |
| Hypervisor | VMware Workstation Pro |
| Storage | SSD with dedicated virtual machine partition |

Virtual machine resources were allocated according to operational requirements while accounting for the physical host's available memory and processing capacity.

## 3. Virtual Machine Inventory

| Hostname | Operating System | RAM | vCPU | Virtual Disk |
|---|---|---|---|---|
| soc-wazuh-01 | Ubuntu Server 24.04 LTS | 8 GB | 4 | 80 GB |
| soc-endpoint-01 | Ubuntu Desktop 26.04 | 4 GB | 2 | 40 GB |
| soc-endpoint-02 | Windows 11 Pro | 6 GB | 2 | 80 GB |
| soc-attacker-01 | Kali Linux | 4 GB | 2 | 80 GB |

The combined virtual machine memory allocation is 22 GB. Virtual machines are operated selectively according to investigation requirements to avoid excessive resource consumption on the physical host.

## 4. Network Architecture

![Network Architecture](../architecture/home-soc-lab-architecture.png)

### 4.1 Primary Laboratory Network

| Parameter | Configuration |
|---|---|
| Virtual network | VMnet2 |
| Network type | Host-only |
| Network address | 192.168.50.0/24 |
| Subnet mask | 255.255.255.0 |
| DHCP | Disabled |
| Address assignment | Static |
| Default gateway | None during normal laboratory operations |

### 4.2 IP Address Allocation

| Device | IPv4 Address |
|---|---|
| Physical host virtual adapter | 192.168.50.1 |
| Wazuh server | 192.168.50.10 |
| Linux endpoint | 192.168.50.20 |
| Windows endpoint | 192.168.50.30 |
| Attack simulation machine | 192.168.50.100 |

### 4.3 Maintenance Connectivity
VMware's NAT network (VMnet8) provides temporary external connectivity for software installation, package updates and maintenance.
Maintenance adapters are disconnected during normal laboratory operations.
The host-only network reduces exposure to external networks but does not constitute complete isolation from the physical host.

## 5. Centralized Security Monitoring

### soc-wazuh-01
The Wazuh server operates as an all-in-one deployment using Wazuh 4.14.10.

| Component | Responsibility |
|---|---|
| Wazuh Manager | Event processing, decoding, rule evaluation and alert generation |
| Wazuh Indexer | Indexing, storage and search of security data |
| Wazuh Dashboard | Visualization, investigation and security management |
| Filebeat | Forwarding generated security alerts to the indexer |

The dashboard is accessed from the physical host through HTTPS using the host-only network.

## 6. Monitored Endpoints

### soc-endpoint-01 — Linux
- Operating system: Ubuntu Desktop 26.04
- Wazuh agent ID: 001
- Wazuh agent version: 4.14.10
- Static IPv4 address: 192.168.50.20
- OpenSSH server
- UFW firewall
  
Observed security telemetry includes Linux authentication events, sudo activity, AppArmor denials and SSH authentication events.

### soc-endpoint-02 — Windows
- Operating system: Windows 11 Pro
- Wazuh agent ID: 002
- Wazuh agent version: 4.14.10
- Static IPv4 address: 192.168.50.30
- Virtual TPM and Secure Boot enabled
  
Windows Security Event Log collection was validated through controlled failed and successful authentication events.

## 7. Attack Simulation Machine

### soc-attacker-01
- Operating system: Kali Linux
- Static IPv4 address: 192.168.50.100
- Wazuh agent: Not installed

The machine provides a controlled source of security-related activity for detection validation and incident investigation.
Its initial use involved SSH authentication simulations against the monitored Linux endpoint.

## 8. Communication Ports

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH authentication and remote access |
| 443 | TCP | Wazuh Dashboard HTTPS access |
| 1514 | TCP | Wazuh agent communication |
| 1515 | TCP | Wazuh agent enrollment |
| 55000 | TCP | Wazuh Manager API |
| 9200 | TCP | Wazuh Indexer API |
| 9300 | TCP | Wazuh Indexer transport |

Wazuh agents initiate connections to the manager.
The indexer API and transport services were observed listening on loopback addresses. The table describes service purposes and does not represent a comprehensive firewall allowlist.

## 9. Security Controls
The laboratory implements the following controls:
- Dedicated host-only virtual network.
- Static IPv4 addressing without a default gateway during normal operations.
- Temporary maintenance connectivity.
- Disabled IP forwarding on the Wazuh server.
- UFW firewall on the Linux endpoint.
- Default denial of incoming connections on the Linux endpoint.
- SSH access restricted to the designated attack simulation machine's source IP address.
- Virtual machine snapshots at significant infrastructure milestones.

The SSH restriction was validated by confirming successful connectivity from the Kali Linux machine and unsuccessful TCP connectivity from the physical host.

## 10. Infrastructure Validation
The following functionality was successfully validated during project development:
- Static IP configuration persistence on the Linux virtual machines.
- Internal network connectivity.
- Absence of an external IPv4 route during normal laboratory operations.
- Wazuh service availability.
- Linux and Windows agent registration.
- Agent-to-manager communication.
- Dashboard accessibility.
- Linux and Windows authentication event monitoring.
- SSH firewall restrictions.
- Native authentication detection and correlation rules.

## 11. Infrastructure Status
The infrastructure is operational and suitable for continued educational security monitoring, controlled investigations and detection experimentation.
It is not intended for production deployment or unrestricted malware analysis.
Remaining security and operational limitations are documented in [Known Limitations](known-limitations.md).
