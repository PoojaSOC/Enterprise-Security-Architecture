# Risk Scoring Evidence

## 1. Purpose

This document explains why each cybersecurity risk received its likelihood and impact score.

The scores are based on the incidents, security gaps and business environment described in the FinRetail Global case study.

## 2. Risk Scoring Justification

| Risk ID | Risk | Likelihood | Impact | Risk Score | Evidence and Reason |
|---|---|---:|---:|---:|---|
| R-01 | Phishing and credential compromise | 4 | 5 | 20 | A finance officer was successfully phished. MFA is not enabled for standard users. |
| R-02 | Ransomware infection | 4 | 5 | 20 | A previous ransomware incident affected 35 laptops and one file server, causing AUD $250,000 business impact. |
| R-03 | Azure storage data exposure | 4 | 5 | 20 | An Azure Storage Account was publicly exposed for 12 days, affecting 120,000 records. |
| R-04 | Delayed threat detection | 4 | 4 | 16 | The company has basic log collection but no SIEM, SOAR or formal threat hunting process. |
| R-05 | Privileged account compromise | 3 | 5 | 15 | Administrator MFA exists, but Privileged Identity Management (PIM) is not implemented. |
| R-06 | Sensitive customer data leakage | 4 | 5 | 20 | The company stores 3 million customer records and does not have DLP or data classification controls. |
| R-07 | Unmanaged devices and BYOD | 3 | 4 | 12 | Personal mobile phones are allowed, but there is no formal BYOD policy. |
| R-08 | Cloud workload compromise | 3 | 4 | 12 | Cloud Security Posture Management and workload protection are not implemented. |
| R-09 | Regulatory non-compliance | 3 | 5 | 15 | The company must meet several regulatory and security requirements, while important security controls are missing. |
| R-10 | Backup and recovery readiness | 3 | 4 | 12 | Daily backups exist, but the case study does not describe backup protection or recovery testing. |
| R-11 | Unauthorised internal access | 3 | 4 | 12 | Conditional Access and PIM are not implemented. Access permissions and least-privilege controls need further review. |
| R-12 | Unauthorised network access | 3 | 4 | 12 | Network access controls are not described in the case study. Further assessment is required. |

## 3. Risk Scoring Summary

- **Critical:** 4 risks
- **High:** 8 risks
- **Moderate:** 0 risks
- **Low:** 0 risks

## 4. Conclusion

The scoring identifies phishing, ransomware, Azure data exposure and sensitive data leakage as the highest-priority risks.

These risks should receive priority when planning security improvements.

Some risks require further technical validation because the case study does not provide complete information about the existing controls.
