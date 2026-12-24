# Cybersecurity Performance and Measurement Framework

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture  
**Reporting Period:** Monthly and Quarterly Reviews  
**Status:** Proposed Performance Framework

## 1. Purpose

This document defines how FinRetail Global will measure the effectiveness of its cybersecurity improvements.

Key Performance Indicators (KPIs) help management understand whether security controls are operating as expected, where improvements are needed and whether business risks are being reduced.

The framework covers identity, endpoint security, cloud protection, security operations, business recovery and security governance.

All targets are proposed. Actual performance must be measured using evidence after the relevant controls are implemented.

## 2. Identity and Endpoint Security

| Performance Indicator | Proposed Target | Measurement Source |
|---|---|---|
| Employee MFA coverage | 100% of applicable employee accounts | Microsoft Entra ID |
| Privileged access reviews | Completed monthly | Entra ID and access review records |
| Endpoint EDR coverage | 100% of supported in-scope devices | Microsoft Defender for Endpoint |
| Corporate device compliance | At least 95% of in-scope managed devices | Microsoft Intune |
| Endpoint encryption coverage | 100% of supported in-scope devices | Intune and endpoint security reports |
| High-risk account reviews | Completed monthly | Microsoft Entra ID |

**Measurement notes:**

- MFA coverage should exclude only formally approved exceptions. Exceptions must be documented and reviewed.
- EDR coverage should use the number of successfully onboarded supported devices compared with the total number of supported devices in scope.
- Device compliance should be measured against devices expected to be managed by the organisation.
- Encryption coverage applies to supported devices where encryption is required by organisational policy.

## 3. Cloud and Data Protection

| Performance Indicator | Proposed Target | Measurement Source |
|---|---|---|
| Unapproved public exposure of sensitive storage | Zero | Azure Policy and Defender for Cloud |
| Critical cloud security findings | All findings assigned an owner and tracked until resolved or formally accepted | Defender for Cloud |
| Critical resource logging coverage | 100% of approved in-scope resources | Azure Monitor and configured diagnostic settings |
| Critical data assets classified | 100% of identified in-scope assets | Microsoft Purview |
| Confirmed unauthorised data disclosures | Target zero | Incident records and DLP alerts |
| Critical workload backup coverage | 100% of approved critical workloads | Azure Backup and relevant backup reports |

**Measurement notes:**

- Public storage exposure must be investigated and assessed. A public configuration does not by itself prove that information was downloaded.
- Critical cloud findings should be reviewed regularly. Remediation timeframes must be agreed according to severity and business risk.
- Logging coverage should be calculated using the resources approved for monitoring, not every resource in the environment.
- Data classification coverage depends on the organisation first identifying its critical data assets.
- Backup coverage confirms that required workloads are included in backup arrangements; it does not prove that recovery will succeed.

## 4. Security Operations Performance

| Performance Indicator | Proposed Target | Measurement Source |
|---|---|---|
| Critical incident initial triage | Within 15 minutes during covered hours | Incident management records |
| High-severity incident initial triage | Within 30 minutes during covered hours | Incident management records |
| Mean Time to Detect (MTTD) | Reduce against an established baseline | Security incident records |
| Mean Time to Acknowledge (MTTA) | Reduce against an established baseline | Alert and incident records |
| Mean Time to Contain (MTTC) | Reduce against an established baseline | Incident response records |
| False-positive alert rate | Establish baseline and review trends monthly | SIEM and alert investigation records |
| Critical log source coverage | 100% of approved monitoring scope | Microsoft Sentinel |
| Threat hunting activities | Proposed weekly review, subject to team capacity | SOC hunting records |

After-hours response targets require an approved on-call and escalation arrangement.

**Measurement notes:**

- Initial triage measures the time taken to begin assessing an alert. It is not the same as detecting the threat.
- MTTD measures the average time between the earliest known malicious activity and its detection. If the starting time cannot be established, it must be recorded as unknown.
- MTTA measures the average time between alert detection and analyst acknowledgement.
- MTTC measures the average time between detection and containment.
- False-positive rates should be calculated using alerts that have been reviewed and classified.
- Threat hunting frequency should be adjusted to available SOC resources and operational priorities.

## 5. Business Continuity and Recovery

| Performance Indicator | Proposed Target | Measurement Source |
|---|---|---|
| Backup success rate | At least 99% monthly | Backup reports |
| Backup restoration testing | Quarterly | Recovery test records |
| Disaster recovery exercise | Annually | Exercise reports |
| Critical banking service recovery time (RTO) | Proposed 2 hours, subject to approval | Recovery exercise results |
| Critical transaction data recovery point (RPO) | Proposed 15 minutes, subject to approval | Recovery exercise results |
| Recovery objective compliance | Meet approved RTO and RPO targets | Business continuity and recovery records |

**Definitions:**

