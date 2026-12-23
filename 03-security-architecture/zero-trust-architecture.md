# FinRetail Global – Zero Trust Architecture

## 1. Introduction

Zero Trust is a security approach based on the principle of **"Never Trust, Always Verify."**

This means that users, devices and applications should not automatically be trusted, even when they are connected to the company network.

Every access request must be verified before access is granted.

For FinRetail Global, Zero Trust will help protect employee accounts, customer information, financial systems and company applications.

## 2. Why Does FinRetail Global Need Zero Trust?

The case study identifies several security weaknesses:

- MFA is enabled only for administrators.
- Standard employees do not have mandatory MFA.
- Conditional Access policies are not configured.
- Privileged Identity Management (PIM) is not implemented.
- There is no formal BYOD security policy.
- A phishing incident resulted in unauthorised access to an employee's Microsoft 365 mailbox.
- Customer information was exposed through a publicly accessible Azure storage account.

These incidents show the need for stronger identity verification, access restrictions and continuous security monitoring.

## 3. Three Main Principles of Zero Trust

### 3.1 Verify Explicitly

Always verify the identity of users and check their devices and access conditions before allowing access.

Proposed controls:
- Multi-Factor Authentication (MFA).
- Microsoft Entra ID.
- Conditional Access policies.
- Device compliance checks.

**Example:** An employee must complete MFA before accessing company applications.

### 3.2 Use Least Privilege Access

Users should receive only the permissions they need to perform their jobs.

Proposed controls:
- Role-Based Access Control (RBAC).
- Privileged Identity Management (PIM).
- Regular access reviews.
- Separate administrator and standard user accounts.

**Example:** An HR employee should not automatically have access to financial systems or customer payment information.

### 3.3 Assume Breach

The company should always be prepared for a security incident.

Security systems should continuously monitor activity and help detect suspicious behaviour.

Proposed controls:
- Microsoft Defender for Endpoint.
- Microsoft Defender XDR.
- Microsoft Sentinel.
- Security alerts and incident response procedures.

**Example:** If an employee's laptop shows suspicious activity, the security team can investigate and isolate the device to reduce further damage.

## 4. Proposed Zero Trust Security Controls

| Security Area | Proposed Technology | Purpose |
|---|---|---|
| Identity Management | Microsoft Entra ID | Manage employee identities |
| Authentication | MFA | Verify user identity |
| Access Control | Conditional Access | Check access conditions |
| Privileged Access | PIM | Control administrator permissions |
| Device Management | Microsoft Intune | Manage and check device compliance |
| Endpoint Protection | Defender for Endpoint | Detect and respond to endpoint threats |
| Data Protection | Microsoft Purview | Classify and protect sensitive information |
| Security Monitoring | Defender XDR and Sentinel | Detect and investigate security threats |

## 5. Zero Trust Architecture Diagram

The following diagram shows how the proposed Zero Trust security controls will work together.

```mermaid
flowchart TD
    A[Employees and Administrators] --> B[Microsoft Entra ID]

    B --> C[MFA]
    B --> D[Conditional Access]
    B --> E[Privileged Identity Management]

    C --> F[Identity Verification]
    D --> F
    E --> G[Controlled Admin Access]

    F --> H[Access to Company Resources]

    H --> I[Microsoft 365]
    H --> J[Azure Applications]
    H --> K[Company Devices]

    K --> L[Microsoft Intune]
    L --> M[Defender for Endpoint]

    I --> N[Microsoft Defender XDR]
    J --> N
    M --> N
    G --> N

    N --> O[Microsoft Sentinel]
    O --> P[Security Monitoring and Incident Response]
```

## 6. Applying Zero Trust to FinRetail Global

The proposed Zero Trust approach will be applied across the organisation:

**Employee access:** Require MFA and apply Conditional Access policies before allowing access to company resources.

**Administrator access:** Use PIM and least privilege to reduce unnecessary administrative permissions.

**Device security:** Use Intune and Defender for Endpoint to manage and monitor company devices.

**Cloud security:** Apply secure access permissions and monitor Azure resources to reduce the risk of unauthorised access and data exposure.

**Data protection:** Use Microsoft Purview to classify sensitive information and apply suitable protection policies.

**Security monitoring:** Use Defender XDR and Microsoft Sentinel to identify suspicious activity and support incident investigations.

## 7. Benefits of Zero Trust

Implementing Zero Trust will help FinRetail Global:

- Reduce the risk of unauthorised access.
- Improve protection against phishing attacks.
- Strengthen employee and administrator account security.
- Protect customer and financial information.
- Improve endpoint and cloud security.
- Support secure remote working.
- Improve security monitoring and incident response.
- Support regulatory and compliance requirements.

## 8. Implementation Considerations

Zero Trust should be introduced in stages rather than changing every security setting at once.

The organisation should:

1. Review existing users, devices and access permissions.
2. Prioritise MFA and Conditional Access.
3. Introduce least privilege and PIM for administrator accounts.
4. Improve device management and endpoint protection.
5. Strengthen cloud and data access controls.
6. Connect security alerts to central monitoring.
7. Test the controls with a pilot group before wider deployment.

Licensing, implementation costs and compatibility should be reviewed against the AUD $250,000 cybersecurity improvement budget.

## 9. Conclusion

Zero Trust will provide FinRetail Global with a stronger security approach by verifying every access request, limiting user permissions and continuously monitoring activity.

By introducing Microsoft Entra ID, MFA, Conditional Access, PIM, Intune, Defender and Microsoft Sentinel, the organisation can reduce security risks and better protect its business systems and customer information.
