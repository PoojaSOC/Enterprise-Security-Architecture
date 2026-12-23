# Enterprise Security Risk Assessment

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture Design  
**Assessment Type:** Cybersecurity Risk Assessment  
**Assessment Status:** Initial Assessment  

---

## 1. Risk Assessment Methodology

This assessment uses a qualitative risk assessment approach to identify and prioritise cybersecurity risks affecting FinRetail Global.

Each risk is evaluated using two factors:

- **Likelihood:** How likely the risk is to happen.
- **Impact:** How much damage the risk could cause to the organisation.

A risk score is calculated by multiplying likelihood by impact.

**Risk Score = Likelihood × Impact**

The assessment uses a 1–5 scoring scale.

## 2. Risk Rating Criteria

### 2.1 Likelihood Scale

| Score | Rating | Description |
|---|---|---|
| 1 | Rare | Very unlikely to happen |
| 2 | Unlikely | Could happen, but not expected |
| 3 | Possible | May happen under certain conditions |
| 4 | Likely | Expected to happen |
| 5 | Almost Certain | Very likely to happen |

### 2.2 Impact Scale

| Score | Rating | Description |
|---|---|---|
| 1 | Insignificant | Very small business impact |
| 2 | Minor | Limited disruption |
| 3 | Moderate | Noticeable business disruption |
| 4 | Major | Significant financial or operational impact |
| 5 | Severe | Serious business, financial or data impact |

### 2.3 Risk Classification

| Risk Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

## 3. Initial Security Risk Register

The following risks are based on the security weaknesses and incidents identified in the FinRetail Global case study.

| ID | Identified Risk | Likelihood | Impact | Score | Risk Level |
|---|---|---:|---:|---:|---|
| R01 | Phishing and unauthorised mailbox access | 5 | 4 | 20 | Critical |
| R02 | Public exposure of sensitive cloud data | 4 | 5 | 20 | Critical |
| R03 | Ransomware affecting endpoints and servers | 4 | 5 | 20 | Critical |
| R04 | Unauthorised access due to weak user authentication | 4 | 4 | 16 | High |
| R05 | Lack of centralised security monitoring | 4 | 4 | 16 | High |
| R06 | Sensitive data leakage due to missing DLP and classification | 3 | 5 | 15 | High |
| R07 | Unmanaged personal mobile devices | 3 | 3 | 9 | Medium |

*Note: These are initial analyst-assigned scores based on the case study, not measured incident probabilities. They should be reviewed as more evidence becomes available.*

## 4. Risk Analysis and Recommended Treatment

### R01 – Phishing and Mailbox Compromise

**Risk:** Employees may be tricked into providing their login credentials through fraudulent emails and websites.

**Case study evidence:** A finance officer entered credentials into a fake Microsoft 365 login page. Attackers accessed the mailbox, created forwarding rules and viewed sensitive invoices.

**Potential impact:** Financial loss, exposure of business information and unauthorised access to communications.

**Recommended controls:**
- Enforce MFA for all users.
- Implement Conditional Access policies.
- Configure Microsoft Defender for Office 365 protections.
- Provide regular phishing awareness training.
- Monitor suspicious mailbox forwarding rules and sign-in activity.

### R02 – Cloud Data Exposure

**Risk:** Incorrect cloud storage permissions or configurations may expose sensitive information to the public.

**Case study evidence:** An Azure Storage Account was publicly exposed for 12 days, with approximately 120,000 records exposed.

**Potential impact:** Data exposure, privacy concerns, regulatory consequences and reputational damage.

**Recommended controls:**
- Disable public access unless specifically approved.
- Apply least-privilege access permissions.
- Implement Microsoft Defender for Cloud recommendations.
- Monitor cloud configuration changes.
- Use regular cloud security assessments.

### R03 – Ransomware Attack

**Risk:** Malicious software may encrypt business files and disrupt employee devices and servers.

**Case study evidence:** A ransomware incident affected 35 employee laptops and one file server. Recovery took four days, with a reported business impact of AUD $250,000.

**Potential impact:** Business interruption, financial loss and loss of access to important information.

**Recommended controls:**
- Deploy Microsoft Defender for Endpoint.
- Configure endpoint detection and response.
- Implement Attack Surface Reduction rules.
- Maintain tested and protected backups.
- Monitor suspicious endpoint activity.

### R04 – Weak Identity Protection

