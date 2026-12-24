# 02 – Security Architecture Implementation

## 1. Purpose

This document outlines the proposed security controls for FinRetail Global Pty Ltd. The controls address the main security weaknesses identified in the organisation's current environment.

## 2. Identity Security

**Proposed solution:** Microsoft Entra ID

- Enable MFA for all users.
- Introduce Conditional Access based on user, device and access risk.
- Use Privileged Identity Management (PIM) to control administrative access, subject to licensing.
- Apply role-based access control (RBAC) and least-privilege principles.

**Expected outcome:** Reduced risk of compromised accounts and unauthorised access.

## 3. Endpoint Security

**Proposed solution:** Microsoft Defender for Endpoint and Microsoft Intune

- Introduce endpoint detection and response (EDR).
- Configure Defender Antivirus and cloud-delivered protection.
- Apply Attack Surface Reduction (ASR) rules.
- Use Intune security baselines and device compliance policies.
- Monitor endpoint security alerts and device health.

**Expected outcome:** Improved endpoint protection and reduced ransomware risk.

## 4. Cloud Security

**Proposed solution:** Microsoft Defender for Cloud and Azure security controls

- Review Azure resource configurations and security recommendations.
- Restrict public access to Storage Accounts.
- Apply network access restrictions and private connectivity where appropriate.
- Protect Azure SQL databases through secure access and configuration.
- Review cloud security posture and workload protection requirements.

**Expected outcome:** Reduced risk of cloud misconfiguration and customer data exposure.

## 5. Security Monitoring and Incident Response

**Proposed solution:** Microsoft Sentinel and Microsoft Defender XDR

- Connect relevant Microsoft 365, Entra ID, Azure and endpoint data sources.
- Collect and review security logs.
- Configure analytics rules to detect suspicious activities.
- Investigate alerts and security incidents.
- Establish incident escalation and response procedures.

**Expected outcome:** Improved threat visibility, detection and incident response.

## 6. Data Protection and Recovery

**Proposed solution:** Microsoft Purview and Azure Backup

- Introduce data classification and sensitivity labels.
- Configure Data Loss Prevention (DLP) policies.
- Apply encryption and appropriate information protection controls.
- Protect backups from unauthorised access and ransomware.
- Establish backup restoration testing and recovery procedures.

**Expected outcome:** Better protection of customer information and improved business recovery capability.

## 7. Implementation Considerations

Implementation should be introduced in stages, starting with high-risk areas such as identity protection, endpoint security and publicly exposed cloud resources.

Licensing, compatibility, business impact and operational requirements should be reviewed before enabling each control. Policies should be tested in a controlled pilot before wider deployment.

## 8. Conclusion

The proposed controls provide a layered security approach for FinRetail. They address identity, endpoint, cloud, monitoring and data protection risks while supporting the organisation's Zero Trust and business security objectives.
