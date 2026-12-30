# FinRetail Global – Enterprise Security Compliance Requirements

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture  
**Document:** Compliance Requirements and Control Mapping

---

## 1. Objective

The purpose of this document is to identify the regulatory and security compliance requirements that apply to FinRetail Global.

FinRetail Global operates in the financial services and retail technology industry. It handles approximately 3 million customer records and processes 250,000 transactions every day.

The organisation must protect customer information, secure payment systems and manage cybersecurity risks.

This document maps the relevant compliance requirements to proposed security controls.

## 2. Applicable Compliance Frameworks

The original case study identifies five compliance requirements.

| Framework | Primary Objective |
|---|---|
| Australian Privacy Act 1988 | Protect personal information |
| ASD Essential Eight | Reduce common cybersecurity risks |
| ISO/IEC 27001:2022 | Establish an Information Security Management System |
| PCI-DSS v4.0.1 | Protect payment card information |
| GDPR | Protect personal data where applicable |

## 3. ISO 27001 Control Mapping

**Purpose:** ISO 27001 provides a framework for managing information security risks through an Information Security Management System (ISMS).

The following table maps selected Annex A controls to proposed security solutions.

| ISO 27001 Control | Proposed Security Solution |
|---|---|
| A.5.15 – Access Control | Microsoft Entra ID and RBAC |
| A.5.18 – Access Rights | Group permissions and access reviews |
| A.8.2 – Privileged Access Rights | Privileged Identity Management (PIM) |
| A.8.5 – Secure Authentication | MFA and Conditional Access |
| A.8.7 – Protection Against Malware | Microsoft Defender for Endpoint |
| A.8.8 – Technical Vulnerability Management | Vulnerability and patch management |
| A.8.12 – Data Leakage Prevention | Microsoft Purview DLP |
| A.8.13 – Information Backup | Protected backups |
| A.8.15 – Logging | Microsoft Sentinel and audit logs |
| A.8.16 – Monitoring Activities | Defender XDR and SOC monitoring |
| A.8.20 – Network Security | Azure Firewall and Network Security Groups |
| A.8.22 – Network Segregation | Network segmentation |
| A.8.24 – Cryptography | Encryption and Azure Key Vault |

**Additional requirements:**

- Establish an Information Security Management System.
- Maintain an information security risk register.
- Document risk treatment decisions.
- Conduct regular internal audits.
- Maintain a Statement of Applicability (SoA).
- Review and improve security controls regularly.

This is a selected control mapping, not a complete ISO 27001 certification assessment.

## 4. PCI-DSS Control Mapping

**Purpose:** PCI-DSS protects payment card information and systems involved in payment processing.

FinRetail Global provides retail payment processing and e-commerce payment solutions. Therefore, payment security is an important requirement.

| PCI-DSS Requirement | Proposed Security Solution |
|---|---|
| 1 – Network Security Controls | Azure Firewall and network segmentation |
| 2 – Secure Configurations | Security baselines and Azure Policy |
| 3 – Protect Stored Account Data | Encryption and data minimisation |
| 4 – Protect Data During Transmission | TLS encryption |
| 5 – Malware Protection | Microsoft Defender for Endpoint |
| 6 – Secure Systems and Software | Patch management and secure development |
| 7 – Restrict Access | RBAC and least privilege |
| 8 – Identity and Authentication | Entra ID, MFA and PIM |
| 9 – Physical Security | Physical access controls and provider assurance |
| 10 – Logging and Monitoring | Microsoft Sentinel |
| 11 – Security Testing | Vulnerability scans and authorised penetration testing |
| 12 – Security Policies and Programmes | Security governance and incident response |

**Additional requirements:**

- Identify the Cardholder Data Environment (CDE).
- Restrict access to payment information.
- Maintain secure payment systems.
- Monitor access to payment environments.
- Perform regular security testing.
- Document payment security procedures.

The exact PCI-DSS scope must be determined by assessing the payment environment and connected systems.

