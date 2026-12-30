# FinRetail Global – Identity and Email Security Architecture

## 1. Purpose

This document proposes security controls to protect FinRetail Global's employee identities, privileged accounts and business email.

The design aims to reduce phishing-related account compromise and prevent unauthorised access to company resources.

## 2. Current Security Challenges

The case study identifies the following weaknesses:

- MFA is enabled only for administrators.
- Standard employees do not have mandatory MFA.
- Conditional Access policies are not configured.
- Privileged Identity Management (PIM) is not implemented.
- A finance employee entered credentials into a fake Microsoft 365 login page.
- Attackers accessed the employee's mailbox and created email forwarding rules.

These weaknesses increase the risk of account compromise and sensitive information exposure.

## 3. Proposed Identity Security Controls

### 3.1 Microsoft Entra ID

Microsoft Entra ID is proposed as the central identity and access management platform.

It will help manage employee identities and control access to company applications and resources.

### 3.2 Multi-Factor Authentication (MFA)

MFA should be required for all employees, administrators and contractors.

It adds an additional verification step during sign-in, helping protect accounts even if passwords are stolen.

### 3.3 Conditional Access

Conditional Access evaluates sign-in conditions before allowing access.

Proposed policies include:

- Require MFA for users.
- Block high-risk sign-ins where appropriate.
- Require compliant devices for access to sensitive resources.
- Apply stronger controls to administrator accounts.
- Block legacy authentication where supported and tested.

### 3.4 Privileged Identity Management (PIM)

PIM helps control access to administrator roles.

Proposed controls include:

- Just-in-time privileged access.
- Approval for selected sensitive roles.
- MFA for privileged role activation.
- Regular administrator access reviews.
- Removal of unnecessary permanent administrator permissions.

## 4. Proposed Email Security Controls

### 4.1 Microsoft Defender for Office 365

Microsoft Defender for Office 365 is proposed to provide additional protection against email-based threats.

Proposed controls include:

- **Safe Links:** Check potentially harmful links.
- **Safe Attachments:** Analyse suspicious email attachments.
- Anti-phishing policies.
- Protection against impersonation attempts.
- Detection of suspicious email activity.
- Provide phishing awareness training and a process for employees to report suspicious emails.

### 4.2 Email Authentication

FinRetail Global should configure and monitor three email authentication standards:

- **SPF:** Identifies authorised mail servers.
- **DKIM:** Helps verify that email messages have not been altered.
- **DMARC:** Defines how receiving email systems should handle messages that fail authentication checks.

These controls help reduce email spoofing and impersonation risks.

### 4.3 Mailbox Protection

The organisation should monitor:

- Unexpected email forwarding rules.
- Suspicious inbox rules.
- Unusual mailbox access.
- Unexpected changes to email settings.

These controls directly address the mailbox compromise experienced by the finance employee.

## 5. Proposed Identity and Email Security Architecture

The following diagram shows how identity protection and email security work together.

```mermaid id="q8m2vz"
flowchart TD
    A["Employees and Administrators"]
    B["Microsoft Entra ID"]
    C["MFA"]
    D["Conditional Access"]
    E["PIM"]
    F["Microsoft 365 and Business Applications"]

    G["Incoming and Outgoing Email"]
    H["Defender for Office 365"]
    I["Safe Links and Safe Attachments"]
    J["SPF, DKIM and DMARC"]

    K["Identity and Email Security Alerts"]
    L["Microsoft Defender XDR"]
    M["Microsoft Sentinel"]
    N["Security Team Investigation"]

    A --> B
    B --> C
    C --> D
    D --> F
    E --> B

    G --> H
    H --> I
    G --> J

    B --> K
    H --> K
    K --> L
    L --> M
    M --> N

    classDef identity fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef email fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef monitoring fill:#fef3c7,stroke:#d97706,color:#78350f

    class A,B,C,D,E,F identity
    class G,H,I,J email
    class K,L,M,N monitoring
```

## 6. Monitoring and Incident Response

Identity and email alerts should be monitored through Microsoft Defender XDR and Microsoft Sentinel, where the required integrations are configured.

The security team should investigate:

- Repeated failed sign-in attempts.
- Unusual sign-in activity.
- Suspicious mailbox forwarding rules.
- Phishing messages and malicious links.
- Unexpected administrator role changes.

If an account is compromised, the response should include:

1. Restrict or disable the compromised account where appropriate.
2. Reset the user's password.
3. Revoke active sessions and refresh tokens.
4. Remove malicious mailbox forwarding rules.
5. Review mailbox activity and identify affected information.
6. Investigate related alerts and check for further compromise.

## 7. Expected Security Benefits

The proposed architecture will help FinRetail Global:

- Reduce phishing-related account compromise.
- Protect employee and administrator accounts.
- Prevent unauthorised access to company resources.
- Improve detection of suspicious mailbox activity.
- Reduce the risk of sensitive information exposure.
- Support Zero Trust security principles.

## 8. Conclusion

Strong identity and email security are essential for protecting FinRetail Global against phishing and unauthorised access.

The proposed use of Microsoft Entra ID, MFA, Conditional Access, PIM and Defender for Office 365 will strengthen account protection and improve email security.

These improvements support the treatment of R-01 (Phishing and Credential Compromise), R-05 (Privileged Account Compromise) and R-11 (Unauthorised Internal Access).

These are proposed architecture improvements and have not been deployed in a production environment.
