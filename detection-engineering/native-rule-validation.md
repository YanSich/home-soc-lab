# Native Wazuh Detection Rule Validation

## 1. Overview

| Field | Value |
|---|---|
| Validation ID | DET-001 |
| Date | November 29, 2026 |
| Detection platform | Wazuh 4.14.10 |
| Detection category | Authentication security |
| Target platform | Linux |
| Test scenario | SSH brute force followed by successful authentication |
| Validation result | Passed for the tested scenario |
| Custom rules introduced | None |

## 2. Objective
The objective was to evaluate existing Wazuh detection capabilities before developing custom detection rules.
The validation focused on three stages of authentication activity:
1. Individual SSH authentication failures.
2. Repeated authentication failures indicating a brute-force pattern.
3. Successful authentication following repeated failures.

This approach was intended to establish existing detection coverage, identify potential gaps and avoid unnecessary duplication of native detection logic.

## 3. Native Rule Discovery
The Wazuh ruleset was examined directly on the Wazuh server.
The following native rule files were identified as relevant to the investigation:

```text
/var/ossec/ruleset/rules/0095-sshd_rules.xml
/var/ossec/ruleset/rules/0280-attack_rules.xml
```

Rule definitions were examined using standard Linux command-line utilities, including grep and sed.
No native rule files were modified during the investigation.

## 4. Detection Rule Analysis

### 4.1 Rule 5760 — SSH Authentication Failure

| Property | Value |
|---|---|
| Rule ID | 5760 |
| Severity | 5 |
| Detection type | Individual authentication event |
| Rule group | authentication_failed |
| MITRE ATT&CK | T1110.001, T1021.004 |

This rule identifies SSH authentication failures based on relevant authentication log messages.
It provides visibility into individual unsuccessful authentication events and serves as a foundation for subsequent correlation.

### 4.2 Rule 5763 — SSH Brute Force

| Property | Value |
|---|---|
| Rule ID | 5763 |
| Severity | 10 |
| Referenced rule | 5760 |
| Configured frequency | 8 |
| Timeframe | 120 seconds |
| Ignore interval | 60 seconds |
| Correlation condition | Same source IP |
| Rule group | authentication_failures |
| MITRE ATT&CK | T1110 |

This rule correlates repeated SSH authentication failure events associated with the same source IP within a defined timeframe.
The ignore interval helps limit repeated alert generation following a detection.
The configured frequency refers to Wazuh rule correlation behavior and should not automatically be interpreted as an exact count of manually entered passwords.

### 4.3 Rule 40111 — Multiple Authentication Failures

| Property | Value |
|---|---|
| Rule ID | 40111 |
| Severity | 10 |
| Referenced group | authentication_failed |
| Configured frequency | 12 |
| Timeframe | 160 seconds |
| Correlation condition | Same source IP |
| Rule group | authentication_failures |
| MITRE ATT&CK | T1110 |

This rule provides broader authentication failure correlation through rule group membership rather than exclusively referencing SSH authentication failures.
The rule was identified during ruleset analysis but was not independently validated during this exercise.

### 4.4 Rule 40112 — Authentication Failures Followed by Success

| Property | Value |
|---|---|
| Rule ID | 40112 |
| Severity | 12 |
| Current event group | authentication_success |
| Previous event group | authentication_failures |
| Timeframe | 240 seconds |
| Correlation condition | Same source IP |
| MITRE ATT&CK | T1078, T1110 |

This rule correlates successful authentication with preceding authentication failure correlation events associated with the same source IP.
It provides higher-severity detection for activity that may indicate successful unauthorized access following credential guessing.
The rule does not independently establish malicious intent or confirmed account compromise.

## 5. Validation Environment

| Component | Configuration |
|---|---|
| Wazuh server | soc-wazuh-01 |
| Manager IP | 192.168.50.10 |
| Monitored endpoint | soc-endpoint-01 |
| Endpoint IP | 192.168.50.20 |
| Wazuh agent ID | 001 |
| Simulation machine | soc-attacker-01 |
| Source IP | 192.168.50.100 |
| Target service | SSH |
| Transport protocol | TCP |
| Destination port | 22 |
| Network | Dedicated host-only virtual network |

The simulation was conducted exclusively against authorized laboratory infrastructure.
External maintenance connectivity remained disabled throughout the exercise.

