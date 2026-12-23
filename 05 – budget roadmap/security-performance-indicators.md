# Cybersecurity Performance and Measurement Framework

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture  
**Reporting Period:** Proposed Monthly and Quarterly Reviews  
**Status:** Proposed Performance Framework

## 1. Purpose

This document defines how FinRetail Global will measure the effectiveness of its cybersecurity improvements.

Key Performance Indicators (KPIs) help management understand whether security controls are working, where improvements are needed and whether business risks are being reduced.

## 2. Identity and Endpoint Security

| Performance Indicator | Proposed Target | Measurement Source |
|---|---|---|
| Employee MFA coverage | 100% of applicable users | Microsoft Entra ID |
| Privileged access reviews | Monthly | Entra ID Governance |
| Endpoint EDR coverage | 100% of supported devices | Defender for Endpoint |
| Corporate device compliance | At least 95% | Microsoft Intune |
| Endpoint encryption coverage | 100% of supported devices | Intune reports |
| High-risk account reviews | Monthly | Entra ID |

## 3. Cloud and Data Protection

| Performance Indicator | Proposed Target | Measurement Source |
|---|---|---|
| Unapproved public sensitive storage | Zero | Azure Policy |
| Critical cloud security findings | Track and reduce | Defender for Cloud |
| Critical resource logging coverage | 100% of approved scope | Azure Monitor |
| Critical data assets classified | 100% of identified assets | Microsoft Purview |
| Confirmed unauthorised data disclosures | Target zero | Incident and DLP records |
| Critical workload backup coverage | 100% | Azure Backup reports |

## 4. Security Operations Performance

| Performance Indicator | Proposed Target |
|---|---|
| Critical incident initial triage | Within 15 minutes during covered hours |
| High-severity incident initial triage | Within 30 minutes during covered hours |
| Mean Time to Detect (MTTD) | Reduce against established baseline |
| Mean Time to Acknowledge (MTTA) | Reduce against established baseline |
| Mean Time to Contain (MTTC) | Reduce against established baseline |
| False-positive alert rate | Measure and reduce |
| Critical log source coverage | 100% of approved scope |
| Threat hunting activities | Weekly |

After-hours response targets require an approved on-call and escalation arrangement.

## 5. Business Continuity and Recovery

| Performance Indicator | Proposed Target |
|---|---|
| Backup success rate | At least 99% monthly |
| Backup restoration testing | Quarterly |
| Disaster recovery exercise | Annually |
| Critical banking service recovery time (RTO) | Proposed 2 hours |
| Critical transaction data recovery point (RPO) | Proposed 15 minutes |
| Recovery objective compliance | Measure against approved targets |

RTO means how quickly a service should be restored after an incident.

RPO means how much data loss, measured in time, the business can accept.

The proposed RTO and RPO values must be confirmed through business impact analysis and management approval.

## 6. Governance and Financial Performance

| Performance Indicator | Proposed Target |
|---|---|
| Critical risks with assigned owners | 100% |
| Risk register review | Monthly |
| Employee security awareness completion | 100% |
| Security policy review | Annually |
| Security expenditure | Within AUD $250,000 |
| Management security reporting | Quarterly |

## 7. KPI Calculation Methodology

The following calculations will help the organisation measure security performance consistently.

| KPI | Calculation |
|---|---|
| MFA Coverage | Protected applicable users ÷ applicable users × 100 |
| EDR Coverage | Onboarded supported devices ÷ supported devices × 100 |
| Device Compliance | Compliant in-scope devices ÷ total in-scope devices × 100 |
| Backup Success Rate | Successful backup jobs ÷ scheduled backup jobs × 100 |
| MTTD | Average time from earliest known malicious activity to detection |
| MTTA | Average time from detection to acknowledgement |
| MTTC | Average time from detection to containment |
| False Positive Rate | False-positive alerts ÷ reviewed alerts × 100 |

Measurement periods and data scope must remain consistent.

Unknown incident start times should be recorded as unknown rather than treated as zero detection time.

## 8. Performance Review and Reporting

Security performance should be reviewed regularly by the Security Manager and relevant teams.

The review process should include:

- Comparing actual results against proposed targets.
- Identifying security controls that are not meeting expectations.
- Reviewing repeated incidents and security weaknesses.
- Assigning improvement actions to responsible teams.
- Monitoring security expenditure against the approved budget.
- Reporting important security issues to senior management.

### Reporting Workflow

```mermaid
flowchart TD
    A["Collect Security Metrics"] --> B["Review Security Data"]
    B --> C["Compare Results Against Targets"]
    C --> D{"Performance Meets Target?"}
    D -->|"Yes"| E["Continue Monitoring"]
    D -->|"No"| F["Identify Security Gaps"]
    F --> G["Assign Improvement Actions"]
    G --> H["Management Review"]
    H --> I["Update Security Plan"]
    E --> J["Next Reporting Period"]
    I --> J

    classDef start fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef action fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef decision fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    classDef review fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:2px

    class A start
    class B,C,E,F,G,I,J action
    class D decision
    class H review
```

## 9. Measurement Status

All KPIs in this document represent proposed performance targets.

Actual baselines and measured results must be established after the relevant security controls are implemented and validated.

The organisation should not report proposed targets as achieved results without supporting evidence.

## 10. Conclusion

This performance framework provides FinRetail Global with a structured way to measure cybersecurity improvements.

Regular KPI reviews will help management understand security performance, identify weaknesses and make informed decisions about future security investments.

## Related Documentation

- [Security Budget Estimate](security-budget-estimate.md)
- [Security Implementation Roadmap](security-implementation-roadmap.md)
- [Project Milestones and Deliverables](project-milestones-and-deliverables.md)
- [Enterprise Risk Assessment](../02-risk-assessment/risk-assessment.md)
- [Security Architecture Overview](../03-security-architecture/security-architecture-overview.md)
- [SIEM and SOAR Architecture](../03-security-architecture/siem-soar-architecture.md)
- [Incident Response Playbooks](../04-soc-operations/SOC-Operator/incident-response-playbooks.md)
- [Threat Hunting](../04-soc-operations/SOC-Operator/threat-hunting.md)



