# FinRetail Global – Cloud and Network Security Architecture

## 1. Introduction

Cloud and network security are important for protecting FinRetail Global's business applications, customer information and internal systems.

The organisation uses Microsoft Azure for its customer portal, mobile banking API, HR system, Azure SQL Database and Azure Storage.

This document proposes security controls to protect cloud resources, secure network connections and prevent unauthorised access.

## 2. Current Cloud and Network Security Challenges

The case study identifies the following weaknesses:

- Existing Azure Security Center Basic capabilities.
- No formal Cloud Security Posture Management (CSPM).
- No cloud workload protection.
- No formal cloud governance framework.
- An Azure Storage Account was publicly accessible for 12 days.
- Approximately 120,000 records were exposed, including customer records, financial reports and internal documents.

These weaknesses highlight the need for stronger cloud configuration management, access restrictions and continuous monitoring.

## 3. Proposed Cloud Security Controls

### 3.1 Microsoft Defender for Cloud

Microsoft Defender for Cloud is proposed to improve the security of Azure resources.

It can help the organisation:

- Identify cloud security weaknesses.
- Assess Azure resource configurations.
- Provide security recommendations.
- Detect threats affecting supported workloads.
- Improve cloud security visibility.

### 3.2 Cloud Security Posture Management (CSPM)

CSPM helps identify and manage security risks caused by incorrect cloud configurations.

Proposed controls include:

- Review Azure security recommendations.
- Identify publicly accessible storage resources.
- Monitor insecure configurations.
- Apply Azure Policy.
- Regularly review cloud security posture.

### 3.3 Azure Storage Security

Azure Storage must be protected because it can contain sensitive customer and business information.

Proposed controls include:

- Disable unnecessary anonymous public access.
- Apply Role-Based Access Control (RBAC).
- Use Microsoft Entra ID authentication where supported.
- Enable encryption for stored data.
- Use private endpoints where appropriate.
- Monitor storage access and configuration changes.
- Regularly review storage permissions.

### 3.4 Cloud Workload Protection

Cloud workloads such as virtual machines, databases and applications should be protected against security threats.

Proposed controls include:

- Appropriate Microsoft Defender for Cloud workload protection plans.
- Regular security updates and patching.
- Secure configuration of cloud resources.
- Monitoring suspicious workload activity.
- Restricting unnecessary network access.

Required licensing and Defender for Cloud capabilities must be confirmed before implementation.

## 4. Proposed Network Security Controls

### 4.1 Azure Firewall

Azure Firewall is proposed to help control network traffic between Azure resources and external networks.

It can help:

- Filter incoming and outgoing traffic.
- Apply network and application rules.
- Restrict unauthorised connections.
- Monitor network traffic.

### 4.2 Network Segmentation

Network segmentation separates systems into different network areas according to their business purpose and security requirements.

Proposed network segments include:

- Customer-facing applications.
- Internal business applications.
- Database and storage resources.
- Management and administrative systems.

This helps limit unnecessary communication between systems and reduce the potential impact of a security incident.

### 4.3 Secure Remote Access

Employees working outside the office require secure remote access.

Proposed controls include:

- Enforce MFA.
- Implement Conditional Access.
- Use approved VPN or secure remote access solutions where required.
- Apply device compliance checks.
- Restrict administrative access.
- Monitor remote sign-in activity.

## 5. Proposed Cloud and Network Security Architecture

The following diagram shows how the proposed cloud and network security controls work together.

```mermaid
flowchart TD
    A["Employees and Remote Users"]
    B["Customer Applications and APIs"]

    A --> C["Microsoft Entra ID"]
    B --> D["Azure Network Security"]

    C --> E["MFA and Conditional Access"]
    E --> D

    D --> F["Azure Firewall"]
    F --> G["Network Segmentation"]

    G --> H["Business Applications"]
    G --> I["Azure SQL Database"]
    G --> J["Azure Storage"]

    K["Microsoft Defender for Cloud"] --> L["CSPM and Workload Protection"]
    L --> H
    L --> I
    L --> J

    M["Azure Policy"] --> N["Configuration Governance"]
    N --> H
    N --> I
    N --> J

    H --> O["Microsoft Sentinel"]
    I --> O
    J --> O
    F --> O
    K --> O

    classDef identity fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef network fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef cloud fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef monitoring fill:#fef3c7,stroke:#d97706,color:#78350f

    class A,B,C,E identity
    class D,F,G network
    class H,I,J,K,L,M,N cloud
    class O monitoring
```

## 6. Monitoring and Security Management

Cloud and network security events should be monitored centrally.

Proposed monitoring activities include:

- Detecting changes to Azure resource configurations.
- Monitoring public access settings on storage accounts.
- Reviewing unusual network traffic.
- Monitoring administrator activity.
- Investigating suspicious access to cloud resources.
- Reviewing Defender for Cloud security recommendations.

Microsoft Sentinel can collect and analyse supported security logs from Azure and other connected services.

## 7. Expected Security Benefits

The proposed architecture will help FinRetail Global:

- Reduce the risk of public cloud data exposure.
- Improve visibility of Azure security weaknesses.
- Protect cloud applications and workloads.
- Restrict unauthorised network access.
- Improve secure remote working.
- Protect customer and financial information.
- Improve detection and investigation of cloud security incidents.

## 8. Implementation Considerations

The organisation should introduce these controls in stages:

1. Review existing Azure resources and configurations.
2. Identify publicly accessible storage accounts.
3. Review access permissions and apply RBAC.
4. Assess Defender for Cloud and CSPM requirements.
5. Design network segmentation.
6. Review Azure Firewall and secure remote access requirements.
7. Enable appropriate monitoring and security alerts.
8. Test security controls before production deployment.

Licensing, network design, implementation costs and operational requirements should be reviewed against the AUD $250,000 cybersecurity improvement budget.

## 9. Conclusion

Cloud and network security are essential for protecting FinRetail Global's applications, infrastructure and sensitive information.

The proposed use of Microsoft Defender for Cloud, CSPM, Azure Firewall, network segmentation and secure storage configurations will help improve the organisation's security posture.

These improvements support the treatment of R-03 (Azure Storage Data Exposure), R-08 (Cloud Workload Compromise), R-11 (Unauthorised Internal Access) and R-12 (Unauthorised Network Access).

These are proposed architecture improvements and have not been deployed in a production environment.
