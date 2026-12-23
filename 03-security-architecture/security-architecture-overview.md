# FinRetail Global – Enterprise Security Architecture Overview

## 1. Architecture Purpose and Scope

The purpose of this document is to present a proposed enterprise security architecture for FinRetail Global.

The architecture uses Microsoft security technologies to strengthen identity protection, endpoint security, cloud security, data protection and security monitoring.

The design aims to provide multiple layers of protection across the company's IT environment while supporting secure business operations.

## 2. Architecture Design Principles

The proposed architecture follows these security principles:

- **Zero Trust:** Verify every access request rather than automatically trusting users or devices.
- **Least Privilege:** Give users only the permissions required for their work.
- **Defence in Depth:** Use multiple security controls to protect systems and information.
- **Continuous Monitoring:** Monitor security events and investigate suspicious activities.
- **Secure by Design:** Include security controls when designing systems and services.
- **Compliance:** Align security controls with applicable regulatory and security requirements.

## 3. Proposed Enterprise Security Architecture

The proposed architecture connects identity, endpoint, cloud, network and data protection controls with centralised security monitoring.

```mermaid
flowchart TB

    USERS["Employees, Administrators, Developers and Contractors"]

    subgraph IDENTITY["Identity and Access Security"]
        ENTRA["Microsoft Entra ID"]
        MFA["MFA and Conditional Access"]
        PIM["Privileged Identity Management"]
    end

    subgraph ENDPOINT["Endpoint Security"]
        INTUNE["Microsoft Intune"]
        MDE["Microsoft Defender for Endpoint"]
        ASR["Attack Surface Reduction"]
    end

    subgraph CLOUD["Cloud and Network Security"]
        AZURE["Microsoft Azure"]
        DFC["Microsoft Defender for Cloud"]
        NET["Firewall and Network Segmentation"]
    end

    subgraph DATA["Data Protection"]
        PURVIEW["Microsoft Purview"]
        DLP["Data Loss Prevention"]
        LABELS["Sensitivity Labels and Classification"]
    end

    subgraph SOC["Centralised Security Operations"]
        XDR["Microsoft Defender XDR"]
        SENTINEL["Microsoft Sentinel"]
        SOAR["Automation and Incident Response"]
    end

    USERS --> ENTRA
    ENTRA --> MFA
    ENTRA --> PIM

    USERS --> INTUNE
    INTUNE --> MDE
    MDE --> ASR

    ENTRA --> AZURE
    AZURE --> DFC
    AZURE --> NET

    AZURE --> PURVIEW
    PURVIEW --> DLP
    PURVIEW --> LABELS

    ENTRA --> XDR
    MDE --> XDR
    DFC --> SENTINEL
    XDR --> SENTINEL
    PURVIEW --> SENTINEL

    SENTINEL --> SOAR

    classDef user fill:#e8eef7,stroke:#45658a,color:#172b45
    classDef identity fill:#e9e2ff,stroke:#7556b5,color:#30204f
    classDef endpoint fill:#dceeff,stroke:#3678b8,color:#163b60
    classDef cloud fill:#dff3ec,stroke:#39836c,color:#174b3a
    classDef data fill:#fff0d9,stroke:#c58b35,color:#674315
    classDef soc fill:#e2f0e2,stroke:#47804a,color:#214c25

    class USERS user
    class ENTRA,MFA,PIM identity
    class INTUNE,MDE,ASR endpoint
    class AZURE,DFC,NET cloud
    class PURVIEW,DLP,LABELS data
    class XDR,SENTINEL,SOAR soc
```

## 4. Main Security Technology Components

| Security Area | Proposed Technology | Main Purpose |
|---|---|---|
| Identity | Microsoft Entra ID | Manage identities and access |
| Authentication | MFA and Conditional Access | Verify users and control access |
| Privileged Access | Microsoft Entra PIM | Manage administrative permissions |
| Endpoint | Microsoft Defender for Endpoint | Detect and respond to endpoint threats |
| Device Management | Microsoft Intune | Manage device security and compliance |
| Cloud | Microsoft Defender for Cloud | Improve cloud security posture and workload protection |
| Network | Azure Firewall and network segmentation | Control and restrict network traffic |
| Data Protection | Microsoft Purview | Protect and govern sensitive information |
| SIEM | Microsoft Sentinel | Collect and analyse security events |
| XDR | Microsoft Defender XDR | Correlate security alerts across supported workloads |
| Automation | Sentinel playbooks | Support automated incident response |

## 5. Integration Between Security Layers

The proposed architecture connects the different security technologies to provide a coordinated security environment.

- Identity controls verify users before granting access.
- Endpoint controls protect company devices and monitor suspicious activity.
- Cloud controls monitor Azure resources and help identify configuration weaknesses.
- Data protection controls help prevent unauthorised access and sharing of sensitive information.
- Defender XDR correlates security signals across supported Microsoft security products.
- Microsoft Sentinel provides centralised security monitoring and investigation.
- Automation and incident response playbooks help the SOC respond consistently to security alerts.

## 6. Alignment with Management Requirements

| Management Requirement | Proposed Architecture Solution |
|---|---|
| Implement Zero Trust | MFA, Conditional Access, PIM and least-privilege access |
| Reduce phishing incidents | MFA, email security and Defender for Office 365 |
| Improve detection and response | Defender XDR, Sentinel and response playbooks |
| Protect customer information | Microsoft Purview, DLP and sensitivity labels |
| Enable secure remote working | Intune, device compliance and Conditional Access |
| Meet compliance requirements | Security policies, monitoring, data protection and audit evidence |

## 7. Architecture Assumptions and Design Boundaries

The following points apply to this proposed design:

- Existing Microsoft 365 E5 licensing will be assessed when selecting Microsoft security features.
- Additional Azure services and licensing requirements must be reviewed before deployment.
- Security configurations will be tested in a controlled environment before production rollout.
- Network security requirements will be confirmed through further technical assessment.
- Implementation priorities must remain within the approved AUD $250,000 cybersecurity improvement budget.
- Proposed controls are design recommendations and are not considered implemented until configuration and validation are completed.

## 8. Conclusion

The proposed enterprise security architecture provides a layered approach to protecting FinRetail Global's IT environment.

It connects identity, endpoint, cloud, network and data protection technologies with centralised security monitoring.

The architecture supports the organisation's Zero Trust objectives, improves threat detection and response, protects sensitive information and provides a foundation for stronger security governance.

Further detailed designs and practical validation will be documented in the relevant architecture and implementation sections.
