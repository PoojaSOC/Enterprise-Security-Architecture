# FinRetail Global – Security Gap Analysis

## 1. Introduction

This document identifies security gaps in FinRetail Global's current IT environment.

The analysis is based on the business case study, previous security incidents and existing security controls. It identifies areas requiring improvement and provides recommendations to reduce cybersecurity risks and protect company systems and customer information.

The identified gaps represent the original environment described in the case study. Practical security controls have also been configured and tested in separate lab environments as part of this project. These lab activities provide supporting technical experience and validation but do not represent production deployment within FinRetail Global.

## 2. Identity and Access Management Gaps

**Identified gaps**
- MFA is enabled for administrators but not all standard users.
- Conditional Access is not implemented.
- Privileged Identity Management (PIM) is not implemented.
- User permissions and access governance require improvement.

**Business impact**

Stolen passwords or phishing attacks could allow unauthorised access to employee accounts. Weak privileged access controls could increase the impact of a compromised account.

**Recommended improvements**
- Enforce MFA for all users.
- Implement Conditional Access.
- Introduce PIM and Role-Based Access Control (RBAC).
- Regularly review user and administrator permissions.

**Related risks:** R-01, R-05, R-11

## 3. Endpoint Security Gaps

**Identified gaps**
- Microsoft Defender Antivirus is available.
- Endpoint Detection and Response (EDR) is not implemented.
- Centralised endpoint monitoring is unavailable.
- Device compliance controls are not implemented.

**Business impact**

Basic antivirus protection does not provide the same detection and investigation capabilities as EDR. The previous ransomware incident affected 35 laptops and one file server, causing four days of recovery and approximately AUD 250,000 in business impact.

**Recommended improvements**
- Deploy Microsoft Defender for Endpoint.
- Configure EDR and Attack Surface Reduction (ASR) rules.
- Improve patch management.
- Introduce Microsoft Intune device compliance policies.
- Monitor endpoint security alerts centrally.

**Related risks:** R-02, R-04, R-07

## 4. Cloud Security Gaps

**Identified gaps**
- The case study records Azure Security Center Basic as an existing control.
- Cloud Security Posture Management (CSPM) is not implemented.
- Cloud workload protection is unavailable.
- Cloud configuration governance requires improvement.

**Business impact**

Incorrect cloud configurations may expose sensitive information. A previous incident involved an Azure Storage Account being publicly accessible for 12 days, exposing approximately 120,000 records.

**Recommended improvements**
- Review and implement appropriate Microsoft Defender for Cloud capabilities.
- Introduce CSPM and Azure Policy.
- Restrict unnecessary public access to Azure Storage.
- Use private endpoints where appropriate.
- Apply RBAC and least-privilege access.
- Monitor cloud configurations and security alerts.

**Related risks:** R-03, R-08

*Note: Azure Security Center is now called Microsoft Defender for Cloud. Existing licensing and available features require validation.*

## 5. Security Monitoring and SOC Gaps

**Identified gaps**
- Only basic log collection is available.
- No centralised SIEM platform is implemented.
- SOAR capabilities are unavailable.
- Formal threat hunting is not established.

**Business impact**

Without centralised monitoring, suspicious activity may remain undetected for longer, increasing the risk of data theft and business disruption.

**Recommended improvements**
- Implement Microsoft Sentinel as the central SIEM.
- Integrate Microsoft Defender XDR.
- Collect logs from endpoints, identities, Microsoft 365 and Azure.
- Configure security alerts and analytics rules.
- Develop incident response playbooks.
- Introduce threat hunting activities.

**Related risks:** R-04

## 6. Data Protection and Information Security Gaps

**Identified gaps**
- Daily backups are available.
- Data Loss Prevention (DLP) is not implemented.
- Formal data classification and sensitivity labels are missing.
- Backup protection and recovery testing require further assessment.

**Business impact**

Customer records, financial reports and internal documents may be exposed or shared without appropriate protection. This could cause financial loss, regulatory issues and damage to customer trust.

