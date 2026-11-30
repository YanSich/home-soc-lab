# Architectural Design Decisions

## Overview
This document explains the reasoning behind the architectural and operational decisions made during the development of the Home SOC Lab.
The primary design priorities were educational value, simplicity, resource efficiency, maintainability and controlled security experimentation.

## 1. Host-Only Networking
**Decision:** Use a dedicated host-only virtual network with static IPv4 addressing.

**Rationale:**
The laboratory requires internal communication between virtual machines without unnecessary exposure to external networks. Static addressing provides predictable connectivity and simplifies infrastructure management and security investigations.

**Trade-off:**
Host-only networking does not provide complete isolation from the physical host. The host retains a virtual network adapter for management purposes.

## 2. Temporary NAT Connectivity
**Decision:** Use temporary NAT connectivity for software installation and maintenance.

**Rationale:**
The laboratory requires occasional access to external package repositories and software updates. Permanently removing external connectivity would complicate maintenance.
NAT adapters are disconnected during normal laboratory operations to reduce unnecessary exposure.

## 3. All-in-One Wazuh Deployment
**Decision:** Deploy the Wazuh Manager, Indexer and Dashboard on a single virtual machine.

**Rationale:**
The laboratory is designed for educational purposes rather than enterprise-scale security monitoring.
An all-in-one deployment reduces infrastructure complexity, hardware resource consumption and administrative overhead while providing the required monitoring capabilities.

**Trade-off:**
The deployment introduces a single point of failure and does not provide the scalability or redundancy of a distributed architecture.

## 4. Cross-Platform Endpoint Monitoring
**Decision:** Deploy both Linux and Windows monitored endpoints.

**Rationale:**
Linux and Windows generate security telemetry through different logging mechanisms and operating system behaviors.
Monitoring both platforms provides opportunities to investigate different authentication events, security controls, log structures and detection rules within a centralized monitoring environment.

## 5. Dedicated Attack Simulation Machine
**Decision:** Use a separate Kali Linux virtual machine for controlled security simulations.

**Rationale:**
Separating the source of simulated attacks from monitored endpoints provides a more realistic investigation environment and enables analysis of network-based authentication activity.
All simulations are restricted to authorized laboratory systems.

## 6. Restricted SSH Access
**Decision:** Restrict incoming SSH connectivity on the Linux endpoint to the designated attack simulation machine's IP address.

**Rationale:**
The SSH service is required for controlled authentication investigations but does not need to be accessible from every device on the virtual network.
UFW provides a simple mechanism for limiting unnecessary inbound connectivity.

**Trade-off:**
Source IP restrictions reduce exposure but do not independently establish the identity or trustworthiness of a connecting device.

## 7. Native Detection Rules Before Custom Development
**Decision:** Examine and validate existing Wazuh detection rules before introducing custom rules.

**Rationale:**
Existing Wazuh rules successfully detected repeated SSH authentication failures, brute-force activity and subsequent successful authentication during controlled testing.
Introducing additional rules without an identified detection gap would create unnecessary duplication and maintenance overhead.
Custom detection development remains a future learning objective when specific detection requirements justify it.

## 8. Resource Management
**Decision:** Operate virtual machines selectively according to investigation requirements.

**Rationale:**
The physical host has 32 GB of RAM. Running unnecessary virtual machines increases memory consumption and operational overhead.
Additional infrastructure should be introduced when it provides meaningful educational or technical value rather than simply increasing the size of the laboratory.
Even with greater hardware capacity, the current architecture remains sufficient for its initial objectives.

## 9. Snapshot Management
**Decision:** Create snapshots before significant configuration changes and after major infrastructure milestones.

**Rationale:**
Snapshots provide recovery points during experimentation and infrastructure modification.
Routine monitoring and investigations do not necessarily justify additional snapshots.
Snapshots are not considered a replacement for independent backups.

## Conclusion
The laboratory was intentionally designed around its educational requirements rather than maximum infrastructure complexity.
The resulting architecture balances functionality, resource consumption, maintainability and opportunities for future expansion.
