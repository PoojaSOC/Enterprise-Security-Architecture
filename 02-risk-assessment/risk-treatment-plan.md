# Risk Treatment Plan

## 1. Purpose

The purpose of this plan is to explain how FinRetail Global will reduce its identified cybersecurity risks through recommended security improvements.

The plan identifies proposed treatment actions, priorities, responsible teams and an indicative implementation timeline.

## 2. Recommended Security Actions

| Risk ID | Risk | Recommended Action | Priority | Proposed Risk Owner |
|---|---|---|---|---|
| R-01 | Phishing and credential compromise | Enforce MFA and Conditional Access for all users. | Critical | Identity and Email Security |
| R-02 | Ransomware infection | Implement Microsoft Defender for Endpoint, ASR rules and protected backups. | Critical | Endpoint Security |
| R-03 | Azure storage data exposure | Use Azure Policy, CSPM and private endpoints to improve storage security. | Critical | Cloud Security |
| R-04 | Delayed threat detection | Implement Microsoft Sentinel, Defender XDR and centralised monitoring. | Critical | SOC Team |
| R-05 | Privileged account compromise | Implement PIM, RBAC and phishing-resistant MFA. | Critical | Identity Security |
| R-06 | Sensitive customer data leakage | Implement Microsoft Purview DLP and sensitivity labels. | Critical | Data Governance |
| R-07 | Unmanaged devices and BYOD | Introduce Intune device compliance, app protection and a BYOD policy. | High | Endpoint Security |
| R-08 | Cloud workload compromise | Implement Microsoft Defender for Cloud and workload protection. | High | Cloud Security |
| R-09 | Regulatory non-compliance | Conduct compliance reviews and map security controls to applicable requirements. | High | Compliance Officer |
| R-10 | Inadequate recovery readiness | Implement protected backups and regularly test recovery procedures. | High | Infrastructure Team |
| R-11 | Unauthorised internal access | Review permissions, conduct access reviews and enforce least privilege. | High | Identity Security |
| R-12 | Unauthorised network access | Improve network segmentation, firewall rules and secure remote access. | High | Infrastructure Team |

## 3. Implementation Priorities

The following timeline is a proposed 90-day implementation roadmap. Actual delivery will depend on management approval, available budget, licensing, technical dependencies and staff capacity.

### Short term (0–30 days)

- Enforce MFA for all users.
- Review Azure Storage public access and validate secure access configurations.
- Improve endpoint protection.
- Review privileged account access.

### Medium term (31–60 days)

- Implement Microsoft Sentinel and Defender XDR monitoring.
- Introduce PIM and DLP capabilities.
- Improve cloud security monitoring and workload protection.

### Long term (61–90 days)

- Improve network segmentation.
- Strengthen backup protection and test recovery procedures.
- Conduct compliance reviews and access assessments.

### Ongoing activities

- Monitor security alerts and investigate incidents.
- Review security controls and risk treatment progress.
- Update the risk register when new risks or significant changes are identified.
- Review residual risks and escalate risks that remain above the organisation's approved tolerance.

## 4. Implementation Dependencies

The proposed treatments require consideration of the following dependencies:

- **Licensing:** Confirm that the required Microsoft security licences and cloud services are available and affordable.
- **Technical readiness:** Assess existing infrastructure, identity configuration, endpoint compatibility and cloud architecture.
- **Business continuity:** Test security changes in controlled stages to minimise disruption.
- **Resources:** Assign responsible teams and confirm that sufficient technical and operational capacity is available.
- **Governance:** Obtain management approval for significant changes, residual risks and implementation priorities.

## 5. Conclusion

FinRetail Global should prioritise the six Critical risks, followed by the six High risks.

The security team should regularly review implementation progress and control effectiveness, update the risk register and report unresolved risks to management.

These treatments are proposed improvements and have not been implemented in FinRetail Global's production environment. The implementation timeline is indicative and subject to approval, licensing, budget and operational readiness.
