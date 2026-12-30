# Business Requirements — FinRetail Global

**Enterprise Security Architecture Design | Pooja Thakur**

---

## 1. Business Overview

FinRetail Global Pty Ltd is a simulated Australian financial services and retail technology organisation experiencing rapid business growth and increasing cybersecurity threats.

The organisation provides online financial services, retail payment processing, customer loyalty programs, mobile banking applications and e-commerce payment solutions.

The organisation requires a modern enterprise security architecture to protect customer information, employee identities, financial transactions and critical business systems.

| Organisation Profile | Details |
|---|---|
| Industry | Financial Services & Retail Technology |
| Headquarters | Melbourne, Australia |
| Branch Offices | Sydney, Brisbane and Colombo (Sri Lanka) |
| Employees | 500 |
| Annual Revenue | AUD $120 million |
| Daily Transactions | 250,000 |
| Customer Records | 3 million |
| Security Team | 6 professionals |
| Security Budget | AUD $250,000 |

---

## 2. Current Technology Environment

| Domain | Existing Infrastructure |
|---|---|
| Identity | Active Directory and Microsoft Entra ID |
| Domain Controllers | 4 Windows Server 2022 Domain Controllers |
| Licensing | Microsoft 365 E5 |
| Endpoints | 420 Windows 11 laptops |
| Servers | 30 Windows and 20 Linux servers |
| Mobile | 50 mobile devices; BYOD is allowed |
| Cloud | Microsoft Azure |
| Collaboration | Exchange Online, SharePoint, OneDrive and Teams |
| Critical Applications | Customer Web Portal, Mobile Banking API and Internal HR System |
| Databases | Azure SQL Database and Azure Storage Accounts |

---

## 3. Business Problems

FinRetail Global has experienced several security incidents that have affected business operations, customer information and financial stability.

### 3.1 Phishing and Mailbox Compromise

An employee's mailbox was compromised through a phishing attack. The attacker created email forwarding rules, accessed invoice-related information and monitored external communications.

**Estimated financial impact:** AUD 75,000.

### 3.2 Azure Storage Data Exposure

An Azure Storage account was publicly accessible for 12 days, exposing approximately 120,000 records. The exposed information included customer records, financial information and internal documentation.

This incident highlighted weaknesses in cloud storage configuration, access control and monitoring.

**Financial impact:** Not separately quantified in the supplied case study.

### 3.3 Ransomware Attack

A ransomware incident affected 35 employee laptops and one file server. Business operations were disrupted, and recovery took four days.

**Estimated business impact:** AUD 250,000.

### 3.4 Combined Known Financial Impact

The phishing incident and ransomware attack represent a combined known financial impact of AUD 325,000.

This amount is calculated from the two financial figures supplied in the case study. It does not include any additional financial impact arising from the Azure Storage exposure.


## 4. Current Security Gaps

The existing technology environment has several security weaknesses that increase the organisation's exposure to cyber threats.

| Security Area | Existing Controls | Identified Weakness |
|---|---|---|
| Identity and Access Management | Microsoft Entra ID and on-premises Active Directory are in use. MFA is enabled for administrators. | MFA is not enforced for standard users. Conditional Access and Privileged Identity Management (PIM) are not implemented. |
| Endpoint Security | Microsoft Defender Antivirus is available on endpoints. | Centralised endpoint detection and response (EDR) monitoring and device compliance management are not established. |
| Cloud Security | Azure workloads and storage services are in use. Basic Azure security capabilities are available. | Cloud security monitoring, configuration management and workload protection are limited. |
| Security Monitoring | Basic log collection is available. | Centralised SIEM, SOAR and structured threat-hunting capabilities are not established. |
| Data Protection | Daily backups are performed. | Data classification, sensitivity labels and Data Loss Prevention (DLP) controls are not established. Backup integrity, restoration testing and recovery effectiveness have not been confirmed. |
| Remote Access | Employees and contractors require access to business systems from different locations. | A consistent Zero Trust approach and formal device-based access controls are not established. |
| Governance and Compliance | The organisation has identified relevant regulatory and security requirements. | Formal security governance, control monitoring and compliance evidence management require improvement. |

These gaps highlight the need for a structured security architecture that improves identity protection, endpoint security, cloud security, data protection and security monitoring.


## 5. Management Requirements

The Board has instructed the Cybersecurity Architecture Team to address the following business requirements.

