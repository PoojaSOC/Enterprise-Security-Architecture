# Cybersecurity Incident Analysis

**Organisation:** FinRetail Global Pty Ltd  
**Assessment:** Enterprise Cybersecurity Risk Assessment

## 1. Incident Overview

FinRetail Global has experienced three significant cybersecurity incidents affecting employee accounts, sensitive information and business operations.

| Incident | Business Impact | Risk Rating |
|---|---|---|
| Phishing and mailbox compromise | AUD $75,000 | 🔴 **Critical** |
| Azure Storage exposure | 120,000 records exposed | 🔴 **Critical** |
| Ransomware | AUD $250,000 | 🔴 **Critical** |

**Combined known financial impact: AUD $325,000.**

The financial impact of the Azure Storage exposure has not been quantified.

## 2. Incident 01 – Phishing and Mailbox Compromise

### What Happened?

A finance employee entered their login credentials into a fake Microsoft 365 login page.

Attackers gained access to the employee's mailbox, created email forwarding rules and accessed sensitive financial communications.

**Business impact:** AUD $75,000.

### Identified Security Gaps

- MFA was not enforced for standard employees.
- Conditional Access was not implemented.
- Centralised security monitoring was limited.

### Recommended Security Controls

| Security Area | Recommended Control |
|---|---|
| Prevention | MFA and Conditional Access |
| Email Protection | Microsoft Defender for Office 365 |
| Detection | Monitor suspicious sign-ins and forwarding rules |
| Investigation | Microsoft Defender XDR and Microsoft Sentinel |
| Response | Revoke sessions, secure the account and remove malicious forwarding rules |

**Related Risk:** R-01 – Phishing and credential compromise.

**Risk Rating:** 🔴 **Critical**

## 3. Incident 02 – Azure Storage Exposure

### What Happened?

An Azure Storage Account was accidentally exposed publicly for 12 days.

Approximately 120,000 records were exposed. The affected information included customer records, financial reports and internal documents.

### Identified Security Gaps

- No Cloud Security Posture Management (CSPM).
- Insufficient cloud configuration governance.
- Limited proactive exposure monitoring.

### Recommended Security Controls

| Security Area | Recommended Control |
|---|---|
| Prevention | Azure Policy and restricted public access |
| Access Control | Azure RBAC and private endpoints |
| Detection | Microsoft Defender for Cloud and storage monitoring |
| Investigation | Azure activity and storage logs |
| Response | Restrict public access and investigate the exposure |

**Related Risk:** R-03 – Azure storage data exposure.

**Risk Rating:** 🔴 **Critical**

## 4. Incident 03 – Ransomware

### What Happened?

A ransomware incident affected 35 employee laptops and one file server.

The company required four days for recovery and experienced an estimated business impact of AUD $250,000.

The initial infection method was not identified in the case study.

### Identified Security Gaps

- No Endpoint Detection and Response (EDR).
- No centralised endpoint monitoring.
- No SIEM or automated response capabilities.

### Recommended Security Controls

| Security Area | Recommended Control |
|---|---|
| Prevention | Attack Surface Reduction (ASR) rules and patch management |
| Endpoint Protection | Microsoft Defender for Endpoint |
| Detection | Microsoft Defender XDR and Microsoft Sentinel |
| Containment | Isolate affected endpoints |
| Recovery | Protected backups and recovery testing |

**Related Risk:** R-02 – Ransomware infection.

**Risk Rating:** 🔴 **Critical**

## 5. Incident-to-Control Summary

| Security Incident | Main Security Improvement |
|---|---|
| Phishing | MFA, Conditional Access and email protection |
| Azure Storage Exposure | Azure Policy and cloud security monitoring |
| Ransomware | EDR, ASR and protected backups |


## 5. Incident-to-Control Architecture

The architecture below shows how FinRetail Global can use security controls to prevent, detect and respond to the three cybersecurity incidents identified in the case study.

```mermaid
flowchart TB
    subgraph INCIDENTS["Security Incidents"]
        P["Phishing and Mailbox Compromise"]
        C["Azure Storage Data Exposure"]
        R["Ransomware Attack"]
    end

    subgraph CONTROLS["Preventive and Protective Security Controls"]
        I["Identity and Email Security<br/>MFA | Conditional Access<br/>Defender for Office 365"]
        CL["Cloud Security<br/>Azure Policy | RBAC<br/>Private Endpoints | Defender for Cloud"]
        E["Endpoint Security<br/>Microsoft Defender for Endpoint<br/>ASR Rules | Patch Management"]
    end

    subgraph MONITORING["Centralised Security Monitoring"]
        S["Microsoft Sentinel<br/>Central Log Collection and Correlation"]
        X["Microsoft Defender XDR<br/>Endpoint, Identity and Email Alerts"]
    end

    subgraph RESPONSE["SOC Detection and Incident Response"]
        D["Threat Detection and Alert Prioritisation"]
        A["SOC Investigation and Analysis"]
        IR["Incident Response and Containment"]
        REC["Recovery and Service Restoration"]
    end

    IMP["Continuous Security Improvement<br/>Lessons Learned | Control Improvements<br/>Risk Register Review"]

    P --> I
    C --> CL
    R --> E

    I --> S
    CL --> S
    E --> S

    I --> X
    E --> X
    X --> S

    S --> D
    D --> A
    A --> IR
    IR --> REC
    REC --> IMP
    IMP -.-> CONTROLS

    classDef incident fill:#b91c1c,color:#ffffff,stroke:#7f1d1d,stroke-width:2px
    classDef control fill:#e9e7ff,color:#222222,stroke:#7764c8,stroke-width:1.5px
    classDef monitoring fill:#0875c9,color:#ffffff,stroke:#07518a,stroke-width:2px
    classDef response fill:#fff0d6,color:#222222,stroke:#c58a27,stroke-width:1.5px
    classDef improvement fill:#166534,color:#ffffff,stroke:#14532d,stroke-width:2px

    class P,C,R incident
    class I,CL,E control
    class S,X monitoring
    class D,A,IR,REC response
    class IMP improvement
```

### Explanation

- **Phishing:** MFA, Conditional Access and email security help protect employee accounts and detect suspicious mailbox activity.
- **Azure storage exposure:** Azure Policy, RBAC and private endpoints help prevent unauthorised public access.
- **Ransomware:** Defender for Endpoint, ASR rules and patch management help protect company devices.
- **Microsoft Sentinel:** Collects and correlates security logs to help the SOC identify suspicious activity.
- **Microsoft Defender XDR:** Combines security alerts from supported endpoint, identity and email workloads.
- **SOC response:** Analysts investigate alerts, contain incidents and support recovery.
- **Continuous improvement:** Lessons learned help improve security controls and update the risk register.


## 6. Strategic Recommendations

Based on the three incidents, FinRetail Global should:

1. Strengthen identity and email security.
2. Improve endpoint protection against ransomware.
3. Secure Azure Storage configurations.
4. Introduce centralised security monitoring.
5. Develop documented incident response procedures.
6. Regularly test security controls.

## 7. Conclusion

The three incidents demonstrate the importance of stronger identity, endpoint and cloud security.

FinRetail Global should prioritise the recommended controls to reduce the chance of similar incidents happening again.

These improvements will support the organisation's proposed Zero Trust security architecture.