## 6. Validation Methodology

### 6.1 Operational Readiness

Before testing, the following conditions were verified:
- Wazuh monitoring services were operational.
- The monitored Linux agent was connected.
- SSH connectivity was available from the designated simulation machine.
- Endpoint firewall restrictions were active.
- The simulation machine was connected to the laboratory network.
- External maintenance connectivity was disabled.

### 6.2 Controlled Test

Repeated unsuccessful SSH authentication attempts were generated manually, followed by successful authentication using the authorized laboratory account.
The Wazuh Dashboard was monitored for individual authentication failures, brute-force correlation alerts and subsequent successful authentication correlation.

### 6.3 Dashboard Query

The following query was used to identify relevant alerts:

```text
agent.id: "001" AND data.srcip: "192.168.50.100"
```

The selected time window contained 19 matching alerts.
The results were examined to identify the expected rule IDs, associated event fields and chronological relationships.

## 7. Validation Results

| Test ID | Expected detection | Rule ID | Result |
|---|---|---|---|
| TC-001 | Individual SSH authentication failure | 5760 | PASS |
| TC-002 | Repeated SSH authentication failures | 5763 | PASS |
| TC-003 | Authentication failures followed by success | 40112 | PASS |

All three expected detection rules generated alerts during the controlled test.

### Observed Detection Progression

| Time (UTC+2) | Rule ID | Severity | Detection |
|---|---|---|---|
| 20:13:41 | 5760 | 5 | SSH authentication failure |
| 20:14:25 | 5763 | 10 | SSH brute-force detection |
| 20:15:57 | 40112 | 12 | Authentication failures followed by success |

Additional authentication-related alerts were observed, including rule 2502.
These additional alerts demonstrate that multiple detection mechanisms may respond to overlapping authentication activity.
The exact preceding authentication_failures group event responsible for triggering rule 40112 was not independently established.

### Visual Validation Evidence
The following event timeline demonstrates the successful generation of native Wazuh rules 5760, 5763 and 40112 during the controlled validation exercise.

![Native Detection Rule Validation](../screenshots/05-ssh-brute-force-timeline.png)

## 8. Detection Engineering Decision

An SSH-specific custom correlation rule was initially considered.
However, examination of the native Wazuh ruleset demonstrated that the intended authentication scenario was already covered by existing detection logic.
The controlled validation subsequently confirmed that the expected native rules generated alerts.
Consequently, no custom detection rule was introduced during the initial project.

### Decision Rationale
- Existing detection capabilities covered the tested scenario.
- Duplicate rules could introduce unnecessary alert volume.
- Custom rules would introduce additional maintenance requirements.
- Detection development should address demonstrated coverage gaps.
- Native detection behavior should be understood before introducing modifications.

This decision does not imply that native rules provide sufficient coverage for every authentication-related threat.

## 9. Validation Limitations
The validation established detection coverage for one controlled authentication scenario.
The following areas were not comprehensively tested:
- Exact detection threshold boundaries.
- Events occurring outside configured correlation timeframes.
- Authentication failures originating from multiple source IP addresses.
- Authentication failures targeting multiple user accounts.
- False-positive rates under normal operational workloads.
- Detection behavior following repeated correlation alerts.
- Distributed or low-frequency password guessing.
- Detection performance under high event volumes.

The validation therefore represents an initial positive detection test rather than comprehensive detection assurance.

## 10. Future Detection Engineering Objectives
Potential future exercises include:
- Negative detection testing.
- Detection threshold and timeframe validation.
- Account-specific authentication correlation.
- False-positive analysis and detection tuning.
- Custom detection development addressing demonstrated coverage gaps.
- Automated detection regression testing.
- Expanded Linux and Windows telemetry integration.

## 11. Related Investigation
The corresponding SOC investigation, including event timeline reconstruction, alert analysis, investigative hypotheses and escalation reasoning, is documented in:

[Investigation 003 — SSH Brute Force](../investigations/003-ssh-brute-force.md)

## Conclusion
Native Wazuh authentication detection capabilities successfully identified individual SSH authentication failures, repeated authentication failures and subsequent successful authentication during the controlled laboratory exercise.
The validation demonstrated the importance of understanding existing detection logic before developing additional rules.
The results provide a baseline for future detection engineering, coverage assessment and security monitoring improvements.
