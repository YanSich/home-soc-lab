# Investigation 003 — SSH Brute Force Followed by Successful Authentication

## 1. Investigation Summary

| Field | Value |
|---|---|
| Investigation ID | INV-003 |
| Date | November 29, 2026 |
| Affected endpoint | soc-endpoint-01 |
| Target IP | 192.168.50.20 |
| Source machine | soc-attacker-01 |
| Source IP | 192.168.50.100 |
| Target account | lotus |
| Detection platform | Wazuh |
| Primary rule ID | 40112 |
| Maximum observed severity | 12 |
| Classification | True positive — authorized simulation |
| Status | Closed |

## 2. Investigation Objective
Investigate repeated unsuccessful SSH authentication attempts followed by successful password authentication against a monitored Linux endpoint.
The objectives were to:
- Validate native Wazuh authentication detection capabilities.
- Examine the relationship between individual alerts and correlated security events.
- Reconstruct the authentication timeline.
- Assess the potential security impact of successful authentication following brute-force activity.
- Determine appropriate investigation and escalation procedures.

## 3. Laboratory Environment
The investigation involved three virtual machines operating within the designated host-only laboratory network.

| Machine | IP Address | Role |
|---|---|---|
| soc-wazuh-01 | 192.168.50.10 | Centralized security monitoring |
| soc-endpoint-01 | 192.168.50.20 | Monitored SSH server |
| soc-attacker-01 | 192.168.50.100 | Controlled authentication simulation |

The Linux endpoint's UFW firewall restricted incoming SSH connectivity to the designated simulation machine.
External maintenance connectivity remained disconnected throughout the simulation.

## 4. Detection Overview
Repeated unsuccessful SSH authentication attempts were generated manually, followed by successful password authentication.
Wazuh detected the activity through native authentication and correlation rules.

| Rule ID | Detection | Severity |
|---|---|---|
| 5760 | SSH authentication failure | 5 |
| 5763 | SSH brute-force activity | 10 |
| 40112 | Multiple authentication failures followed by successful authentication | 12 |

The successful detection of all three expected rules demonstrated native detection coverage for the tested scenario.
Additional authentication-related alerts were also generated during the simulation.

## 5. Event Timeline
The following timeline was reconstructed using timestamps displayed in the Wazuh Dashboard.
All timestamps are presented in local laboratory time (UTC+2).

| Time | Rule ID | Event |
|---|---|---|
| 20:13:39 | 5503 | Initial PAM authentication failure |
| 20:13:41 | 5760 | SSH authentication failure |
| 20:13:45–20:14:21 | Multiple | Repeated authentication failures |
| 20:14:25 | 5763 | SSH brute-force pattern detected |
| 20:14:29 | 5760 | Additional SSH authentication failure |
| 20:15:41–20:15:51 | Multiple | Further authentication failures |
| 20:15:57 | 40112 | Successful authentication following repeated failures |

The observed event sequence lasted approximately 2 minutes and 18 seconds.
Approximately 1 minute and 32 seconds elapsed between the brute-force detection and the final authentication correlation alert.
The selected dashboard query returned 19 matching alerts.
This number represents generated alerts rather than 19 independent password attempts.

### Supporting Evidence
The Wazuh event timeline demonstrates the progression from individual SSH authentication failures to brute-force detection and subsequent successful authentication.

![SSH Brute Force Timeline](../screenshots/05-ssh-brute-force-timeline.png)

## 6. Primary Alert Analysis
The highest-severity alert generated during the investigation was Wazuh rule 40112.

### Observed Alert Fields

| Field | Value |
|---|---|
| Rule ID | 40112 |
| Severity | 12 |
| Description | Multiple authentication failures followed by a success |
| Agent ID | 001 |
| Agent name | soc-endpoint-01 |
| Agent IP | 192.168.50.20 |
| Source IP | 192.168.50.100 |
| Source port | 47856 |
| Destination account | lotus |
| Decoder | sshd |
| Log source | journald |
| Wazuh manager | soc-wazuh-01 |

### Original Log Evidence

```text
Nov 29 18:15:56 soc-endpoint-01 sshd-session[9086]: Accepted password for lotus from 192.168.50.100 port 47856 ssh2
```

The original log confirms successful SSH password authentication for the lotus account.
The two-hour difference between the original log timestamp and the dashboard presentation is consistent with UTC and local timezone differences.
Reliable automatic clock synchronization remains an identified laboratory limitation.

### Supporting Evidence
The expanded correlation alert displays the successful authentication log, source IP, affected account and associated MITRE ATT&CK techniques.

