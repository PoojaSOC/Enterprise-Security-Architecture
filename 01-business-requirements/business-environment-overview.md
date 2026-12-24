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

The organisation has experienced three significant cybersecurity incidents.

| Incident | Business Impact |
|---|---|
| Phishing and mailbox compromise | AUD $75,000 estimated financial impact |
| Public Azure Storage exposure | 120,000 records exposed for 12 days |
| Ransomware attack | AUD $250,000 business impact and four days of recovery |

These incidents demonstrate weaknesses in identity security, cloud configuration, endpoint protection and security monitoring.

**Combined known financial impact: AUD $325,000**, excluding any additional financial impact from the exposed records.

---

## 4. Current Security Gaps

| Security Domain | Identified Weakness |
|---|---|
| Identity | MFA only enabled for administrators; no Conditional Access or PIM |
| Endpoint | No EDR, centralised endpoint monitoring or device compliance policies |
| Email | Phishing attack resulted in mailbox compromise |
| Cloud | No CSPM, workload protection or cloud governance framework |
| SOC | No SIEM, SOAR or formal threat hunting process |
| Data Protection | No DLP, data classification or information protection labels |
| Remote Access | Personal mobile devices allowed without a formal BYOD policy |

---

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

The security architecture must consider the following constraints:

- Maximum approved cybersecurity budget of AUD $250,000.
- Limited security team consisting of six professionals.
- Existing hybrid cloud and on-premises infrastructure.
- Minimise disruption to daily business operations.
- Prioritise existing Microsoft 365 E5 capabilities where suitable.
- Protect customer information and financial transactions.
- Introduce security controls in phases to reduce implementation risks.

---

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
