# Business Requirements — FinRetail Global

**Enterprise Security Architecture Design | Pooja Thakur**

---

## 1. Business Overview

FinRetail Global Pty Ltd is a simulated Australian financial services and retail technology organisation experiencing rapid business growth and increasing cybersecurity threats.

The organisation provides online financial services, retail payment processing, customer loyalty programs, mobile banking applications and e-commerce payment solutions.

The organisation requires a modern enterprise security architecture to protect customer information, employee identities, financial transactions and critical business systems.

| **Organisation Profile** | **Details** |
| ------------------------ | ----------- |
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

| **Domain** | **Existing Infrastructure** |
| --- | --- |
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

| **Incident** | **Business Impact** |
| --- | --- |
| Phishing and mailbox compromise | AUD $75,000 estimated financial impact |
| Public Azure Storage exposure | 120,000 records exposed for 12 days |
| Ransomware attack | AUD $250,000 business impact and four days of recovery |

These incidents demonstrate weaknesses in identity security, cloud configuration, endpoint protection and security monitoring.

**Combined known financial impact: AUD $325,000**, excluding any additional financial impact from the exposed records.

---

## 4. Current Security Gaps

| **Security Domain** | **Identified Weakness** |
| --- | --- |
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

| **ID** | **Business Requirement** | **Proposed Security Solution** |
| --- | --- | --- |
| BR-01 | Implement Zero Trust Architecture | Entra ID, MFA, PIM and Conditional Access |
| BR-02 | Reduce phishing incidents | Defender for Office 365 and email security controls |
| BR-03 | Improve detection and response | Microsoft Sentinel, Defender XDR and EDR |
| BR-04 | Protect sensitive customer data | Microsoft Purview, DLP and encryption |
| BR-05 | Enable secure remote working | Intune, device compliance and Conditional Access |
| BR-06 | Meet compliance requirements | Security governance, auditing and control assessments |

---

## 6. Regulatory and Security Requirements

The security architecture must support alignment with the following regulatory and security frameworks:

### Australia

- Australian Privacy Act
- ASD Essential Eight

### International

- ISO/IEC 27001
- PCI DSS
- GDPR

Framework alignment and applicable regulatory obligations will be assessed separately. Formal certification is outside the scope of this educational project.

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

The following diagram illustrates how the organisation's business requirements connect to the proposed security architecture.

```mermaid
flowchart TD
    A["FinRetail Global<br/>Business Requirements"]

    A --> B["Identity Security"]
    A --> C["Endpoint Security"]
    A --> D["Cloud Security"]
    A --> E["SOC Operations"]
    A --> F["Data Protection"]
    A --> G["Governance & Compliance"]

    B --> B1["Entra ID, MFA,<br/>Conditional Access, PIM"]
    C --> C1["Defender for Endpoint,<br/>EDR, ASR, Intune"]
    D --> D1["Azure Security,<br/>CSPM, Workload Protection"]
    E --> E1["Microsoft Sentinel,<br/>SIEM, SOAR, Incident Response"]
    F --> F1["Purview, DLP,<br/>Encryption, Classification"]
    G --> G1["Privacy Act, Essential Eight,<br/>ISO 27001, PCI DSS, GDPR"]

    B1 --> H["Integrated Enterprise<br/>Security Architecture"]
    C1 --> H
    D1 --> H
    E1 --> H
    F1 --> H
    G1 --> H

    H --> I["Secure Business Operations"]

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
These are proposed business outcomes and will require implementation and effectiveness validation.    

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

These are proposed business outcomes and will require implementation and effectiveness validation.
