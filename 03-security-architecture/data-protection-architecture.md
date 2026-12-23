# FinRetail Global – Data Protection Architecture

## 1. Introduction

Data protection is important for FinRetail Global because the organisation handles large amounts of sensitive customer, financial and business information.

The company processes approximately 250,000 transactions per day and stores around 3 million customer records.

The purpose of this document is to propose security controls to protect sensitive information against unauthorised access, accidental exposure and data loss.

## 2. Current Data Protection Challenges

The case study identifies the following data protection weaknesses:

- No formal Data Loss Prevention (DLP) solution is implemented.
- No formal data classification process is in place.
- Sensitivity labels are not configured.
- An Azure Storage account was accidentally made publicly accessible for 12 days.
- Approximately 120,000 records were exposed, including customer records, financial reports and internal documents.

These weaknesses increase the risk of sensitive information being accessed or shared without authorisation.

## 3. Proposed Data Protection Controls

### 3.1 Microsoft Purview

Microsoft Purview is proposed to help FinRetail Global manage and protect sensitive information.

It can support:

- Data classification.
- Sensitivity labels.
- Data Loss Prevention (DLP).
- Information protection.
- Data governance and compliance activities.

The required Microsoft Purview features and licensing should be reviewed before implementation.

### 3.2 Data Classification

Data classification means identifying information according to how sensitive it is.

FinRetail Global should introduce the following proposed classification levels:

| Classification | Description | Example |
|---|---|---|
| Public | Information approved for public sharing | Public website information |
| Internal | Information intended for employees | Internal procedures |
| Confidential | Sensitive business information | Financial reports and business records |
| Restricted | Highly sensitive information | Customer personal information and payment-related data |

Classification will help employees understand how information should be stored, accessed and shared.

### 3.3 Sensitivity Labels

Sensitivity labels can help apply protection to documents and emails based on their classification.

Proposed labels include:

- Public.
- Internal.
- Confidential.
- Restricted.

For example, a document containing customer financial information could receive a Restricted label with appropriate access and protection settings.

### 3.4 Data Loss Prevention (DLP)

DLP helps identify and prevent the inappropriate sharing of sensitive information.

Proposed DLP controls include:

- Detect sensitive customer information.
- Identify financial and payment-related information.
- Warn users before sharing sensitive information.
- Block unauthorised sharing where appropriate.
- Monitor sensitive information shared through supported Microsoft 365 services.

**Example:** If an employee attempts to send a document containing sensitive customer information to an unauthorised external recipient, a DLP policy can warn the user or block the action according to the policy.

### 3.5 Data Encryption

Encryption protects information by making it unreadable to unauthorised people.

Proposed controls include:

- Encryption of data at rest.
- Encryption of data in transit.
- Secure encryption key management.
- Appropriate protection for databases and storage resources.

Encryption should be applied to sensitive customer records, financial information and business documents.

### 3.6 Access Control

Access to sensitive information should be restricted to authorised users.

Proposed controls include:

- Role-Based Access Control (RBAC).
- Least privilege access.
- Microsoft Entra ID authentication.
- MFA for access to company resources.
- Regular access reviews.
- Restricted access to sensitive customer and financial records.

## 4. Proposed Data Protection Architecture

The following diagram shows how data protection controls will work together.

```mermaid
flowchart TD
    A[Employees and Business Applications] --> B[Microsoft Entra ID]
    B --> C[Authentication and Access Control]

    C --> D[Microsoft 365 and Azure Resources]

    D --> E[Customer and Financial Information]

    E --> F[Microsoft Purview]

    F --> G[Data Classification]
    F --> H[Sensitivity Labels]
    F --> I[Data Loss Prevention]

    E --> J[Encryption at Rest and in Transit]

    G --> K[Data Protection Policies]
    H --> K
    I --> K

    K --> L[Monitoring and Compliance]

    L --> M[Microsoft Sentinel and Security Team]
```

## 5. Data Protection Monitoring

The security team should regularly monitor data protection activities.

Proposed monitoring activities include:

- Review DLP alerts and policy violations.
- Identify unusual access to sensitive information.
- Monitor external sharing of confidential documents.
- Review changes to data protection policies.
- Investigate possible data leakage incidents.
- Review access permissions for sensitive information.

Microsoft Purview audit capabilities and Microsoft Sentinel can support monitoring and investigation where the relevant services and connectors are configured.

## 6. Compliance Requirements

Data protection controls should support the organisation's regulatory and compliance obligations.

| Regulation or Standard | Data Protection Focus |
|---|---|
| Australian Privacy Act | Protection of personal information |
| GDPR | Protection and privacy of personal data |
| PCI-DSS | Protection of payment card information |
| ISO 27001 | Information security management |
| Essential Eight | Supports broader security risk reduction |

The organisation should regularly review its data protection policies and maintain evidence of compliance.

## 7. Expected Security Benefits

The proposed data protection architecture will help FinRetail Global:

- Protect sensitive customer information.
- Reduce accidental data exposure.
- Identify and control inappropriate data sharing.
- Improve visibility of sensitive information.
- Strengthen access control.
- Support regulatory compliance.
- Improve customer trust.

## 8. Implementation Considerations

The organisation should introduce data protection controls in stages:

1. Identify important customer, financial and business information.
2. Develop and approve a data classification policy.
3. Configure suitable sensitivity labels.
4. Review Microsoft Purview licensing and capabilities.
5. Create DLP policies and test them in audit or simulation mode where available.
6. Apply appropriate encryption and access controls.
7. Review alerts and investigate policy violations.
8. Document the results and maintain compliance evidence.

DLP policies should be tested before enforcement to reduce the risk of blocking legitimate business activities.

## 9. Conclusion

Data protection is essential for FinRetail Global because the organisation manages sensitive customer and financial information.

By introducing Microsoft Purview, data classification, sensitivity labels, DLP, encryption and access controls, the organisation can reduce the risk of data leakage and improve the protection of business information.

These controls will also support the organisation's privacy, security and compliance requirements.