- **Recovery Time Objective (RTO):** The maximum acceptable time to restore a service after a disruption.
- **Recovery Point Objective (RPO):** The maximum acceptable amount of data loss, measured in time.

The proposed RTO and RPO values are planning assumptions, not confirmed business requirements. They must be validated through a Business Impact Analysis (BIA), technical feasibility assessment and management approval.

Recovery tests should record whether the required services and data were restored successfully within the approved objectives.

## 6. Governance and Financial Performance

| Performance Indicator | Proposed Target | Measurement Source |
|---|---|---|
| Critical risks with assigned owners | 100% | Enterprise Risk Register |
| Risk register review | Monthly | Risk review records |
| Employee security awareness completion | 100% of applicable employees | Training records |
| Security policy review | Annually, or following significant changes | Policy review records |
| Security expenditure | Within approved AUD $250,000 budget | Financial reports |
| Management security reporting | Quarterly | Management reports |

Budget monitoring should compare actual expenditure with the approved allocation. Any significant variance or proposed use of contingency funding must follow the appropriate approval process.

## 7. KPI Calculation Methodology

The following calculations provide a consistent way to measure performance.

| KPI | Calculation |
|---|---|
| MFA Coverage | Applicable users protected by MFA ÷ total applicable users × 100 |
| EDR Coverage | Supported in-scope devices successfully onboarded ÷ total supported in-scope devices × 100 |
| Device Compliance | Compliant in-scope devices ÷ total in-scope managed devices × 100 |
| Endpoint Encryption Coverage | Supported in-scope devices meeting encryption requirements ÷ total supported in-scope devices × 100 |
| Backup Success Rate | Successful scheduled backup jobs ÷ total scheduled backup jobs × 100 |
| Critical Resource Logging Coverage | In-scope critical resources sending required logs ÷ total in-scope critical resources × 100 |
| Data Classification Coverage | Identified critical data assets classified ÷ total identified critical data assets × 100 |
| False Positive Rate | Reviewed alerts classified as false positives ÷ total reviewed alerts × 100 |

For time-based measurements:

- **MTTD:** Average time from earliest known malicious activity to detection.
- **MTTA:** Average time from detection to acknowledgement.
- **MTTC:** Average time from detection to containment.

Measurement periods, scope and calculation methods must remain consistent when comparing results.

Unknown incident start times must be recorded as unknown rather than treated as zero detection time.

## 8. Performance Review and Reporting

Security performance should be reviewed monthly by the Security Manager and relevant technical teams.

A quarterly summary should be provided to senior management.

The review process should include:

- Comparing actual results against proposed and approved targets.
- Identifying security controls that are not meeting expectations.
- Reviewing repeated incidents and security weaknesses.
- Assigning improvement actions to responsible teams.
- Monitoring expenditure against the approved budget.
- Recording measurement limitations and missing evidence.
- Reporting significant security issues to senior management.

### Reporting Workflow

```mermaid
flowchart TD
    A["Collect Security Performance Data"] --> B["Calculate KPIs"]
    B --> C["Compare Results with Approved Targets"]
    C --> D{"Are Targets Being Met?"}
    D -->|Yes| E["Record Results and Continue Monitoring"]
    D -->|No| F["Investigate Performance Gaps"]
    F --> G["Assign Improvement Actions"]
    G --> H["Review Progress"]
    H --> C
    E --> I["Prepare Management Report"]
    H --> I
    I --> J["Quarterly Management Review"]
```

## 9. Measurement Status and Assumptions

All KPIs and targets in this document represent proposed performance measures.

The following assumptions apply:

- Actual baselines must be established before measuring improvement.
- Relevant security tools, licences, data connectors and permissions must be available.
- Measurement scope and reporting periods must be documented.
- Targets must be reviewed and approved by management.
- Actual results must be supported by evidence.
- Missing or incomplete data must be reported transparently.
- Proposed targets must not be reported as achieved results without supporting evidence.

## 10. Conclusion

This performance framework provides FinRetail Global with a structured way to measure cybersecurity effectiveness.

Regular KPI reviews will help management identify weaknesses, understand security performance, monitor recovery readiness and make informed decisions about future security improvements.

The framework should be reviewed periodically to ensure that performance measures remain relevant to business risks and approved security objectives.

## Related Documentation

- [Security Budget Estimate](security-budget-estimate.md)
- [Security Implementation Roadmap](security-implementation-roadmap.md)
- [Project Milestones and Deliverables](project-milestones-and-deliverables.md)
- [Enterprise Risk Assessment](../02-risk-assessment/risk-assessment.md)
- [Enterprise Security Architecture Overview](../03-security-architecture/enterprise-security-architecture-overview.md)
- [SIEM and SOAR Architecture](../03-security-architecture/siem-and-soar-architecture.md)
- [Incident Response Playbooks](../04-soc-operations/SOC-Operator/incident-response-playbooks.md)
- [Threat Hunting](../04-soc-operations/SOC-Operator/threat-hunting.md)
