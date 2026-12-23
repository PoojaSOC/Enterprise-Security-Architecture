# Enterprise Cybersecurity Risk Assessment

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture Design  
**Assessment Type:** Current-State Cybersecurity Risk Assessment  
**Assessment Status:** Initial Assessment  

---

## 1. Assessment Objective

The purpose of this assessment is to identify, analyse and prioritise cybersecurity risks that could affect FinRetail Global's business operations, customer information, financial transactions and critical infrastructure.

The assessment supports informed security decisions and helps the organisation prioritise security improvements within its approved cybersecurity budget of AUD $250,000.

The assessment also provides a foundation for the proposed enterprise security architecture.

## 2. Risk Assessment Methodology

A qualitative risk assessment approach is used to evaluate the identified cybersecurity risks.

Each risk is assessed using two factors:

- **Likelihood:** How likely the risk is to occur.
- **Impact:** How serious the consequences could be for the organisation.

The overall risk score is calculated using:

**Risk Score = Likelihood × Impact**

Both factors are rated from 1 to 5.

## 3. Risk Rating Criteria

### 3.1 Likelihood

| Score | Rating | Description |
|---|---|---|
| 1 | Rare | Very unlikely to occur |
| 2 | Unlikely | Not expected, but possible |
| 3 | Possible | May occur under certain conditions |
| 4 | Likely | Expected to occur |
| 5 | Almost Certain | Very likely to occur |

### 3.2 Impact

| Score | Rating | Description |
|---|---|---|
| 1 | Insignificant | Very limited business impact |
| 2 | Minor | Small operational disruption |
| 3 | Moderate | Noticeable business impact |
| 4 | Major | Significant financial or operational damage |
| 5 | Severe | Serious financial, regulatory or business consequences |

### 3.3 Risk Severity

| Risk Score | Severity |
|---|---|
| 17–25 | Critical |
| 10–16 | High |
| 5–9 | Moderate |
| 1–4 | Low |

## 4. Existing Security Controls and Gaps

The following table summarises the security weaknesses relevant to this assessment.

| Security Area | Existing Security State | Identified Gap |
|---|---|---|
| Identity | MFA for administrators | Standard users do not have enforced MFA |
| Endpoint | Microsoft Defender Antivirus | No EDR or centralised endpoint monitoring |
| Cloud | Azure Security Center Basic | No CSPM or workload protection |
| SOC | Basic log collection | No SIEM or SOAR |
| Data Protection | Daily backups | No DLP or data classification |
| BYOD | Personal mobile devices allowed | No formal BYOD policy |

These weaknesses increase the organisation's exposure to identity attacks, ransomware, data breaches and delayed threat detection.

## 5. Enterprise Cybersecurity Risk Register

The following register identifies 12 key cybersecurity risks based on the case study.

| ID | Security Risk | Likelihood | Impact | Score | Severity |
|---|---|---:|---:|---:|---|
| R-01 | Phishing and credential compromise | 5 | 5 | 25 | Critical |
| R-02 | Ransomware infection | 5 | 5 | 25 | Critical |
| R-03 | Azure storage data exposure | 4 | 5 | 20 | Critical |
| R-04 | Delayed threat detection | 5 | 4 | 20 | Critical |
| R-05 | Privileged account compromise | 4 | 5 | 20 | Critical |
| R-06 | Sensitive customer data leakage | 4 | 5 | 20 | Critical |
| R-07 | Unmanaged devices and BYOD | 4 | 4 | 16 | High |
| R-08 | Cloud workload compromise | 4 | 4 | 16 | High |
| R-09 | Regulatory non-compliance | 3 | 5 | 15 | High |
| R-10 | Inadequate recovery readiness | 3 | 5 | 15 | High |
| R-11 | Unauthorised internal access | 3 | 4 | 12 | High |
| R-12 | Unauthorised network access | 3 | 4 | 12 | High |

*Note: Likelihood and impact scores are initial analyst-assigned estimates based on the available case study information. They are not measured probabilities.*

## 6. Risk Evidence and Justification

This section explains the reasoning behind selected risk ratings.

### R-01: Phishing and Credential Compromise

**Evidence:** A finance officer entered login credentials into a fake Microsoft 365 login page. Attackers accessed the mailbox and created forwarding rules.

**Likelihood:** 5 – Almost Certain.

**Impact:** 5 – Severe.

**Reason:** A phishing incident has already occurred, and MFA is not enforced for standard users.

### R-02: Ransomware Infection

**Evidence:** A ransomware attack affected 35 employee laptops and one file server. Recovery took four days.

**Likelihood:** 5 – Almost Certain.

**Impact:** 5 – Severe.

**Reason:** The organisation has already experienced a ransomware incident and lacks EDR and centralised endpoint monitoring.

### R-03: Azure Storage Data Exposure

**Evidence:** An Azure Storage Account was publicly exposed for 12 days, with approximately 120,000 records exposed.

**Likelihood:** 4 – Likely.

**Impact:** 5 – Severe.

**Reason:** The incident demonstrates the consequences of incorrect cloud storage configurations and insufficient monitoring.

### R-04: Delayed Threat Detection

**Evidence:** The organisation currently has basic log collection but no SIEM or SOAR.

**Likelihood:** 5 – Almost Certain.

**Impact:** 4 – Major.

**Reason:** Without centralised security monitoring, suspicious activities may not be identified and investigated quickly.

### R-05: Privileged Account Compromise

