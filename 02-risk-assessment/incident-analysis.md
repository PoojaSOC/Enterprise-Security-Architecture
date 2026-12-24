# Cybersecurity Incident Analysis

**Organisation:** FinRetail Global Pty Ltd  
**Assessment:** Enterprise Cybersecurity Risk Assessment

## Architecture Overview

The following diagram provides an overview of how FinRetail Global can prevent, detect and respond to cybersecurity incidents.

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

## 1. Incident Overview

FinRetail Global has experienced three significant cybersecurity incidents affecting employee accounts, sensitive information and business operations.

| Incident | Business Impact | Risk Rating |
|---|---:|---|
| Phishing and mailbox compromise | AUD $75,000 | 🔴 **Critical** |
| Azure Storage exposure | 120,000 records exposed | 🔴 **Critical** |
| Ransomware | AUD $250,000 | 🔴 **Critical** |

**Combined known financial impact: AUD $325,000.**

The financial impact of the Azure Storage exposure has not been quantified.

*Note: The risk ratings are provisional and should be confirmed against the likelihood and impact assessment in the main Risk Register.*

## 2. Incident 01 – Phishing and Mailbox Compromise

### What Happened?

A finance employee entered their login credentials into a fake Microsoft 365 login page.

Attackers gained access to the employee's mailbox, created email forwarding rules and accessed sensitive financial communications.

**Business impact:** AUD $75,000.

### Identified Security Gaps

- MFA was not enforced for standard employees.
- Conditional Access was not implemented.
- Centralised security monitoring was limited.
- Suspicious mailbox activity was not adequately monitored.

### Recommended Security Controls

| Security Area | Recommended Controls |
|---|---|
| Prevention | Enforce MFA and Conditional Access. |
| Email Protection | Use Microsoft Defender for Office 365 and appropriate email security policies. |
| Detection | Monitor suspicious sign-ins and unexpected email forwarding rules. |
| Investigation | Use Microsoft Defender XDR and Microsoft Sentinel to investigate security alerts and events. |
| Response | Revoke active sessions, secure the affected account and remove malicious forwarding rules. |

**Related Risk:** R-01 – Phishing and credential compromise.  
**Risk Rating:** 🔴 Critical (provisional).

## 3. Incident 02 – Azure Storage Exposure

### What Happened?

An Azure Storage Account was accidentally exposed publicly for 12 days.

Approximately 120,000 records were exposed. The affected information included customer records, financial reports and internal documents.

The financial impact of this exposure has not been quantified.

### Identified Security Gaps

- No Cloud Security Posture Management (CSPM).
- Insufficient cloud configuration governance.
- Limited proactive monitoring of public exposure.
- Inadequate controls to prevent unintended public access.

### Recommended Security Controls

| Security Area | Recommended Controls |
|---|---|
| Prevention | Use Azure Policy to restrict public access to storage resources. |
| Access Control | Apply Azure RBAC and least-privilege access. |
| Network Security | Use private endpoints where appropriate. |
| Detection | Use Microsoft Defender for Cloud and storage monitoring. |
| Investigation | Review Azure Activity Logs and relevant storage logs. |
| Response | Restrict public access, investigate the exposure and assess the information affected. |

**Related Risk:** R-03 – Azure Storage data exposure.  
**Risk Rating:** 🔴 Critical (provisional).

## 4. Incident 03 – Ransomware

### What Happened?

A ransomware incident affected 35 employee laptops and one file server.

The company required four days to recover and experienced an estimated business impact of AUD $250,000.

The initial infection method was not identified.

### Identified Security Gaps

- No Endpoint Detection and Response (EDR) capability.
- No centralised endpoint monitoring.
- No Security Information and Event Management (SIEM) solution.
- No automated incident response capabilities.

### Recommended Security Controls

