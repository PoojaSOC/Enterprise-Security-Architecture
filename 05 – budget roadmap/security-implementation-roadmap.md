# Cybersecurity Implementation Roadmap

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture  
**Planning Period:** 12 Months  
**Status:** Proposed Implementation Plan

## 1. Purpose

This roadmap explains how FinRetail Global plans to introduce its proposed cybersecurity improvements over a 12-month period.

The work is divided into four phases so that the organisation can address its most serious security risks first while managing cost, operational impact and implementation dependencies.

The roadmap supports the Board's six management requirements, including Zero Trust Architecture, phishing reduction, improved detection and response, customer data protection, secure remote working and compliance.

## 2. Implementation Strategy

The project will follow four main phases:

- **Phase 1 – Foundation:** Assess the current environment and establish identity and access security improvements.
- **Phase 2 – Protection:** Strengthen endpoint, email, cloud and network security.
- **Phase 3 – Detection:** Improve security monitoring, investigation and incident response.
- **Phase 4 – Validation:** Test security controls, review compliance and identify further improvements.

Implementation should use pilot groups and controlled testing before security changes are expanded across the organisation.

## 3. Implementation Timeline

| Phase | Timeline | Main Focus |
|---|---|---|
| Phase 1 | Months 1–3 | Security foundation, Zero Trust principles and identity protection. |
| Phase 2 | Months 4–6 | Endpoint, email, cloud and network protection. |
| Phase 3 | Months 7–9 | SIEM, SOC monitoring and incident response. |
| Phase 4 | Months 10–12 | Security validation, recovery testing and compliance review. |

## 4. Detailed Implementation Activities

### Phase 1 – Security Foundation

**Timeline:** Months 1–3

**Activities:**

- Review the existing security environment and Microsoft licensing.
- Identify privileged accounts and high-risk users.
- Establish a baseline of existing identity and access controls.
- Plan and pilot multi-factor authentication (MFA) for employees.
- Design Conditional Access policies.
- Review administrator access and privileged permissions.
- Plan Privileged Identity Management (PIM), subject to licensing and suitability.
- Establish Zero Trust principles, including identity verification and least-privilege access.
- Identify requirements for secure remote access.

**Expected outcome:** A documented security baseline and a proposed identity protection approach that supports Zero Trust.

### Phase 2 – Endpoint, Email and Cloud Protection

**Timeline:** Months 4–6

**Activities:**

- Prepare and onboard an approved pilot group of Windows endpoints to Microsoft Defender for Endpoint.
- Review endpoint security policies and Attack Surface Reduction (ASR) rules.
- Improve phishing and email protection.
- Review Azure security configurations and exposed storage resources.
- Introduce appropriate Azure Policy controls.
- Review cloud security recommendations and workload protection requirements.
- Review network access controls and secure remote working requirements.
- Assess device compliance and access requirements for company and approved personal devices.

**Expected outcome:** Improved protection against ransomware, phishing, unauthorised access and cloud security risks.

### Phase 3 – Security Monitoring and Incident Response

**Timeline:** Months 7–9

**Activities:**

- Plan and configure Microsoft Sentinel data connectors.
- Collect relevant identity, endpoint and cloud security logs.
- Develop appropriate security alerts and detection rules.
- Establish security investigation and escalation procedures.
- Develop and test incident response playbooks.
- Review opportunities for approved security automation.
- Confirm monitoring responsibilities within the SOC.

**Expected outcome:** Improved security visibility, investigation capability and incident response readiness.

### Phase 4 – Validation and Continuous Improvement

**Timeline:** Months 10–12

**Activities:**

- Review implemented security controls against approved requirements.
- Conduct authorised security validation tests.
- Test backup and recovery procedures with relevant business and IT teams.
- Review relevant compliance requirements and outstanding gaps.
- Record residual risks and unresolved security issues.
- Review project expenditure and outstanding implementation work.
- Prepare recommendations for future security improvements.