## 5. Australian Privacy Act 1988

**Purpose:** The Australian Privacy Act regulates how covered organisations handle personal information.

FinRetail Global handles millions of customer records, making privacy protection an important business responsibility.

### Australian Privacy Principles (APPs)

| Privacy Requirement | Proposed Control |
|---|---|
| APP 1 – Open and Transparent Management | Privacy policies and accountability |
| APP 8 – Cross-Border Disclosure | Overseas data flow assessment and governance |
| APP 11 – Security of Personal Information | Encryption, access controls, DLP and monitoring |
| APP 11.2 – Destruction and De-identification | Retention policies and secure deletion or de-identification when personal information is no longer needed, subject to applicable exceptions. |

### Notifiable Data Breaches (NDB) Scheme

FinRetail Global should establish a process to:

- Identify suspected data breaches.
- Investigate affected systems and information.
- Assess whether the breach is likely to result in serious harm.
- Notify affected individuals and the OAIC when notification is required.
- Document investigation and remediation activities.

Under the NDB Scheme, organisations must take reasonable steps to complete an eligible data breach assessment within 30 calendar days. Eligible breaches must be notified as soon as practicable.

### Cross-Border Data Protection

FinRetail Global operates in Melbourne, Sydney, Brisbane and Colombo.

The organisation should assess how personal information is accessed, stored and disclosed across these locations.

APP 8 applies to certain disclosures of personal information to overseas recipients. The organisation should determine whether information is shared with a separate overseas entity or recipient, rather than assuming that internal access by another office automatically constitutes an overseas disclosure.

Where APP 8 applies, reasonable steps must be taken to ensure that the overseas recipient handles personal information in accordance with the Australian Privacy Principles, subject to applicable exceptions.

## 6. GDPR Alignment

**Purpose:** GDPR protects personal information of individuals within its scope.

GDPR may apply to FinRetail Global if its activities meet the requirements of Article 3, including certain activities involving individuals in the European Union.

An international business presence alone does not automatically make GDPR applicable.

### Relevant GDPR Articles

| GDPR Article | Requirement | Proposed Security Approach |
|---|---|---|
| Article 5 | Data Processing Principles | Data minimisation and retention governance |
| Article 25 | Data Protection by Design and Default | Privacy built into systems and processes |
| Article 30 | Records of Processing Activities | Maintain processing records where required |
| Article 32 | Security of Processing | Encryption, access control and resilience |
| Article 33 | Personal Data Breach Notification | Supervisory authority notification |
| Article 34 | Communication of Personal Data Breaches | Notify affected individuals when required |

Where GDPR applies, qualifying personal data breaches generally require notification to the supervisory authority within 72 hours of becoming aware, where feasible, unless an exception applies.

## 7. ASD Essential Eight

The Essential Eight provides eight mitigation strategies to help organisations reduce common cybersecurity threats.

| Strategy | Proposed Implementation |
|---|---|
| Application Control | Restrict unauthorised applications |
| Patch Applications | Regularly update software |
| Configure Microsoft Office Macros | Restrict potentially harmful macros |
| User Application Hardening | Restrict risky application features |
| Restrict Administrative Privileges | Apply least privilege |
| Patch Operating Systems | Regularly update Windows systems |
| Multi-Factor Authentication | Enforce MFA |
| Regular Backups | Maintain and test protected backups |

FinRetail Global should assess its current maturity and establish appropriate target maturity levels based on its business risks.

## 8. Data Breach Governance

Potential privacy breaches must be escalated immediately for investigation and legal assessment.

FinRetail Global should follow a documented data breach response process.

### Proposed Data Breach Response Process

1. **Identify:** Detect and report a suspected data breach.
2. **Contain:** Limit further access or exposure.
3. **Investigate:** Determine what happened and what information was affected.
4. **Assess:** Evaluate the risk of serious harm and applicable notification requirements.
5. **Notify:** Inform the relevant authorities and affected individuals when legally required.
6. **Remediate:** Fix the security weakness and prevent recurrence.
7. **Document:** Record findings, decisions and corrective actions.


