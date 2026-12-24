# FinRetail Global – Data Protection Architecture

## 1. Introduction

FinRetail Global handles sensitive customer, financial and business information.

The organisation processes approximately 250,000 transactions per day and stores around 3 million customer records.

This document proposes controls to classify, protect and monitor sensitive information, reducing the risk of unauthorised access, accidental exposure and data leakage.

## 2. Current Data Protection Challenges

The case study identifies the following weaknesses:

- No formal Data Loss Prevention (DLP) solution.
- No formal data classification process.
- Sensitivity labels are not configured.
- Approximately 120,000 records were exposed during an Azure Storage misconfiguration incident.

These weaknesses highlight the need for stronger information protection and data handling controls.

## 3. Proposed Data Protection Controls

### 3.1 Microsoft Purview

Microsoft Purview is proposed to support the organisation's information protection requirements.

Relevant capabilities include:

- Data classification.
- Sensitivity labels.
- Data Loss Prevention (DLP).
- Information protection.
- Audit and compliance activities.

Required features and licensing must be confirmed before implementation.

### 3.2 Data Classification

Data classification identifies information according to its sensitivity and business importance.

FinRetail Global should introduce four classification levels:

| Classification | Description | Example |
|---|---|---|
| Public | Approved for public sharing | Public website information |
| Internal | Intended for employees | Internal procedures |
| Confidential | Sensitive business information | Financial reports |
| Restricted | Highly sensitive information | Customer personal and payment-related data |

Employees should follow the classification requirements when storing, accessing and sharing information.

### 3.3 Sensitivity Labels

Sensitivity labels help identify and protect documents and emails according to their classification.

Proposed labels:

- Public
- Internal
- Confidential
- Restricted

For example, a document containing customer financial information could receive a Restricted label with appropriate access and protection settings.

### 3.4 Data Loss Prevention (DLP)

DLP helps identify and prevent inappropriate sharing of sensitive information.

Proposed controls include:

- Detect sensitive customer and financial information.
- Warn users before inappropriate sharing.
- Block unauthorised sharing where appropriate.
- Monitor DLP alerts and policy violations.
- Apply policies to supported Microsoft 365 services.

**Example:** If an employee attempts to share a document containing sensitive customer information with an unauthorised external recipient, a DLP policy could warn the employee or block the action.

### 3.5 Data Encryption

Encryption protects information by making it unreadable without the appropriate access or decryption permissions.

Proposed controls include:

- Encrypt data at rest.
- Encrypt data in transit.
- Protect encryption keys.
- Review encryption settings for databases, storage and business documents.

### 3.6 Information Access Protection

Access to sensitive information should be limited to authorised employees.

Proposed controls include:

- Apply least-privilege access.
- Use appropriate role-based permissions.
- Review access to sensitive information regularly.
- Monitor unusual access and sharing activities.

Detailed identity controls, including MFA, Conditional Access and PIM, are covered in the Identity and Email Security Architecture.

## 4. Proposed Data Protection Architecture

The following diagram shows how classification, information protection, DLP and monitoring work together.

```mermaid id="d8m3qa"
flowchart TD
    A["Customer and Business Information"]
    B["Data Classification"]
    C["Sensitivity Labels"]
    D["Data Protection Controls"]
    E["Encryption and Access Restrictions"]
    F["DLP Policies"]
    G["Microsoft Purview Monitoring"]
    H["Security Team Investigation"]
    I["Microsoft Sentinel"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    E --> G
    F --> G
    G --> H
    G --> I

    classDef data fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef protect fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef monitor fill:#fef3c7,stroke:#d97706,color:#78350f

    class A,B,C data
    class D,E,F protect
    class G,H,I monitor
```

## 5. Data Protection Monitoring

The security team should monitor information protection activities.

Key activities include:

- Review DLP alerts and policy violations.
- Investigate unusual access to sensitive information.
- Review external sharing activities.
- Monitor changes to information protection policies.
- Investigate possible data leakage incidents.

Microsoft Purview audit capabilities and Microsoft Sentinel can support monitoring and investigation when the required services and integrations are configured.

## 6. Compliance Considerations

The proposed controls should support applicable privacy, information security and data protection obligations.

Relevant frameworks include:

- Australian Privacy Act.
- GDPR, where applicable.
- PCI DSS, where payment card data is in scope.
- ISO/IEC 27001.
- ASD Essential Eight.

The organisation should confirm its obligations and maintain evidence of relevant security controls.

## 7. Implementation Considerations

Proposed implementation activities:

1. Identify sensitive customer, financial and business information.
2. Develop and approve a data classification policy.
3. Configure appropriate sensitivity labels.
4. Review Microsoft Purview licensing and capabilities.
5. Create and test DLP policies before enforcement.
6. Review encryption and information access controls.
7. Monitor alerts and investigate policy violations.
8. Document results and maintain compliance evidence.

DLP policies should be tested before enforcement to avoid blocking legitimate business activities.

## 8. Expected Security Benefits

The proposed architecture will help FinRetail Global:

- Protect sensitive customer information.
- Reduce accidental data exposure.
- Control inappropriate information sharing.
- Improve visibility of sensitive information.
- Strengthen information protection.
- Support applicable compliance requirements.

## 9. Conclusion

Data protection is essential for FinRetail Global because the organisation manages large volumes of sensitive customer and financial information.

The proposed use of Microsoft Purview, data classification, sensitivity labels, DLP and encryption will strengthen information protection and reduce the risk of data leakage.

These improvements support the treatment of R-03 (Azure Storage Data Exposure), R-06 (Sensitive Customer Data Leakage) and R-11 (Unauthorised Internal Access).

These are proposed architecture improvements and have not been deployed in a production environment.