![Correlated SSH Authentication Alert](../screenshots/06-ssh-correlated-alert.png)

## 7. Detection Correlation Analysis
Native Wazuh rules were examined to understand how individual authentication events contribute to higher-severity detections.
Rule 5763 identifies repeated SSH authentication failures associated with the same source IP within a configured timeframe.
Rule 40112 correlates successful authentication with preceding events belonging to the authentication_failures rule group and associated with the same source IP.
The investigation demonstrated that correlation can provide additional security context beyond individual authentication alerts.
However, the observed correlation does not independently establish that:
- Every authentication attempt targeted the same account.
- Every event originated from the same TCP connection.
- The source IP uniquely identifies an individual.
- The successful authentication was unauthorized.
The exact preceding correlation event responsible for triggering rule 40112 was not independently established.
Further rule analysis is documented in the [Native Detection Validation Report](../detection-engineering/native-rule-validation.md).

## 8. MITRE ATT&CK Mapping

| Technique ID | Technique |
|---|---|
| T1110 | Brute Force |
| T1078 | Valid Accounts |

These techniques provide context for potential adversarial behavior involving credential guessing and the subsequent use of valid credentials.
The mappings do not independently establish malicious intent or confirmed account compromise.

## 9. Investigation Hypotheses

### Hypothesis A — Legitimate Authentication
An authorized user repeatedly entered incorrect credentials before successfully authenticating.
Potential explanations include forgotten passwords, typing errors or keyboard configuration issues.

### Hypothesis B — Unauthorized Authentication
An unauthorized individual attempted to obtain access through password guessing or the use of previously obtained credentials.
Successful authentication following repeated failures increases the potential impact of the observed activity.

### Assessment
The combination of repeated failures, brute-force detection and successful authentication would justify further investigation in a production environment.
The available alert sequence alone would not be sufficient to establish confirmed account compromise.

## 10. Escalation Decision
In a production SOC environment, escalation to Tier 2 would be considered appropriate, subject to organizational procedures and additional contextual information.
The escalation rationale includes:
- Repeated unsuccessful authentication attempts.
- Detection of a brute-force pattern.
- Subsequent successful password authentication.
- Potential unauthorized access to the affected endpoint.
- Insufficient evidence to establish the legitimacy of the successful authentication.

The successful authentication is particularly significant because it introduces the possibility that an unauthorized individual obtained access to the system.

## 11. Recommended Further Investigation
If this activity were observed in a production environment, further investigation should include:
- Verification of the source machine's identity.
- Review of the affected account's historical authentication behavior.
- Verification of user authorization through trusted communication channels.
- Examination of subsequent privileged command execution.
- Review of unexpected processes and services.
- Investigation of account creation or modification.
- Examination of file modifications and persistence indicators.
- Review of subsequent network connections.
- Assessment of potential lateral movement.

Containment actions should be determined according to organizational incident response procedures and the available evidence.

## 12. Final Classification

**Detection classification:** True positive — authorized security simulation.

**Detection validation:** Passed for the tested scenario.

**Actual compromise:** None established.

**Production equivalent:** Suspected account compromise requiring further investigation.

The activity was intentionally generated within the authorized laboratory environment.
The investigation confirmed that Wazuh successfully detected and correlated the simulated authentication behavior.

## 13. Investigation Limitations
- Testing focused on a single controlled SSH authentication scenario.
- Comprehensive negative detection testing was not performed.
- Source IP correlation does not guarantee account-specific correlation.
- Default endpoint telemetry does not necessarily capture every command executed during an SSH session.
- Reliable automatic clock synchronization has not been fully established.
- The investigation did not include comprehensive post-authentication forensic analysis.

These limitations should be considered when interpreting the results and planning future detection engineering activities.

## 14. Lessons Learned
- Distinguish the source IP address from the reporting agent's IP address.
- Distinguish source ports from destination service ports.
- Multiple TCP connections can originate from the same source IP.
- Event correlation provides context beyond individual alerts.
- Successful authentication following repeated failures warrants additional investigation.
- High-severity alerts do not independently establish confirmed compromise.
- MITRE ATT&CK mappings support investigation rather than replace analytical reasoning.
- Existing detection capabilities should be validated before developing additional rules.

## Conclusion
The investigation demonstrated the ability to analyze remote authentication activity, reconstruct security event timelines, interpret correlated alerts and develop evidence-based escalation decisions.
Native Wazuh detection capabilities successfully identified the controlled SSH authentication scenario without requiring custom detection rules.

The results establish a foundation for future detection engineering and more advanced security investigations within the Home SOC Lab.