**Recommended improvements**
- Implement Microsoft Purview DLP.
- Introduce data classification and sensitivity labels.
- Apply appropriate access restrictions.
- Monitor sensitive data access and sharing.
- Protect backups and regularly test recovery procedures.

**Related risks:** R-06, R-10

## 7. Network Security and Remote Access Gaps

**Identified gaps**
- Network segmentation and remote access controls require further assessment.
- Network access controls are not sufficiently documented.
- Personal mobile devices are permitted without a formal BYOD policy.

**Business impact**

Weak network and remote access controls could allow attackers or compromised devices to access internal systems and sensitive information.

**Recommended improvements**
- Review firewall rules and network access controls.
- Implement network segmentation where appropriate.
- Establish secure remote access policies.
- Introduce a formal BYOD policy.
- Apply Intune device compliance and review access from unmanaged devices.

**Related risks:** R-07, R-12

## 8. Compliance and Governance Gaps

**Identified gaps**
- Security governance and control monitoring require improvement.
- Formal compliance assessments and evidence management need to be established.
- Applicable regulatory and security requirements require ongoing review.

**Relevant frameworks to consider**
- Australian Privacy Act
- ASD Essential Eight
- ISO/IEC 27001
- PCI DSS
- GDPR

**Business impact**

Weak security governance may increase the risk of regulatory non-compliance, financial penalties and reputational damage.

**Recommended improvements**
- Map security controls against applicable frameworks.
- Conduct regular security assessments.
- Maintain security policies and procedures.
- Review cybersecurity risks regularly.
- Document security exceptions and management approvals.
- Maintain evidence of security controls.

**Related risks:** R-09

*Note: The applicability of PCI DSS and GDPR, and the organisation's obligations under the Australian Privacy Act, must be confirmed against its actual business activities and data-processing scope.*

## 9. Security Gap Summary

| Security Area | Main Gap | Recommended Solution | Related Risks |
|---|---|---|---|
| Identity and Access | MFA and access governance gaps | MFA, Conditional Access, PIM | R-01, R-05, R-11 |
| Endpoint Security | No EDR or central monitoring | Defender for Endpoint, ASR | R-02, R-04, R-07 |
| Cloud Security | No CSPM or workload protection | Defender for Cloud, Azure Policy | R-03, R-08 |
| SOC Monitoring | No SIEM or SOAR | Sentinel, Defender XDR | R-04 |
| Data Protection | No DLP or data classification | Microsoft Purview | R-06, R-10 |
| Network and Remote Access | Controls require assessment | Segmentation, firewall, secure access | R-07, R-12 |
| Compliance | Governance and assessments need improvement | Compliance mapping and regular reviews | R-09 |

## 10. Practical Validation and Project Evidence

Separate practical lab activities were completed to explore and validate selected security controls relevant to the identified gaps.

These activities included:

- Configuring Microsoft Sentinel and analysing Azure Storage activity using KQL.
- Developing and testing a detection rule for successful Azure Storage account configuration changes.
- Onboarding and checking Windows endpoints using Microsoft Defender for Endpoint.
- Investigating benign PowerShell activity through Defender Advanced Hunting.

The lab activities demonstrate practical implementation and investigation skills. They do not establish that the corresponding controls have been deployed across FinRetail Global's production environment.

Supporting technical details and evidence are maintained in the relevant practical implementation project documentation.

## 11. Conclusion

The analysis identifies security gaps across identity management, endpoint protection, cloud security, security monitoring, data protection, network security and governance.

Previous phishing, cloud exposure and ransomware incidents demonstrate the potential business impact of these weaknesses.

The identified risks have been assessed and prioritised in the Enterprise Cybersecurity Risk Register. Recommended treatments are documented in the Risk Treatment Plan.

Practical lab activities have also been completed to configure and validate selected security technologies, providing supporting evidence of technical implementation and investigation skills.

The recommended improvements for FinRetail Global's production environment remain subject to management approval, licensing, budget and operational readiness. The lab activities do not represent production deployment.
