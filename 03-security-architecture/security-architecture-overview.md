# FinRetail Global – Enterprise Security Architecture Overview

## 1. Architecture Purpose and Scope

The purpose of this document is to present the proposed enterprise security architecture for FinRetail Global.

FinRetail Global is a fictional Australian financial services and retail technology organisation. The proposed architecture uses Microsoft security technologies to strengthen identity protection, endpoint security, cloud security, network security, data protection and security monitoring.

The design aims to provide multiple layers of protection across the organisation's IT environment while supporting secure business operations.

This document provides an overview of the proposed design. Detailed technical designs are maintained in the individual architecture documents.

## 2. Architecture Design Principles

The proposed architecture follows these security principles:

- **Zero Trust:** Verify every access request rather than automatically trusting users or devices.
- **Least Privilege:** Give users only the permissions required for their work.
- **Defence in Depth:** Use multiple security controls to protect systems and information.
- **Continuous Monitoring:** Monitor security events and investigate suspicious activities.
- **Secure by Design:** Include security controls when designing systems and services.
- **Compliance:** Align security controls with applicable regulatory and security requirements.


## 3. Proposed Enterprise Security Architecture

The proposed architecture connects identity, endpoint, email, cloud, network and data protection controls with centralised security monitoring and incident response.

### Architecture Diagram

```mermaid
flowchart TB
    USERS["Employees, Administrators and Contractors"]

    subgraph IDENTITY["Identity and Access Security"]
        ENTRA["Microsoft Entra ID"]
        MFA["MFA and Conditional Access"]
        PIM["Privileged Identity Management"]
    end

    subgraph ENDPOINT["Endpoint Security"]
        DEVICES["Company Endpoints"]
        INTUNE["Microsoft Intune"]
        COMPLIANCE["Device Compliance"]
        MDE["Microsoft Defender for Endpoint"]
        ASR["Attack Surface Reduction"]
    end

    subgraph EMAIL["Email Security"]
        MDO["Microsoft Defender for Office 365"]
        EMAILPROT["Safe Links, Safe Attachments and Anti-Phishing"]
    end

    subgraph CLOUD["Cloud and Network Security"]
        AZURE["Azure Resources"]
        DFC["Microsoft Defender for Cloud"]
        CSPM["CSPM and Workload Protection"]
        AZPOLICY["Azure Policy"]
        FIREWALL["Azure Firewall and Network Segmentation"]
    end

    subgraph DATA["Data Protection"]
        INFORMATION["Customer and Business Information"]
        PURVIEW["Microsoft Purview"]
        DLP["DLP and Sensitivity Labels"]
        ENCRYPT["Encryption and Access Protection"]
    end

    subgraph MONITORING["Security Monitoring and Response"]
        XDR["Microsoft Defender XDR"]
        SENTINEL["Microsoft Sentinel"]
        SOC["Security Operations Centre"]
        PLAYBOOKS["Sentinel Playbooks"]
    end

    USERS --> ENTRA
    ENTRA --> MFA
    ENTRA --> PIM
    MFA --> AZURE
    MFA --> EMAIL

    USERS --> DEVICES
    DEVICES --> MDE
    DEVICES --> INTUNE
    INTUNE --> COMPLIANCE
    COMPLIANCE -. "Device compliance signals" .-> ENTRA
    MDE --> ASR

    USERS --> EMAIL
    EMAIL --> MDO
    MDO --> EMAILPROT

    AZURE --> DFC
    DFC --> CSPM
    AZPOLICY --> AZURE
    FIREWALL --> AZURE

    INFORMATION --> PURVIEW
    PURVIEW --> DLP
    PURVIEW --> ENCRYPT

    MDE --> XDR
    MDO --> XDR
    ENTRA -. "Supported identity signals" .-> XDR
    DFC -. "Supported security findings" .-> SENTINEL
    AZURE -. "Activity and diagnostic logs" .-> SENTINEL
    PURVIEW -. "Supported audit and DLP events" .-> SENTINEL

    XDR --> SENTINEL
    SENTINEL --> SOC
    SOC --> PLAYBOOKS

    classDef identity fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef endpoint fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef email fill:#fce7f3,stroke:#db2777,color:#831843
    classDef cloud fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef data fill:#cffafe,stroke:#0891b2,color:#164e63
    classDef monitoring fill:#fef3c7,stroke:#d97706,color:#78350f

    class USERS,ENTRA,MFA,PIM identity
    class DEVICES,INTUNE,COMPLIANCE,MDE,ASR endpoint
    class EMAIL,MDO,EMAILPROT email
    class AZURE,DFC,CSPM,AZPOLICY,FIREWALL cloud
    class INFORMATION,PURVIEW,DLP,ENCRYPT data
    class XDR,SENTINEL,SOC,PLAYBOOKS monitoring
```

