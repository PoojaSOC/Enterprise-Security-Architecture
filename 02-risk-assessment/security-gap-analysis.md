# FinRetail Global – Security Gap Analysis

## 1. Introduction

The purpose of this document is to identify security gaps in FinRetail Global's current IT environment.

The analysis is based on the business case study, identified security incidents and existing security controls. It also recommends improvements to reduce cybersecurity risks and protect company systems and customer information.

## 2. Identity and Access Management Gaps

### Identified gaps

- Multi-Factor Authentication (MFA) is enabled for administrators but not all standard users.
- Conditional Access policies are not implemented.
- Privileged Identity Management (PIM) is not available.
- User access and permissions require stronger governance.

### Business impact

Without these controls, attackers may gain access to employee accounts through stolen passwords or phishing attacks. Excessive administrative permissions may also increase the impact of a compromised account.

### Recommended security improvements

- Enable MFA for all employees.
- Implement Conditional Access policies.
- Introduce Privileged Identity Management (PIM).
- Apply Role-Based Access Control (RBAC).
- Review user access and administrative permissions regularly.

**Related risks:** R-01, R-05, R-11

## 3. Endpoint Security Gaps

### Identified gaps

- Microsoft Defender Antivirus is available.
- Endpoint Detection and Response (EDR) is not implemented.
- Centralised endpoint monitoring is not available.
- Device compliance controls are not implemented.

### Business impact

Basic antivirus protection may not provide enough visibility into advanced attacks. The previous ransomware incident affected 35 employee laptops and one file server, causing four days of recovery and approximately AUD $250,000 in business impact.

### Recommended security improvements

- Deploy Microsoft Defender for Endpoint.
- Configure Endpoint Detection and Response (EDR).
- Implement Attack Surface Reduction (ASR) rules.
- Apply regular security updates and patch management.
- Introduce device compliance policies using Microsoft Intune.
- Monitor endpoint alerts centrally.

**Related risks:** R-02, R-04, R-07

## 4. Cloud Security Gaps

### Identified gaps

- The company uses Azure Security Center Basic.
- Cloud Security Posture Management (CSPM) is not implemented.
- Cloud workload protection is not available.
- Stronger cloud configuration governance is required.

### Business impact

Incorrect cloud configurations may expose sensitive company information to unauthorised users. In the previous incident, an Azure Storage account was publicly accessible for 12 days, exposing approximately 120,000 records.

### Recommended security improvements

- Implement Microsoft Defender for Cloud.
- Introduce Cloud Security Posture Management (CSPM).
- Configure Azure Policy to enforce secure settings.
- Restrict public access to Azure Storage.
- Use private endpoints where appropriate.
- Apply RBAC and least-privilege access.
- Monitor cloud configurations and security alerts.

**Related risks:** R-03, R-08

## 5. Security Monitoring and SOC Gaps

### Identified gaps

- The company currently has basic log collection.
- A centralised SIEM platform is not implemented.
- Security Orchestration, Automation and Response (SOAR) is not available.
- Formal threat hunting capabilities are not established.
- Security events need better correlation and investigation.

### Business impact

Without centralised monitoring, suspicious activities may remain undetected for longer. This can give attackers more time to access systems, steal information or disrupt business operations.

### Recommended security improvements

- Implement Microsoft Sentinel as the central SIEM platform.
- Integrate Microsoft Defender XDR.
- Collect logs from endpoints, identities, Microsoft 365 and Azure.
- Configure analytics rules and security alerts.
- Develop incident response playbooks.
- Introduce threat hunting activities.

**Related risks:** R-04

## 6. Data Protection and Information Security Gaps

### Identified gaps

- Daily backups are available.
- Data Loss Prevention (DLP) is not implemented.
- Information classification is not established.
- Sensitivity labels are not implemented.
- Stronger data protection and access monitoring are required.

### Business impact

Sensitive customer information, financial reports and internal documents may be exposed or shared without proper authorisation. This could result in financial loss, regulatory issues and damage to customer trust.

### Recommended security improvements

- Implement Microsoft Purview Data Loss Prevention.
- Introduce information classification.
- Configure sensitivity labels.
- Apply appropriate access restrictions.
- Monitor sensitive data access and sharing.
- Test backup restoration and document recovery procedures.

**Related risks:** R-06, R-10

## 7. Network Security and Remote Access Gaps

### Identified gaps

- The case study does not provide enough information about network segmentation and remote access security.
- Network access controls require further assessment.
- Personal mobile phones are permitted, but a formal BYOD security policy is not available.

### Business impact

If network and remote access controls are insufficient, an attacker or compromised device may gain access to internal systems and sensitive information.

### Recommended security improvements

- Review firewall rules and network access controls.
- Implement network segmentation where appropriate.
- Introduce secure remote access policies.
- Implement Microsoft Intune device compliance.
- Establish a formal Bring Your Own Device (BYOD) policy.
- Review access from personal and unmanaged devices.

**Related risks:** R-07, R-11, R-12

## 8. Compliance and Governance Gaps

### Identified gaps

FinRetail Global must consider several regulatory and security frameworks:

- Australian Privacy Act
- Essential Eight
- ISO 27001
- PCI-DSS
- GDPR

The identified security gaps show that stronger security governance, control monitoring and compliance assessments are required.

### Business impact

Weak security controls may increase the risk of regulatory non-compliance, financial penalties and reputational damage.

### Recommended security improvements

- Map security controls against relevant frameworks.
- Conduct regular security assessments.
- Maintain security policies and procedures.
- Review security risks regularly.
- Document security exceptions and management approvals.
- Maintain evidence of implemented security controls.

**Related risks:** R-09

## 9. Security Gap Summary

| Security Area | Main Gap | Recommended Solution | Related Risks |
|---|---|---|---|
| Identity and Access | MFA and access governance gaps | MFA, Conditional Access, PIM | R-01, R-05, R-11 |
| Endpoint Security | No EDR or central endpoint monitoring | Defender for Endpoint, ASR | R-02, R-04, R-07 |
| Cloud Security | No CSPM or workload protection | Defender for Cloud, Azure Policy | R-03, R-08 |
| SOC Monitoring | No SIEM or SOAR | Microsoft Sentinel, Defender XDR | R-04 |
| Data Protection | No DLP or classification | Microsoft Purview | R-06, R-10 |
| Network and Remote Access | Controls require further assessment | Segmentation, firewall and secure access | R-07, R-11, R-12 |
| Compliance | Stronger governance and assessment required | Compliance mapping and regular reviews | R-09 |

## 10. Conclusion

The security gap analysis identifies weaknesses across identity management, endpoint protection, cloud security, security monitoring, data protection and governance.

The previous phishing, cloud exposure and ransomware incidents demonstrate the business impact of these weaknesses.

FinRetail Global should prioritise the implementation of MFA, Conditional Access, Microsoft Defender for Endpoint, Microsoft Defender for Cloud and Microsoft Sentinel.

These improvements will help the organisation strengthen its security posture, improve threat detection and response, protect customer information and support regulatory compliance.

The recommended improvements should be implemented according to the risk priorities and available cybersecurity budget.