### 8.1 Data Breach Response Workflow

The following workflow illustrates how FinRetail Global should manage a potential data breach, from initial detection through investigation, notification assessment and remediation.

```mermaid
flowchart TD
    A["Potential Data Breach Detected"] --> B["Report and Escalate Immediately"]
    B --> C["Contain the Incident and Preserve Evidence"]
    C --> D["Investigate the Breach"]
    D --> E["Assess Privacy Impact and Notification Requirements"]

    E --> F{"Is Notification Required?"}

    F -->|Yes| G["Notify Relevant Authorities and Affected Individuals"]
    F -->|No| H["Document Assessment and Decision"]

    G --> I["Remediation and Recovery"]
    H --> I

    I --> J["Review Lessons Learned"]
    J --> K["Update Security Controls and Procedures"]
```


### Notification Requirements

- Australian NDB Scheme: Assess eligible breaches and notify as soon as practicable.
- GDPR: Where applicable, notify the supervisory authority within 72 hours where feasible for qualifying breaches.
- PCI-DSS: Follow applicable contractual, payment brand and incident reporting requirements.

## 9. Compliance Evidence

FinRetail should maintain evidence demonstrating that relevant security controls are implemented and operating effectively.

Examples include:

| Evidence | Purpose |
|---|---|
| Approved information security policies | Demonstrates documented security governance. |
| Information security risk register | Records identified risks and their ownership. |
| Risk treatment records | Shows how security risks are addressed or accepted. |
| MFA and Conditional Access configurations | Supports evidence of identity security controls. |
| Privileged access review records | Demonstrates oversight of administrative permissions. |
| Microsoft Defender security reports | Provides evidence of endpoint security monitoring. |
| Microsoft Sentinel monitoring and incident records | Supports evidence of security logging and investigation. |
| Vulnerability assessment reports | Records identified technical weaknesses. |
| Patch management reports | Demonstrates software update activities. |
| Backup and recovery test results | Provides evidence of recovery readiness. |
| Data classification and DLP configurations | Supports evidence of information protection controls. |
| Audit findings and corrective action records | Demonstrates compliance review and improvement. |
| Data breach investigation records | Documents breach assessments and decisions. |
| Security awareness training records | Demonstrates employee security awareness activities. |

Evidence should be stored securely, assigned an appropriate owner and reviewed at suitable intervals.

## 10. Compliance Priorities

The organisation should prioritise the following activities:

1. Review existing security controls and identify compliance gaps.
2. Protect customer and payment information.
3. Strengthen identity and access management.
4. Improve endpoint and cloud security.
5. Establish security policies and procedures.
6. Improve security monitoring and incident response.
7. Assess cross-border data handling arrangements.
8. Conduct regular compliance assessments.
9. Maintain evidence of security control effectiveness.

## 11. Conclusion

Compliance is an important part of FinRetail Global's cybersecurity strategy.

By addressing the Australian Privacy Act, Essential Eight, ISO 27001, PCI-DSS and GDPR requirements, the organisation can improve information protection, reduce security risks and strengthen customer trust.

The proposed security controls will support the organisation's Zero Trust Architecture and help protect its customer information, payment systems and business operations.

Compliance should be reviewed regularly to ensure that security controls remain effective as the organisation grows.

## References

- [ISO/IEC 27001 – Information Security Management](https://www.iso.org/standard/27001)
- [PCI Security Standards Council](https://www.pcisecuritystandards.org/)
- [Australian Privacy Principles – OAIC](https://www.oaic.gov.au/privacy/australian-privacy-principles)
- [Notifiable Data Breaches – OAIC](https://www.oaic.gov.au/privacy/notifiable-data-breaches)
- [ASD Essential Eight – Australian Cyber Security Centre](https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/essential-eight)
- [GDPR – Official European Union Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