*Note: This diagram represents the proposed logical architecture. Actual integrations and data flows depend on licensing, configuration, supported connectors and implementation.*


## 4. Main Security Technology Components

| **Security Area** | **Proposed Technology** | **Main Purpose** |
|---|---|---|
| Identity | Microsoft Entra ID | Manage identities and access |
| Authentication | MFA and Conditional Access | Verify users and control access |
| Privileged Access | Microsoft Entra PIM | Manage administrative permissions |
| Endpoint | Microsoft Defender for Endpoint | Detect and respond to endpoint threats |
| Device Management | Microsoft Intune | Manage device security and compliance |
| Email Security | Microsoft Defender for Office 365 | Protect against phishing and malicious email |
| Cloud | Microsoft Defender for Cloud | Improve cloud security posture and workload protection |
| Network | Azure Firewall and network segmentation | Control and restrict network traffic |
| Data Protection | Microsoft Purview | Protect and govern sensitive information |
| SIEM | Microsoft Sentinel | Collect and analyse security events |
| XDR | Microsoft Defender XDR | Correlate security signals across supported workloads |
| Automation | Sentinel playbooks | Support automated incident response |

## 5. Integration Between Security Layers

The proposed architecture connects the different security technologies to provide a coordinated security environment.

- Identity controls verify users before granting access.
- Endpoint controls protect company devices and monitor suspicious activity.
- Email security controls help detect and prevent phishing and malicious email.
- Cloud controls monitor Azure resources and help identify configuration weaknesses.
- Data protection controls help prevent unauthorised access and sharing of sensitive information.
- Microsoft Defender XDR correlates security signals across supported Microsoft security products.
- Microsoft Sentinel provides centralised security monitoring, event analysis and investigation.
- Sentinel playbooks can support automated response actions where integrations and permissions have been configured.

**Important distinction:** Defender XDR focuses on correlating security signals across supported Microsoft security products. Microsoft Sentinel provides broader SIEM capabilities for collecting and analysing security data from connected sources. They work together but serve different purposes.

## 6. Alignment with Management Requirements

| **Management Requirement** | **Proposed Architecture Solution** |
|---|---|
| Implement Zero Trust | MFA, Conditional Access, PIM and least-privilege access |
| Reduce phishing incidents | MFA, email security and Defender for Office 365 |
| Improve detection and response | Defender XDR, Sentinel and response playbooks |
| Protect customer information | Microsoft Purview, DLP and sensitivity labels |
| Enable secure remote working | Intune, device compliance and Conditional Access |
| Improve cloud security | Defender for Cloud, Azure Policy and network controls |
| Meet compliance requirements | Security policies, monitoring, data protection and audit evidence |

## 7. Architecture Assumptions and Design Boundaries

The following points apply to this proposed design:

- Existing Microsoft 365 E5 licensing will be assessed when selecting Microsoft security features.
- Additional Azure services and licensing requirements must be reviewed before deployment.
- Security configurations will be tested in a controlled environment before production rollout.
- Network security requirements will be confirmed through further technical assessment.
- Implementation priorities must remain within the approved AUD $250,000 cybersecurity improvement budget.
- Proposed controls are design recommendations and are not considered implemented until configuration and validation are completed.
- The architecture is designed for the fictional FinRetail Global case study. Practical labs are separate authorised training exercises and do not demonstrate production deployment.

## 8. Related Architecture Documents

The following documents provide further technical detail for individual security areas:

- Identity and Email Security Architecture
- Endpoint Security Architecture
- Cloud and Network Security Architecture
- Data Protection Architecture
- Backup and Disaster Recovery Architecture

Together, these documents provide the detailed designs supporting the enterprise security architecture.

## 9. Conclusion

The proposed enterprise security architecture provides a layered approach to protecting FinRetail Global's IT environment.

It connects identity, endpoint, email, cloud, network and data protection technologies with centralised security monitoring.

The architecture supports the organisation's Zero Trust objectives, improves threat detection and response, protects sensitive information and provides a foundation for stronger security governance.

Further detailed designs and practical validation activities are documented in the relevant architecture and implementation sections.

**Project status:** Proposed architecture design. Production deployment has not been completed or claimed.