**Expected outcome:** Documented validation results, improved security readiness and a prioritised plan for ongoing improvement.

## 5. Implementation Workflow

The following workflow illustrates the proposed sequence of implementation activities.

```mermaid
flowchart TD
    A["Project Approval and Planning"] --> B["Phase 1: Security Foundation"]
    B --> C["Identity and Zero Trust Improvements"]
    C --> D["Phase 2: Endpoint, Email and Cloud Protection"]
    D --> E["Phase 3: Security Monitoring and Incident Response"]
    E --> F["Phase 4: Validation and Compliance Review"]
    F --> G{"Are the required controls validated?"}
    G -->|Yes| H["Document Results and Project Outcomes"]
    G -->|No| I["Record Gaps and Remediation Actions"]
    I --> F
    H --> J["Final Project Review and Future Improvements"]
```

## 6. Project Dependencies

Some implementation activities depend on earlier reviews, approvals or technical preparation.

| Activity | Dependency |
|---|---|
| MFA and Conditional Access rollout | Identity review, pilot testing and approved access policies. |
| Privileged access improvements | Identification of privileged accounts and licensing review. |
| Endpoint protection deployment | Device readiness, pilot approval and licensing review. |
| Email protection improvements | Existing email security review and configuration planning. |
| Cloud security improvements | Azure environment assessment and approved configuration changes. |
| Sentinel deployment | Data source identification, connector planning and ingestion cost assessment. |
| Incident response testing | Approved playbooks, assigned responsibilities and testing authorisation. |
| Compliance assessment | Relevant requirements, control evidence and documented implementation status. |
| Backup and recovery testing | Agreed recovery requirements, available backups and approved test arrangements. |

## 7. Project Risks and Controls

The following are risks that could affect project delivery. They are separate from the organisation's cybersecurity risks recorded in the Enterprise Risk Register.

| Project Risk | Proposed Control |
|---|---|
| Implementation delays | Use phased delivery and regular progress reviews. |
| Unexpected licensing costs | Review existing entitlements before purchasing additional services. |
| Business disruption | Pilot security changes before wider rollout. |
| Employee resistance | Provide communication, awareness and training. |
| Excessive monitoring costs | Monitor log ingestion, retention and Azure resource usage. |
| Security policy conflicts | Test policies and maintain approved rollback procedures. |
| Insufficient technical resources | Confirm responsibilities and resource availability before each phase. |
| Incomplete validation evidence | Record test results and outstanding issues throughout delivery. |

## 8. Progress Measurement

Project progress should be monitored throughout all four phases.

The project team should review:

- Completion of planned implementation activities.
- Progress against approved project milestones.
- Security control implementation and validation evidence.
- Outstanding issues, dependencies and project risks.
- Expenditure against the approved AUD $250,000 budget.
- Changes to the implementation schedule.

Detailed security performance measures, definitions and targets are maintained separately in `security-performance-indicators.md`.

Project milestones and expected outputs are maintained in `project-milestones-and-deliverables.md`.

## 9. Implementation Status and Assumptions

This roadmap represents a proposed 12-month implementation plan for a fictional organisation.

The following assumptions apply:

- Management approval is required before production implementation.
- Implementation depends on available resources, licensing and procurement.
- Security changes must be tested and approved before wider deployment.
- Actual completion must be supported by implementation and validation evidence.
- Outstanding risks must be recorded and assigned for further action.
- Practical training labs are separate authorised exercises and do not demonstrate deployment within FinRetail Global's production environment.

Activities should only be marked as completed after the required implementation and validation evidence has been recorded.

## Conclusion

This roadmap provides FinRetail Global with a phased approach to improving cybersecurity over 12 months.

By establishing identity and Zero Trust foundations before expanding endpoint, cloud and monitoring capabilities, the organisation can prioritise major risks, manage implementation dependencies and reduce business disruption.

The roadmap will be reviewed as the project progresses and updated when approved changes are required.
