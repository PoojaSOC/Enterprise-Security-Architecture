# Risk Scoring Evidence

## 1. Purpose

This document explains the likelihood and impact scores assigned to the 12 cybersecurity risks identified in the FinRetail Global case study.

The scores are based on known security incidents, identified security gaps and the organisation's business environment.

## 2. Risk Scoring Justification

Risk Score = Likelihood × Impact

| Risk ID | Risk | Likelihood | Impact | Score | Severity | Evidence |
|---|---|---:|---:|---:|---|---|
| R-01 | Phishing and credential compromise | 5 | 5 | 25 | Critical | Previous phishing incident and no enforced MFA for standard users. |
| R-02 | Ransomware infection | 5 | 5 | 25 | Critical | Previous ransomware incident affected 35 laptops and one server. |
| R-03 | Azure storage data exposure | 4 | 5 | 20 | Critical | Storage account publicly exposed for 12 days, affecting approximately 120,000 records. |
| R-04 | Delayed threat detection | 5 | 4 | 20 | Critical | No SIEM, SOAR or formal threat hunting process. |
| R-05 | Privileged account compromise | 4 | 5 | 20 | Critical | No PIM; privileged access controls require improvement. |
| R-06 | Sensitive customer data leakage | 4 | 5 | 20 | Critical | 3 million customer records and no formal DLP or data classification controls. |
| R-07 | Unmanaged devices and BYOD | 4 | 4 | 16 | High | Personal devices allowed without a formal BYOD policy. |
| R-08 | Cloud workload compromise | 4 | 4 | 16 | High | No CSPM or workload protection. |
| R-09 | Regulatory non-compliance | 3 | 5 | 15 | High | Important security controls are missing; compliance obligations require further assessment. |
| R-10 | Inadequate recovery readiness | 3 | 5 | 15 | High | Daily backups exist, but backup protection and recovery testing are not documented. |
| R-11 | Unauthorised internal access | 3 | 4 | 12 | High | No Conditional Access or PIM; least-privilege controls require review. |
| R-12 | Unauthorised network access | 3 | 4 | 12 | High | Network access controls require further technical assessment. |

## 3. Risk Scoring Summary

| Severity | Number of Risks |
|---|---:|
| Critical | 6 |
| High | 6 |
| Moderate | 0 |
| Low | 0 |
| **Total** | **12** |

## 4. Conclusion

The assessment identifies six Critical and six High cybersecurity risks.

Phishing, ransomware, cloud data exposure, delayed threat detection, privileged account compromise and sensitive data leakage require priority attention.

Some scores are initial analyst estimates and require further technical validation.
