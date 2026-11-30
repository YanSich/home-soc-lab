# Investigation 002 — Authentication Failures Followed by Successful Authentication

## 1. Investigation Summary

| Field | Value |
|---|---|
| Investigation ID | INV-002 |
| Date | November 27, 2026 |
| Affected endpoint | soc-endpoint-01 |
| Endpoint IP | 192.168.50.20 |
| Operating system | Ubuntu Desktop 26.04 |
| Detection platform | Wazuh |
| Affected account | lotus |
| Target account | root |
| Maximum observed alert severity | 5 |
| Classification | Benign true positive |
| Scenario | Controlled authentication simulation |

## 2. Investigation Objective
Investigate a sequence of failed local authentication attempts followed by successful authentication.
The objective was to reconstruct the event timeline, examine potential explanations and determine whether the observed activity warranted escalation.

## 3. Alert Details
Wazuh generated multiple authentication-related alerts originating from the monitored Linux endpoint.
The activity involved the sudo authentication mechanism and an attempt to execute a command with elevated privileges.

### Relevant Detection Rules

| Rule ID | Description | Severity |
|---|---|---|
| 5557 | Unix password authentication failure | 5 |
| 5503 | PAM authentication failure | 5 |
| 5501 | PAM session opened | 3 |
| 5402 | Successful sudo execution as root | 3 |
| 5502 | PAM session closed | 3 |

## 4. Event Timeline
The following timeline was reconstructed using timestamps displayed in the Wazuh Dashboard.
All timestamps are presented in local laboratory time (UTC+2).

| Time | Rule ID | Event |
|---|---|---|
| 15:50:10.918 | 5557 | Password authentication failure |
| 15:50:10.959 | 5503 | PAM authentication failure |
| 15:50:14.919 | 5557 | Password authentication failure |
| 15:50:16.920 | 5557 | Password authentication failure |
| 15:50:28.923 | 5501 | PAM session opened |
| 15:50:28.924 | 5402 | Successful sudo execution |
| 15:50:28.925 | 5502 | PAM session closed |

The observed sequence occurred within approximately 18 seconds.
Multiple alerts may originate from different logging mechanisms associated with the same authentication attempt. Therefore, the number of generated alerts should not automatically be interpreted as the number of independent authentication attempts.

### Supporting Evidence
The Wazuh event timeline shows authentication failures followed by successful privileged command execution.

![Authentication Event Timeline](../screenshots/04-authentication-timeline.png)

## 5. Investigation Process

### 5.1 Initial Alert Analysis
The authentication failure alerts were examined to identify:
- The affected endpoint.
- The account associated with the authentication attempts.
- The authentication mechanism.
- The frequency and timing of the events.
- The associated Wazuh detection rules.

### 5.2 Event Correlation
Surrounding events were examined to determine whether authentication failures were followed by successful authentication.
The investigation identified a successful sudo operation shortly after the failed attempts.
The associated event contained the following relevant information:

| Field | Observed value |
|---|---|
| Source account | lotus |
| Target account | root |
| Executed command | whoami |
| Working directory | /home/lotus |
| Terminal | /dev/pts/0 |

The executed command was non-destructive and consistent with the controlled laboratory scenario.

### 5.3 Hypothesis Development
Two primary explanations were considered.
**Hypothesis A — Legitimate user activity**
A legitimate user may have entered an incorrect password several times before successfully authenticating.
Possible explanations include typing errors, incorrect keyboard input or accidental use of an incorrect password.

**Hypothesis B — Unauthorized authentication activity**
An unauthorized individual may have attempted to authenticate using guessed or previously obtained credentials.
Successful authentication following repeated failures could indicate unauthorized access to elevated privileges.
The event sequence alone was insufficient to conclusively distinguish between these explanations.

## 6. MITRE ATT&CK Context

| Technique ID | Technique |
|---|---|
| T1110.001 | Brute Force: Password Guessing |
| T1548.003 | Abuse Elevation Control Mechanism: Sudo and Sudo Caching |

These techniques provide context for potential adversarial behavior associated with authentication failures and elevated command execution.
A MITRE ATT&CK mapping does not independently establish that malicious activity occurred.

## 7. Findings
- Multiple local authentication failure alerts were observed.
- Successful sudo authentication followed shortly afterward.
- The activity involved the same monitored endpoint and user account.
- A command was successfully executed with elevated privileges.
- The executed command was consistent with the authorized laboratory simulation.
- No evidence of malicious post-authentication activity was identified within the reviewed telemetry.

## 8. Classification

**Benign true positive**
Wazuh correctly detected authentication failures and subsequent successful privileged command execution.
The activity was generated intentionally as part of an authorized laboratory exercise.
In an operational SOC environment, the same event sequence would require contextual validation before being classified as benign.

## 9. Recommended Response in a Production Environment
If similar activity were observed in an operational environment, recommended investigation steps would include:
- Review the account's normal authentication behavior.
- Examine surrounding authentication and privileged execution events.
- Determine whether the activity occurred during expected working hours.
- Verify whether the user was authorized to perform the privileged operation.
- Contact the affected user through an approved and trusted communication channel when appropriate.
- Examine subsequent system activity for indicators of unauthorized access.
- Escalate according to organizational procedures if suspicious evidence remains.

User confirmation should be considered alongside technical evidence rather than treated as definitive proof of legitimacy.

## 10. Lessons Learned
- Authentication failures do not necessarily indicate brute-force activity.
- Successful authentication does not automatically establish legitimate access.
- Multiple alerts may describe different aspects of the same underlying event.
- Event correlation provides context that individual alerts cannot provide.
- Privileged command execution should be evaluated according to authorization and surrounding activity.
- Analysts should distinguish observed facts from investigative hypotheses.

## 11. Investigation Limitations
The investigation was conducted using standard Wazuh telemetry and available Linux authentication logs.
Comprehensive command auditing, process monitoring and forensic analysis were outside the scope of the exercise.
The controlled nature of the simulation provided knowledge of the activity's origin that would not necessarily be available during a real security investigation.

## Conclusion
The investigation demonstrated authentication event analysis, timeline reconstruction, hypothesis development and contextual alert classification.
It highlighted the importance of examining related events and distinguishing legitimate authentication activity from potentially unauthorized access before determining an appropriate response.
