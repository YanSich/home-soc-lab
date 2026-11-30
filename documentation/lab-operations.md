# Laboratory Operational Procedures

## 1. Purpose
This document describes the standard procedures for operating, maintaining and validating the Home SOC Lab.
The objective is to maintain a consistent and reliable environment for security monitoring, controlled investigations and continued experimentation.

## 2. Standard Startup Procedure

### 2.1 Physical Host Preparation
- Verify sufficient available memory and storage.
- Launch VMware Workstation Pro.
- Confirm that the laboratory virtual network is available.
- Select the virtual machines required for the planned activity.

### 2.2 Wazuh Server Startup
Start soc-wazuh-01 before starting the monitored endpoints.
Verify the availability of the centralized monitoring services:

```bash
systemctl is-active wazuh-manager
systemctl is-active wazuh-indexer
systemctl is-active wazuh-dashboard
systemctl is-active filebeat
```

All four services should report an active state.
Access the Wazuh Dashboard from the physical host:

```text
https://192.168.50.10
```

### 2.3 Linux Endpoint Startup
Start soc-endpoint-01 and verify the Wazuh agent:

```bash
systemctl is-active wazuh-agent
```

Verify network configuration and manager connectivity:

```bash
ip -br addr
ip route
nc -zv -w 3 192.168.50.10 1514
```

When conducting SSH investigations, verify the SSH socket and firewall configuration:

```bash
systemctl is-active ssh.socket
sudo ufw status verbose
```

### 2.4 Windows Endpoint Startup
Start soc-endpoint-02 when Windows monitoring is required.
Verify the Wazuh agent using PowerShell:

```powershell
Get-Service WazuhSvc
```

Verify network configuration and manager connectivity:

```powershell
Get-NetIPAddress -AddressFamily IPv4
Get-NetRoute -AddressFamily IPv4
Test-NetConnection -ComputerName 192.168.50.10 -Port 1514
```

### 2.5 Attack Simulation Machine
Start soc-attacker-01 only when required for controlled security experimentation.
Verify its static IP address, routing configuration and connectivity to the designated laboratory target.
The attack simulation machine does not run a Wazuh agent.

## 3. Operational Readiness
Before conducting security investigations, verify:
- Required Wazuh services are active.
- Required monitored agents are connected.
- Dashboard accessibility.
- Correct static IP addressing.
- Maintenance NAT adapters are disconnected.
- No external default route is present on laboratory virtual machines.
- Relevant firewall restrictions are active.
- System timestamps and dashboard time filters are appropriate.
- Physical host resources remain within acceptable operating limits.

An active agent connection alone does not guarantee that every required security event is being collected or detected.

## 4. Security Investigation Workflow
The following workflow provides a consistent approach to laboratory investigations:
1. Identify the security alert.
2. Examine the associated event fields and original log.
3. Identify the affected endpoint, account and source of activity.
4. Review surrounding events.
5. Reconstruct the event timeline.
6. Evaluate possible benign and malicious explanations.
7. Assess severity and potential impact.
8. Determine appropriate escalation or further investigation.
9. Document findings, supporting evidence and limitations.

MITRE ATT&CK mappings are used to support investigation and contextual understanding. A technique mapping does not independently establish malicious activity.

## 5. Maintenance Procedure
When external connectivity is required:
1. Stop active attack simulations.
2. Create a snapshot if significant configuration changes are planned.
3. Temporarily connect the required virtual machine to the maintenance NAT network.
4. Perform the necessary software installation or updates.
5. Disconnect the maintenance adapter.
6. Verify routing configuration and internal connectivity.
7. Revalidate affected services and monitoring functionality.

Software updates should account for compatibility between Wazuh components and endpoint agents.

## 6. Resource Management
Virtual machines are operated according to the requirements of each investigation.
For example, the Windows endpoint may remain powered off during Linux-focused SSH investigations.
Physical host memory utilization and committed memory should be monitored when multiple virtual machines are active.

## 7. Snapshot Management
Snapshots are recommended:
- Before significant software installations.
- Before major network or security configuration changes.
- After successful infrastructure deployment milestones.
- Before experiments that may affect system stability.

Routine monitoring does not require a new snapshot after every session.
Snapshots provide convenient recovery points but do not replace independent backups.

## 8. Standard Shutdown Procedure
1. Complete active investigations and preserve relevant evidence.
2. Shut down the attack simulation machine.
3. Gracefully shut down monitored endpoints.
4. Shut down the Wazuh server.
5. Verify that the virtual machines are powered off.

Linux systems can be shut down using:

```bash
sudo shutdown -h now
```

Desktop operating systems may also be shut down through their graphical interfaces.
Forced power-off should be avoided unless normal shutdown procedures are unavailable.

## 9. Operational Security
- Conduct simulations only against authorized laboratory systems.
- Keep maintenance connectivity disabled during security simulations.
- Store credentials securely outside the public repository.
- Review screenshots and configuration excerpts before publication.
- Avoid unrestricted malware execution within the current laboratory architecture.

## Conclusion
Consistent operational procedures support repeatable security investigations, reliable monitoring and controlled infrastructure changes.
The laboratory is maintained as a persistent educational environment rather than a disposable, single-use deployment.