**Risk:** Standard user accounts may be compromised because MFA is not enforced for all users.

**Existing weakness:** MFA is enabled for administrators, but not enforced for standard users. Conditional Access and Privileged Identity Management are not implemented.

**Recommended controls:**
- Enforce MFA across user accounts.
- Configure Conditional Access.
- Implement Privileged Identity Management.
- Review privileged account permissions regularly.

### R05 – Limited Security Monitoring

**Risk:** Security threats may remain undetected because the organisation does not have a centralised SIEM or SOAR solution.

**Existing weakness:** The organisation currently has basic log collection but no SIEM, SOAR or formal threat hunting process.

**Recommended controls:**
- Implement Microsoft Sentinel.
- Centralise security logs.
- Configure detection rules and alerts.
- Develop incident response playbooks.
- Establish a regular threat hunting process.

### R06 – Sensitive Data Leakage

**Risk:** Sensitive customer and financial information may be shared, accessed or transferred without appropriate protection.

**Existing weakness:** No formal DLP, data classification or information protection labels are in place.

**Recommended controls:**
- Implement Microsoft Purview Information Protection.
- Introduce data classification.
- Configure Data Loss Prevention policies.
- Apply appropriate access restrictions.
- Monitor sensitive data sharing.

### R07 – Unmanaged Personal Mobile Devices

**Risk:** Personal mobile devices may access company information without consistent security controls.

**Existing weakness:** Personal mobile phones are allowed, but there is no formal BYOD policy.

**Recommended controls:**
- Develop a formal BYOD policy.
- Introduce Microsoft Intune device management.
- Apply appropriate device compliance requirements.
- Restrict access from non-compliant devices.

---

## 5. Risk Prioritisation

Based on the initial assessment, the following risks require the highest attention:

| Priority | Risk ID | Risk | Reason |
|---|---|---|---|
| 1 | R01 | Phishing and mailbox compromise | A real incident has already occurred |
| 2 | R02 | Cloud data exposure | Sensitive information was publicly exposed |
| 3 | R03 | Ransomware | Previous incident caused significant business disruption |
| 4 | R04 | Weak identity protection | Standard users do not have enforced MFA |
| 5 | R05 | Limited security monitoring | Threat detection and investigation capabilities are limited |

The three Critical risks should receive immediate attention. High risks should also be addressed through the security architecture and implementation roadmap.

## 6. Risk Treatment Strategy

The organisation should use the following risk treatment approaches:

| Treatment | Meaning | Example |
|---|---|---|
| Mitigate | Reduce the likelihood or impact | Introduce MFA and endpoint protection |
| Avoid | Stop the risky activity | Disable unnecessary public storage access |
| Transfer | Shift some financial risk to another party | Appropriate cyber insurance |
| Accept | Formally acknowledge a remaining risk | Accept a low-level risk with management approval |

The preferred approach for the major risks identified in this assessment is **risk mitigation** through improved security controls.

## 7. Residual Risk Assessment

Residual risk is the risk that remains after security controls have been implemented.

For example, MFA can reduce the risk of account compromise, but it cannot remove every phishing threat. Similarly, endpoint protection can reduce ransomware risk, but ongoing monitoring and recovery planning are still required.

Residual risk should be reassessed after controls are implemented and tested.

| Risk ID | Planned Control | Expected Residual Risk |
|---|---|---|
| R01 | MFA, Conditional Access and email protection | Medium |
| R02 | Cloud access restrictions and configuration monitoring | Medium |
| R03 | EDR, ASR rules and protected backups | Medium |
| R04 | MFA and privileged access management | Low |
| R05 | SIEM and incident response playbooks | Medium |
| R06 | DLP and data classification | Medium |
| R07 | BYOD policy and device management | Medium |

*These are target ratings for planning purposes, not verified results. They must be reassessed after implementation and validation.*

## 8. Assessment Conclusion

The assessment identifies significant cybersecurity risks across identity, cloud security, endpoint protection, data protection and security monitoring.

Previous incidents demonstrate that some of these risks have already affected the organisation.

The recommended treatments will provide a foundation for improving the organisation's security posture. The next stage of the project will use these findings to design an enterprise security architecture that addresses the highest-priority risks.

---

**Document:** Enterprise Security Risk Assessment  
**Project:** FinRetail Global Enterprise Security Architecture  
**Assessment:** Initial Risk Review
