# FinRetail Global – Identity and Email Security Architecture

## 1. Purpose

The purpose of this document is to explain how FinRetail Global can protect employee identities, privileged accounts and business email.

The design aims to reduce phishing attacks, prevent unauthorised access and protect sensitive company information.

## 2. Current Security Challenges

The case study identifies the following identity and email security gaps:

- MFA is enabled only for administrators.
- Standard employees do not have mandatory MFA.
- Conditional Access policies are not configured.
- Privileged Identity Management (PIM) is not implemented.
- A finance employee was tricked into entering credentials on a fake Microsoft 365 login page.
- Attackers accessed the employee's mailbox and created email forwarding rules.

These weaknesses increase the risk of account compromise and sensitive information exposure.

## 3. Proposed Identity Security Controls

### 3.1 Microsoft Entra ID

Microsoft Entra ID will be used as the central identity and access management platform.

It will help FinRetail Global manage employee identities and control access to company applications and resources.

### 3.2 Multi-Factor Authentication (MFA)

MFA will be required for all employees, administrators and contractors.

MFA adds an extra verification step when users sign in. This helps protect accounts even if an attacker obtains a password.

### 3.3 Conditional Access

Conditional Access policies will check sign-in conditions before allowing access.

Proposed policies include:

- Require MFA for all users.
- Block sign-ins from high-risk locations where appropriate.
- Require compliant devices for access to sensitive company resources.
- Apply stronger access controls to administrator accounts.
- Block legacy authentication where supported and tested.

### 3.4 Privileged Identity Management (PIM)

PIM will help control access to administrator roles.

Proposed controls include:

- Use just-in-time privileged access.
- Require approval for selected sensitive roles.
- Require MFA for privileged role activation.
- Review administrator access regularly.
- Remove unnecessary permanent administrator permissions.

## 4. Proposed Email Security Controls

### 4.1 Microsoft Defender for Office 365

Microsoft Defender for Office 365 will provide additional protection against email-based threats.

Proposed controls include:

- Safe Links to check potentially harmful links.
- Safe Attachments to analyse suspicious email attachments.
- Anti-phishing policies.
- Protection against impersonation attempts.
- Detection of suspicious email activity.

### 4.2 Email Authentication

FinRetail Global should configure and monitor:

- SPF – identifies authorised mail servers.
- DKIM – helps verify that email messages have not been altered.
- DMARC – provides a policy for handling emails that fail authentication checks.

These controls help reduce email spoofing and impersonation risks.

### 4.3 Mailbox Monitoring

Security monitoring should identify suspicious mailbox activity, including:

- Unexpected email forwarding rules.
- Unusual sign-in activity.
- Suspicious inbox rules.
- Unusual mailbox access.
- Unexpected changes to email settings.

## 5. Proposed Identity and Email Security Architecture

The following diagram shows how the proposed controls work together.

```mermaid
flowchart TD
    A[Employees and Administrators] --> B[Microsoft Entra ID]

    B --> C[MFA]
    B --> D[Conditional Access]
    B --> E[Privileged Identity Management]

    C --> F[Secure Authentication]
    D --> F
    E --> G[Controlled Admin Access]

    F --> H[Microsoft 365]
    H --> I[Exchange Online]

    I --> J[Defender for Office 365]
    J --> K[Safe Links and Safe Attachments]
    J --> L[Anti-Phishing Protection]

    I --> M[Mailbox Activity Monitoring]

    G --> N[Defender XDR and Microsoft Sentinel]
    M --> N
    J --> N

    N --> O[Security Alerts and Incident Response]
```

## 6. Monitoring and Incident Response

Identity and email security alerts should be monitored through Microsoft Defender XDR and Microsoft Sentinel.

The security team should investigate:

- Repeated failed sign-in attempts.
- Unusual sign-in locations.
- Suspicious mailbox forwarding rules.
- Phishing messages and malicious links.
- Unexpected administrator role changes.

If an account is compromised, the response should include:

1. Disable or restrict the compromised account where appropriate.
2. Reset the user's password.
3. Revoke active sessions and refresh tokens.
4. Remove malicious mailbox forwarding rules.
5. Review mailbox activity and identify affected information.
6. Investigate related alerts and check for further compromise.

## 7. Expected Security Benefits

The proposed identity and email controls will help FinRetail Global:

- Reduce the risk of phishing-related account compromise.
- Protect employee and administrator accounts.
- Prevent unauthorised access to Microsoft 365.
- Improve detection of suspicious mailbox activity.
- Reduce the risk of sensitive business information being exposed.
- Support Zero Trust security requirements.

## 8. Conclusion

Strong identity and email security are important for protecting FinRetail Global against phishing and unauthorised access.

Implementing Microsoft Entra ID MFA, Conditional Access, PIM and Defender for Office 365 will strengthen account protection and improve email security.

The proposed controls should be tested and introduced in stages before full production deployment.