| Security Area | Recommended Controls |
|---|---|
| Prevention | Apply security patches and configure Attack Surface Reduction (ASR) rules. |
| Endpoint Protection | Use Microsoft Defender for Endpoint. |
| Detection | Use Microsoft Defender XDR and Microsoft Sentinel to identify suspicious activity. |
| Containment | Isolate affected endpoints to help prevent further spread. |
| Recovery | Maintain protected backups and regularly test recovery procedures. |

**Related Risk:** R-02 – Ransomware infection.  
**Risk Rating:** 🔴 Critical (provisional).

## 5. Incident-to-Control Summary

| Security Incident | Recommended Security Controls |
|---|---|
| Phishing and mailbox compromise | MFA, Conditional Access, email protection and suspicious sign-in monitoring. |
| Azure Storage exposure | Azure Policy, RBAC, private endpoints and cloud security monitoring. |
| Ransomware | Microsoft Defender for Endpoint, ASR rules, patch management and protected backups. |

## 6. Incident-to-Control Architecture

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

### Architecture Explanation

- **Phishing:** MFA, Conditional Access and email security help protect employee accounts and detect suspicious mailbox activity.
- **Azure Storage exposure:** Azure Policy, RBAC and private endpoints help prevent unauthorised public access.
- **Ransomware:** Microsoft Defender for Endpoint, ASR rules and patch management help protect company devices.
- **Microsoft Sentinel:** Collects and correlates security logs to help the SOC identify suspicious activity.
- **Microsoft Defender XDR:** Combines security alerts from supported endpoint, identity and email workloads.
- **SOC response:** Analysts investigate alerts, contain incidents and support recovery.
- **Continuous improvement:** Lessons learned help improve security controls and update the risk register.

### How the Architecture Works

1. The three incidents are linked to their relevant security controls.
2. Security tools help monitor activity and identify suspicious behaviour.
3. Microsoft Sentinel and Microsoft Defender XDR support security monitoring and investigation.
4. SOC analysts investigate alerts and decide on the appropriate response.
5. The response process includes containment and recovery.
6. Lessons learned are used to improve security controls and review the Risk Register.

**Important:** Microsoft Sentinel and Microsoft Defender XDR have different roles. Sentinel is a SIEM platform for collecting and analysing security data. Defender XDR correlates security signals and alerts across supported Microsoft security products. They can work together as part of the SOC.

## 7. Strategic Recommendations

Based on the three incidents, FinRetail Global should prioritise the following improvements:

1. **Strengthen identity and email security:** Enforce MFA, implement Conditional Access and improve email protection.
2. **Improve endpoint protection:** Introduce Microsoft Defender for Endpoint, configure ASR rules and maintain regular security patching.
3. **Secure Azure resources:** Restrict public storage access, apply least-privilege permissions and introduce cloud security monitoring.
4. **Introduce centralised monitoring:** Use Microsoft Sentinel and Microsoft Defender XDR to improve security visibility and investigation.
5. **Develop incident response procedures:** Document how security incidents should be detected, investigated, contained and recovered.
6. **Test security controls regularly:** Review configurations, conduct authorised security tests and validate backup recovery.
7. **Maintain continuous improvement:** Review incidents, update the Risk Register and improve security controls based on lessons learned.

## 8. Conclusion

The three cybersecurity incidents demonstrate the importance of protecting employee identities, company endpoints and cloud resources.

The phishing incident highlights weaknesses in identity and email security. The Azure Storage exposure demonstrates the need for stronger cloud configuration controls. The ransomware incident shows the importance of endpoint protection, security monitoring and reliable recovery procedures.

The recommended controls support FinRetail Global's proposed Zero Trust security architecture and provide a foundation for improving its cybersecurity posture.

## Project Scope and Disclaimer

FinRetail Global is a fictional organisation created for this educational project. The security controls and architecture described in this document are proposed recommendations and have not been deployed in a production environment.

Practical cybersecurity exercises are completed separately in authorised training environments. These exercises demonstrate hands-on learning and do not represent a deployment of the proposed architecture at FinRetail Global.
