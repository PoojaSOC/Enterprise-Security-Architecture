# 04. Essential Eight – Security Improvement Plan

## 1. Purpose

This document identifies how FinRetail Global can strengthen its cybersecurity by applying the ASD Essential Eight mitigation strategies.

The recommendations are based on the company's existing security gaps, technology environment and previous security incidents.

## 2. Essential Eight – Current Gaps and Proposed Solutions

The following table connects each Essential Eight strategy with FinRetail's current security position and the proposed technology or improvement.

| Mitigation Strategy | Current-State Gap | Proposed Solution |
|---|---|---|
| Application Control | Application control is not documented in the case study. | Assess and introduce App Control for Business to restrict unauthorised applications. |
| Patch Applications | A formal application patching process is not documented. | Use Microsoft Intune and vulnerability management to identify and address application weaknesses. |
| Restrict Microsoft Office Macros | Macro restrictions are not documented. | Apply Microsoft Office policies through suitable management tools to restrict untrusted macros. |
| User Application Hardening | Application hardening standards are not documented. | Introduce security baselines and browser security policies. |
| Restrict Administrative Privileges | No Privileged Identity Management (PIM) is currently in place. | Introduce Entra PIM, role-based access control (RBAC) and separate administrator accounts. |
| Patch Operating Systems | A centralised operating system patching process is not documented. | Use Windows Update for Business and Azure Update Manager where appropriate. |
| Multi-Factor Authentication | MFA is enabled for administrators only. | Extend MFA using Conditional Access and phishing-resistant authentication methods. |
| Regular Backups | Daily backups exist, but recovery assurance is unknown. | Protect backup copies and conduct regular restoration testing. |

**Important:** These technologies can help achieve the required security outcomes, but installing or configuring them does not automatically establish Essential Eight maturity. FinRetail must also test the controls and maintain evidence of their effectiveness.

## 3. Recommended Implementation Priorities

Based on the incidents in the case study, FinRetail should focus on the following areas first:

| Priority | Security Improvement | Reason |
|---|---|---|
| High | Extend MFA to standard users. | Reduce the risk of another compromised Microsoft 365 account. |
| High | Improve endpoint protection and patching. | Reduce the risk of another ransomware incident. |
| High | Protect backups and test recovery. | Improve recovery after ransomware or data loss. |
| Medium | Introduce application control and application hardening. | Reduce the risk of malicious or unauthorised software. |
| Medium | Strengthen privileged access management. | Reduce unnecessary administrator access. |

Implementation should be planned according to risk, available resources and the approved cybersecurity budget.

## 4. ASD Essentials – Future Consideration and Alignment

ASD Essentials expands on the Essential Eight by providing broader cybersecurity guidance for enterprise IT, cloud and operational technology environments.

For FinRetail, the enterprise IT and cloud areas are particularly relevant because of its Microsoft 365, Entra ID, Azure and endpoint infrastructure.

FinRetail should:

- Review its existing security controls.
- Identify relevant ASD Essentials requirements.
- Compare current controls against the expected outcomes.
- Address gaps in governance, monitoring and incident response.
- Maintain evidence and review control effectiveness.

Existing Essential Eight improvements can support this transition, but they do not automatically demonstrate ASD Essentials alignment.

## 5. Control Assurance Lifecycle

The following lifecycle shows how FinRetail should manage and improve its security controls.

```mermaid
flowchart TD
    A[Identify Security Risks] --> B[Select Suitable Controls]
    B --> C[Implement Controls]
    C --> D[Test Control Effectiveness]
    D --> E[Record and Review Evidence]
    E --> F[Improve Weak Controls]
    F --> A
```

Each control should be reviewed and tested. If a weakness is identified, corrective action should be taken and the control tested again.

## 6. Assessment Status

This document presents proposed improvements for FinRetail Global.

The following work is still required:

- Complete an Essential Eight maturity assessment.
- Confirm the suitability and availability of proposed technologies.
- Implement and test the selected controls.
- Collect supporting evidence.
- Conduct an ASD Essentials gap assessment.

No maturity level or control effectiveness rating is being claimed at this stage.

## 7. Conclusion

The Essential Eight provides FinRetail with a practical approach to improving its security.

By addressing identity protection, application security, patching, privileged access and backup recovery, the organisation can reduce the risks highlighted in its previous incidents.

The proposed controls should be implemented in stages and supported by testing and evidence.

## References

- [Australian Cyber Security Centre – Essential Eight](https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/essential-eight)
- [ASD – Essential Eight Maturity Model](https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/essential-eight/essential-eight-maturity-model)
- [ASD – Transitioning from the Essential Eight](https://www.cyber.gov.au/essentials/publication/transitioning-from-the-essential-eight)
- [Microsoft Intune](https://learn.microsoft.com/en-us/mem/intune/fundamentals/what-is-intune)
- [Microsoft Entra Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
