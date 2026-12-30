# 02 – Practical Security Controls

## 1. Purpose

This document records the security controls explored through practical training exercises supporting the proposed FinRetail security architecture.

The activities focus on understanding how identity, endpoint, cloud security and monitoring controls can help protect an organisation.

## 2. Practical Activities

| ID | Security Area | Practical Activity | Status |
|---|---|---|---|
| PC-01 | Identity Management | Created user accounts and security groups in Microsoft Entra ID | Completed in training lab |
| PC-02 | Access Control | Configured a Conditional Access policy in report-only mode | Completed in training lab |
| PC-03 | Endpoint Onboarding | Onboarded a Windows device to Microsoft Defender for Endpoint | Completed in training lab |
| PC-04 | Endpoint Protection | Reviewed and configured Defender Antivirus protection settings | Completed in training lab |
| PC-05 | Attack Surface Reduction | Explored endpoint protection and ASR policy settings | Completed in training lab |
| PC-06 | Security Monitoring | Used Microsoft Sentinel to review Azure Activity events and investigate storage account changes | Completed in training lab |
| PC-07 | Cloud Security | Reviewed Azure Storage security settings and validated storage access | Completed in training lab |

## 3. Practical Implementation Approach

The exercises follow a simple process:

1. Review the security requirement.
2. Identify the relevant Microsoft security technology.
3. Configure the selected control in the training environment.
4. Check whether the configuration works as expected.
5. Capture screenshots as supporting evidence.
6. Record findings and any limitations.

## 4. Detection and Monitoring

Centralised security monitoring is an important part of the proposed FinRetail architecture.

Practical exercises have explored Microsoft Sentinel for reviewing Azure Activity events, identifying storage account configuration changes and investigating security-related activity.

Microsoft Defender XDR has also been used in endpoint investigation exercises to review device activity and security telemetry.

These activities demonstrate selected monitoring and investigation capabilities in controlled training environments. They do not represent a fully deployed enterprise SOC or production monitoring service.

## 5. Practical Evidence

Screenshots and supporting notes are maintained in the project's evidence folders.

Evidence should show the relevant configuration or result while excluding passwords, access keys, personal information and other sensitive details.

## 6. Limitations

The practical activities were completed in controlled training environments.

They do not represent a deployment across FinRetail's actual employees, endpoints or cloud infrastructure.

Some proposed controls have not yet been practically tested. Their implementation and effectiveness will require further validation.
