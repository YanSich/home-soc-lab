# Known Limitations and Future Improvements

## Overview
The Home SOC Lab was designed as an educational security monitoring environment rather than a production-ready Security Operations Center.
The following limitations were identified during infrastructure development, operational testing and security investigations.

## 1. Network Isolation
The laboratory uses a dedicated host-only virtual network. However, the physical host retains a virtual network adapter for management purposes.
Host-only networking does not constitute complete security isolation.

**Potential improvements:**
- Further validation of host firewall policies.
- Review of network forwarding and bridging configurations.
- Additional network segmentation.
- Dedicated firewall infrastructure.

## 2. Hardware Resource Constraints
All virtual machines operate on a single physical workstation with 32 GB of RAM.
Running multiple virtual machines simultaneously increases memory consumption and may affect host performance.

**Potential improvements:**
- Increased physical memory capacity.
- Further optimization of virtual machine resource allocation.
- Dedicated hardware if future requirements justify it.

## 3. Centralized Infrastructure
The Wazuh Manager, Indexer and Dashboard operate on a single virtual machine.
This architecture introduces a single point of failure and does not provide high availability.

**Potential improvements:**
- Distributed Wazuh deployment.
- Infrastructure redundancy.
- Independent backup and recovery procedures.

## 4. Certificate Trust
The Wazuh Dashboard uses HTTPS with a locally generated certificate.
The certificate fingerprint was manually verified before accepting a browser certificate exception.
A complete certificate trust configuration has not yet been implemented.

**Potential improvements:**
- Proper local certificate authority trust configuration.
- Certificate identity and Subject Alternative Name validation.
- Certificate lifecycle management.

## 5. Time Synchronization
System timestamps and dashboard timezone presentation were examined during laboratory development.
However, reliable automatic clock synchronization has not been fully established while external connectivity is disabled.
Accurate timestamps are essential for event correlation and incident timeline reconstruction.

**Potential improvements:**
- Internal NTP service.
- Consistent timestamp validation.
- Periodic clock synchronization checks.

## 6. Detection Coverage
Initial detection validation focused primarily on authentication-related security events.
Successful detection of controlled SSH brute-force activity does not establish comprehensive detection coverage.
Custom detection rules were not introduced during the initial project.

**Potential improvements:**
- Additional attack simulation scenarios.
- Positive and negative detection testing.
- False-positive analysis.
- Custom detection rule development.
- More granular authentication correlation.

## 7. Endpoint Telemetry
The laboratory primarily relies on standard Wazuh agent capabilities and native operating system logs.
Current telemetry does not provide complete visibility into every process, command or network connection.

**Potential improvements:**
- Enhanced Linux auditing.
- Windows Sysmon integration.
- Network traffic monitoring.
- Additional endpoint telemetry sources.

## 8. Vulnerability and Configuration Assessment
Vulnerability detection and security configuration assessment capabilities were explored during development.
Reported vulnerabilities require independent validation, and security benchmark applicability must be considered when interpreting assessment results.

**Potential improvements:**
- Vulnerability triage and remediation exercises.
- Verification of operating system and benchmark compatibility.
- Security configuration hardening.
- Periodic reassessment following infrastructure changes.

## 9. Attack Simulation Boundaries
The current laboratory supports controlled security simulations against authorized virtual machines.
It is not designed for unrestricted malware execution or advanced malware containment.

**Potential improvements:**
- Dedicated malware analysis infrastructure.
- Stronger isolation and containment controls.
- Additional security validation before introducing higher-risk experiments.

## 10. Future Infrastructure Expansion
The current architecture provides a foundation for further cybersecurity experimentation.
Potential areas of expansion include:
- Active Directory security monitoring.
- Network intrusion detection.
- Security automation.
- Operational Technology and Industrial Control Systems security.
- Simulated satellite ground segment security monitoring.
- Delay-Tolerant Networking security experimentation.

These areas represent future research and development objectives rather than currently implemented capabilities.

## Conclusion
The identified limitations reflect the intended scope, available resources and educational objectives of the initial project.
Future improvements will be introduced according to specific learning requirements and technical needs rather than infrastructure expansion for its own sake.
