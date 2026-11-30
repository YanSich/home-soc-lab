# Investigation 001 — AppArmor Access Denial

## 1. Investigation Summary

| Field | Value |
|---|---|
| Investigation ID | INV-001 |
| Date | November 27, 2026 |
| Affected endpoint | soc-endpoint-01 |
| Endpoint IP | 192.168.50.20 |
| Operating system | Ubuntu Desktop 26.04 |
| Detection platform | Wazuh |
| Rule ID | 52002 |
| Alert severity | 3 |
| Classification | Benign true positive |
| Recommended disposition | Close following contextual validation |

## 2. Investigation Objective
Investigate an AppArmor access denial reported by Wazuh and determine whether the event indicates malicious activity, suspicious behavior or expected operating system security enforcement.

## 3. Alert Details
The Wazuh Dashboard reported an AppArmor denial originating from the monitored Linux endpoint.
The event was collected through Journald and contained the following relevant fields:

| Field | Observed value |
|---|---|
| Security mechanism | AppArmor |
| Action | DENIED |
| Operation | open |
| Profile | snap.firmware-updater.firmware-notifier |
| Requested resource | /proc/sys/vm/max_map_count |
| Process | firmware-notifi |
| Requested permission | Read |
| Denied permission | Read |
| Process ID | 6423 |

The event indicated that a process operating under an AppArmor security profile attempted to read a restricted system resource.
AppArmor prevented the requested operation.

## 4. Investigation Process

### 4.1 Initial Alert Analysis
The alert was examined within the Wazuh Dashboard to identify:
- The affected endpoint.
- The originating process.
- The requested resource.
- The security mechanism responsible for the denial.
- The nature of the denied operation.
The initial alert alone was insufficient to determine whether the activity was malicious.

### 4.2 Endpoint Validation
AppArmor status was examined directly on the affected Linux endpoint.

```bash
sudo aa-status
```

The output confirmed that AppArmor was operational and that multiple security profiles were loaded.
The relevant firmware updater profiles were examined using:

```bash
sudo aa-status | grep firmware
```

The firmware notifier profile was confirmed to be operating in enforcement mode.

### 4.3 Contextual Analysis
Additional AppArmor events were examined within the Wazuh Dashboard to establish surrounding system activity.
Other application-related access denials were observed.
The affected profile was associated with the firmware updater application, and the denied operation involved reading a kernel configuration parameter.
No evidence of malicious execution or successful unauthorized access was identified within the reviewed telemetry.

### Supporting Evidence
The expanded Wazuh alert displays the original AppArmor denial, affected endpoint and associated detection rule.

![AppArmor Denial Alert](../screenshots/03-apparmor-denial.png)

## 5. Findings
- AppArmor was active and enforcing its configured security policies.
- The requested read operation was successfully denied.
- The Wazuh alert accurately represented the underlying security event.
- The observed activity was consistent with application confinement behavior.
- No evidence requiring incident escalation was identified during the investigation.

## 6. Classification

**Benign true positive**
The detection accurately identified an AppArmor access denial.
However, the available evidence did not indicate that the event represented malicious activity or a security incident.
The classification is based on the reviewed context and available telemetry rather than definitive proof that the originating process was harmless.

## 7. Recommended Response
No immediate containment action was considered necessary.
Recommended actions include:
- Continue monitoring similar events.
- Establish a baseline of expected AppArmor activity.
- Investigate changes in process identity, requested resources or event frequency.
- Escalate if additional evidence indicates suspicious behavior.

## 8. Lessons Learned
- A security alert does not necessarily represent a security incident.
- Successful security enforcement may generate legitimate alerts.
- True-positive detections can describe benign activity.
- Endpoint validation provides context beyond centralized monitoring.
- Alert severity should be evaluated alongside the underlying event and surrounding activity.

## 9. Investigation Limitations
The investigation relied on available Wazuh alerts, AppArmor status information and surrounding security events.
Comprehensive process integrity verification and forensic analysis were outside the scope of this investigation.

## Conclusion
The investigation demonstrated a basic SOC alert triage workflow involving centralized alert analysis, endpoint validation, contextual assessment and evidence-based classification.
The observed AppArmor denial was assessed as expected security enforcement rather than an actionable security incident.