**Evidence:** Privileged access management is not implemented, and the organisation does not have a formal PIM solution.

**Likelihood:** 4 – Likely.

**Impact:** 5 – Severe.

**Reason:** Compromised privileged accounts could provide attackers with extensive access to business systems.

### R-06: Sensitive Customer Data Leakage

**Evidence:** The organisation stores customer and financial information but does not have formal DLP or data classification controls.

**Likelihood:** 4 – Likely.

**Impact:** 5 – Severe.

**Reason:** Sensitive information could be shared or accessed without appropriate protection.

*The remaining risk scores are initial assessments based on the identified technology and control gaps. They should be validated through further technical reviews.*

## 7. Risk Prioritisation

The risk register identifies six Critical risks and six High risks.

The following priorities are recommended:

| Priority | Risk IDs | Focus Area |
|---|---|---|
| Immediate | R-01, R-02, R-03 | Phishing, ransomware and cloud data exposure |
| High | R-04, R-05, R-06 | Detection, privileged access and data protection |
| Planned | R-07, R-08, R-09, R-10 | Device security, cloud workloads, compliance and recovery |
| Planned | R-11, R-12 | Internal access and network security |

Critical risks should receive immediate management attention. High risks should be addressed through the security architecture and implementation roadmap.

## 8. Proposed Risk Treatment Plan

The following controls are recommended to reduce the identified risks.

| Risk ID | Recommended Security Controls | Proposed Risk Owner |
|---|---|---|
| R-01 | MFA, Conditional Access, Defender for Office 365 | Identity and Email Security |
| R-02 | Defender for Endpoint, ASR, protected backups | Endpoint Security |
| R-03 | Azure Policy, CSPM, private endpoints | Cloud Security |
| R-04 | Microsoft Sentinel, Defender XDR, SOAR | SOC Team |
| R-05 | PIM, RBAC, phishing-resistant MFA | Identity Security |
| R-06 | Microsoft Purview DLP, sensitivity labels | Data Governance |
| R-07 | Intune, device compliance, app protection | Endpoint Security |
| R-08 | Defender for Cloud, workload protection | Cloud Security |
| R-09 | Compliance mapping and security assessments | Compliance Officer |
| R-10 | Immutable backups and recovery testing | Infrastructure Team |
| R-11 | RBAC, access reviews and least privilege | Identity Security |
| R-12 | Network segmentation, firewall and secure access | Infrastructure Team |

*Risk owners are proposed functional responsibilities and should be formally assigned by management.*

## 9. Risk Treatment Timeline

A phased approach is recommended to help the organisation manage security improvements.

| Timeframe | Recommended Activities |
|---|---|
| Immediate – 0 to 30 days | Enforce MFA, review privileged accounts, restrict public cloud access and review backup protection |
| Short Term – 31 to 60 days | Introduce endpoint protection improvements, configure Conditional Access and improve security monitoring |
| Medium Term – 61 to 90 days | Implement data protection policies, strengthen cloud workload security and conduct recovery testing |
| Ongoing | Review security risks, monitor alerts, perform access reviews and assess compliance |

The proposed timeline is a planning recommendation. Actual delivery will depend on available resources, licensing and management approval.

## 10. Residual Risk Assessment

Residual risk is the level of risk that remains after security controls have been implemented.

Security controls can reduce the likelihood or impact of a threat, but they cannot always eliminate the risk completely.

| Risk ID | Planned Security Controls | Target Residual Risk |
|---|---|---|
| R-01 | MFA, Conditional Access and email protection | Medium |
| R-02 | EDR, ASR and protected backups | Medium |
| R-03 | Cloud access restrictions and monitoring | Medium |
| R-04 | SIEM, detection rules and incident response | Medium |
| R-05 | PIM and privileged access controls | Medium |
| R-06 | DLP and data classification | Medium |
| R-07 | Intune and device compliance | Low |
| R-08 | Cloud workload protection | Medium |
| R-09 | Compliance assessments | Medium |
| R-10 | Immutable backups and recovery testing | Medium |
| R-11 | RBAC and access reviews | Low |
| R-12 | Network segmentation and firewall controls | Low |

*These are target ratings, not verified outcomes. Residual risks must be reassessed after the controls have been implemented and tested.*

## 11. Risk Acceptance and Management Approval

Some risks may remain even after security controls are introduced.

Any risk that cannot be fully mitigated should be documented and reviewed by the appropriate risk owner.

Management should consider:

- The potential business impact.
- The cost of additional security controls.
- Regulatory and contractual obligations.
- The organisation's acceptable risk level.
- Whether the remaining risk should be accepted or further reduced.

Risk acceptance should be formally documented and approved by authorised management.

## 12. Assessment Summary

The assessment identified 12 cybersecurity risks affecting FinRetail Global.

**Risk distribution:**

| Severity | Number of Risks |
|---|---:|
| Critical | 6 |
| High | 6 |
| Moderate | 0 |
| Low | 0 |
| **Total** | **12** |

The most urgent areas requiring attention are:

1. Phishing and identity protection.
2. Ransomware and endpoint security.
3. Cloud storage configuration.
4. Centralised security monitoring.
5. Privileged access management.
6. Sensitive data protection.

The assessment provides a risk-based foundation for the next stage of the project: designing an enterprise security architecture that addresses these identified weaknesses.

---

**Document Status:** Initial Current-State Risk Assessment  
**Next Stage:** Enterprise Security Architecture Design
