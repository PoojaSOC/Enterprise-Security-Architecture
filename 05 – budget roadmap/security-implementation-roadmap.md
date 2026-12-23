

# Cybersecurity Implementation Roadmap

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture  
**Planning Period:** 12 Months  
**Status:** Proposed Implementation Plan

## 1. Purpose

This roadmap explains how FinRetail Global will introduce its proposed cybersecurity improvements over 12 months.

The work is divided into phases so that the organisation can address its most serious security risks first.

## 2. Implementation Strategy

The project will follow four main phases:

- **Phase 1 – Foundation:** Review the current environment and improve identity security.
- **Phase 2 – Protection:** Strengthen endpoint, email and cloud security.
- **Phase 3 – Detection:** Improve security monitoring and incident response.
- **Phase 4 – Improvement:** Review controls, test recovery and improve compliance.

## 3. Implementation Timeline

| Phase | Timeline | Main Focus |
|---|---|---|
| Phase 1 | Months 1–3 | Security foundation and identity |
| Phase 2 | Months 4–6 | Endpoint, email and cloud protection |
| Phase 3 | Months 7–9 | SIEM, SOC monitoring and response |
| Phase 4 | Months 10–12 | Testing, compliance and improvement |

## 4. Detailed Implementation Activities

### Phase 1 – Security Foundation

**Timeline:** Months 1–3

Activities:

- Review existing security settings and Microsoft licences.
- Identify privileged and high-risk accounts.
- Plan and introduce MFA for employees.
- Design Conditional Access policies.
- Review administrator access and privileged permissions.
- Establish the security implementation baseline.

**Expected outcome:** Stronger identity protection and improved access control.

### Phase 2 – Endpoint, Email and Cloud Protection

**Timeline:** Months 4–6

Activities:

- Deploy Microsoft Defender for Endpoint to the approved pilot group.
- Review endpoint security policies and attack surface reduction rules.
- Improve phishing and email protection.
- Review Azure security configurations.
- Introduce Azure Policy and cloud security recommendations.
- Review network access and exposed storage resources.

**Expected outcome:** Improved protection against ransomware, phishing and cloud security risks.

### Phase 3 – Security Monitoring and Incident Response

**Timeline:** Months 7–9

Activities:

- Configure Microsoft Sentinel data connectors.
- Collect relevant identity, endpoint and cloud security logs.
- Develop security alerts and detection rules.
- Establish incident investigation procedures.
- Develop and test incident response playbooks.
- Review opportunities for approved security automation.

**Expected outcome:** Better security visibility and faster investigation of suspicious activity.

### Phase 4 – Validation and Continuous Improvement

**Timeline:** Months 10–12

Activities:

- Review implemented security controls.
- Conduct authorised security validation tests.
- Test backup and recovery procedures.
- Review compliance requirements.
- Identify remaining security gaps.
- Prepare recommendations for future improvements.

**Expected outcome:** Improved security readiness and a documented plan for ongoing improvement.

## 5. Implementation Workflow

```mermaid
flowchart TD
    A["Project Initiation"] --> B["Review Current Security"]
    B --> C["Strengthen Identity Security"]
    C --> D["Deploy Endpoint and Cloud Protection"]
    D --> E["Improve Security Monitoring"]
    E --> F["Test Incident Response"]
    F --> G["Validate Security Controls"]
    G --> H["Continuous Improvement"]

    classDef start fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef action fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef finish fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:2px

    class A start
    class B,C,D,E,F,G action
    class H finish
```

## 6. Project Dependencies

Some activities must be completed before others can begin.

| Activity | Dependency |
|---|---|
| MFA and Conditional Access rollout | Identity review and pilot testing |
| Endpoint protection deployment | Device readiness and licensing review |
| Cloud security improvements | Azure environment assessment |
| Sentinel deployment | Data source and ingestion planning |
| Incident response testing | Approved playbooks and response responsibilities |
| Compliance assessment | Security control implementation evidence |

## 7. Project Risks and Controls

| Project Risk | Proposed Control |
|---|---|
| Implementation delays | Use phased delivery and regular progress reviews |
| Unexpected licensing costs | Review existing entitlements before purchasing |
| Business disruption | Pilot security changes before wider rollout |
| Employee resistance | Provide awareness and training |
| Excessive monitoring costs | Monitor log ingestion and Azure usage |
| Security policy conflicts | Test policies and maintain rollback procedures |

## 8. Success Measures

Project progress will be reviewed using the following measures:

- Percentage of employee accounts protected by MFA.
- Number of endpoints successfully onboarded.
- Number of critical security recommendations addressed.
- Availability of relevant security logs in Sentinel.
- Completion of incident response exercises.
- Successful backup and recovery testing.
- Progress against identified compliance requirements.

Targets will be confirmed during project planning and baseline assessment.

## 9. Implementation Status

This roadmap represents a proposed 12-month implementation plan.

Activities will be marked as completed only after implementation and validation evidence has been recorded.

## Conclusion

The roadmap provides FinRetail Global with a phased approach to improving cybersecurity.

By addressing identity, endpoint and cloud risks before expanding monitoring and validation activities, the organisation can manage implementation more effectively and reduce business disruption.