| ID | Business Requirement | Proposed Security Solution |
|---|---|---|
| BR-01 | Implement Zero Trust Architecture | Microsoft Entra ID, MFA, PIM and Conditional Access |
| BR-02 | Reduce phishing incidents | Microsoft Defender for Office 365 and email security controls |
| BR-03 | Improve detection and response | Microsoft Sentinel, Microsoft Defender XDR and Microsoft Defender for Endpoint |
| BR-04 | Protect sensitive customer data | Microsoft Purview, DLP and encryption |
| BR-05 | Enable secure remote working | Microsoft Intune, device compliance and Conditional Access |
| BR-06 | Meet compliance requirements | Security governance, auditing and control assessments |

---

## 6. Regulatory and Security Requirements

The security architecture must consider alignment with the following regulatory and security frameworks.

### Australia

- Australian Privacy Act
- ASD Essential Eight

### International

- ISO/IEC 27001
- PCI DSS
- GDPR

The applicability of each regulation and framework will depend on the organisation's actual business activities, data processing and legal obligations.

For example, PCI DSS applies where payment card data is stored, processed or transmitted, or where an organisation otherwise falls within its scope. GDPR applicability depends on the organisation's relevant connection to EU data protection rules.

Formal certification is outside the scope of this educational project.

---
## 7. Project Constraints

The proposed security architecture must consider the following business and technical constraints:

- **Budget:** The total project budget is limited to AUD 250,000.
- **Business continuity:** Security improvements must be introduced without unnecessarily disrupting daily business operations.
- **Existing infrastructure:** The proposed architecture must consider the organisation's existing Microsoft 365, Microsoft Entra ID, Active Directory and Azure environments.
- **Licensing requirements:** Some proposed security controls may require additional Microsoft licensing or third-party services.
- **Implementation resources:** The organisation has a small security team, so proposed controls must consider available staff, skills and operational responsibilities.
- **System dependencies:** Implementation must consider dependencies between identity services, endpoints, cloud workloads and business applications.
- **Phased implementation:** Security improvements should be introduced in stages, with testing and validation before wider deployment.
- **Risk management:** High-priority security risks should be addressed first, while remaining risks should be documented and managed.
- **Validation and evidence:** Proposed controls must be assessed before being described as implemented or validated. Lab results must be distinguished from enterprise-wide deployment and testing.
- **Regulatory requirements:** The architecture must consider applicable privacy, security and industry requirements, including the Australian Privacy Act, Essential Eight, ISO 27001, PCI-DSS and GDPR where applicable.

## 8. Business-to-Security Architecture

The following diagram illustrates how FinRetail Global's business requirements connect to the proposed security architecture.

![FinRetail Global Business-to-Security Architecture](https://raw.githubusercontent.com/PoojaSOC/Enterprise-Security-Architecture/main/08-screenshots-sanitised/business-to-security-architecture.png)
---

## 9. My Responsibilities

As the Security Architecture Designer, my responsibilities within this simulated project include:

- Assessing the existing security environment.
- Identifying and prioritising cybersecurity risks.
- Designing an enterprise Zero Trust architecture.
- Selecting appropriate Microsoft security technologies.
- Designing identity and endpoint security controls.
- Designing cloud security and data protection solutions.
- Planning SOC monitoring and incident response capabilities.
- Allocating the AUD $250,000 cybersecurity budget.
- Mapping security controls to relevant compliance frameworks.
- Validating selected security controls in an authorised lab environment.
- Documenting implementation evidence and security recommendations.

---

## 10. Expected Business Outcomes

The proposed security architecture aims to achieve the following outcomes:

- Reduced exposure to phishing and ransomware attacks.
- Improved identity and privileged access security.
- Stronger protection of customer and financial information.
- Faster threat detection and incident response.
- Improved Azure cloud security posture.
- Secure employee remote access.
- Better security governance and accountability.
- Improved visibility across the organisation's IT environment.

These are proposed outcomes. They will need to be implemented, tested and measured to confirm their effectiveness.

---

## Project Scope and Disclaimer

FinRetail Global is a simulated organisation created for educational and professional development purposes.

This document describes proposed business requirements and security improvements. It does not represent a completed production deployment.

Practical cybersecurity exercises were conducted separately in authorised training environments. Their results demonstrate hands-on learning and do not mean that the proposed security controls have been deployed in FinRetail Global.
