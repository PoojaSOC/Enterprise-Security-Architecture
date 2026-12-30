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

The following diagram shows how identity, network security, Azure resources, cloud protection and centralised monitoring work together.

```mermaid
flowchart TD
    A["Employees and Remote Users"]
    B["Customer Applications and APIs"]

    A --> C["Microsoft Entra ID"]
    C --> E["MFA and Conditional Access"]
    E --> D["Azure Network Security"]

    B --> D
    D --> F["Azure Firewall"]
    F --> G["Network Segmentation"]

    G --> H["Business Applications"]
    G --> I["Azure SQL Database"]
    G --> J["Azure Storage"]

    K["Microsoft Defender for Cloud"]
    K --> L["CSPM and Workload Protection"]
    L -.-> H
    L -.-> I
    L -.-> J

    M["Azure Policy"]
    M --> N["Configuration Governance"]
    N -.-> H
    N -.-> I
    N -.-> J

    H --> P["Azure Diagnostic and Activity Logs"]
    I --> P
    J --> P
    F --> P
    K --> P

    P --> Q["Azure Monitoring Integrations"]
    Q --> O["Microsoft Sentinel"]

    classDef identity fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef network fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef cloud fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef monitoring fill:#fef3c7,stroke:#d97706,color:#78350f

    class A,B,C,E identity
    class D,F,G network
    class H,I,J,K,L,M,N cloud
    class P,Q,O monitoring
```


## 6. Cloud Security Monitoring

Cloud security monitoring supports the detection and investigation of suspicious activity involving Azure resources.

As part of the practical project, Microsoft Sentinel was configured and connected to Azure Activity data.

KQL queries were used to analyse Azure Storage account activity, including successful configuration changes. A detection query was developed and tested for successful storage account write operations.

These activities demonstrate practical cloud activity monitoring and detection in the lab environment.

Further enterprise monitoring should cover relevant Azure resources, network activity and supported Defender for Cloud security alerts.

## 7. Practical Validation and Evidence

The following cloud security activities were completed in the practical lab:

- Configured Microsoft Sentinel and its Log Analytics workspace.
- Connected the Azure Activity data connector.
- Analysed Azure Storage account activity using KQL.
- Tested detection logic for successful Azure Storage account configuration changes.
- Enabled and reviewed storage diagnostic logs.
- Validated Blob access through the lab environment.

The practical results demonstrate selected monitoring and storage security capabilities. They do not establish that the complete proposed cloud and network architecture has been deployed in FinRetail Global's production environment.

Supporting screenshots and technical details are maintained in the relevant practical implementation documentation.

## 8. Implementation Considerations

The proposed architecture requires consideration of:

- Azure resource configurations and existing access permissions.
- Defender for Cloud capabilities and licensing.
- Storage access restrictions and private connectivity requirements.
- Network segmentation and firewall design.
- Secure remote access requirements.
- Integration with centralised security monitoring.

Implementation should be assessed against the available AUD 250,000 cybersecurity improvement budget, technical dependencies and operational requirements.

## 9. Conclusion

This cloud and network security architecture explains how FinRetail Global can better protect its Azure resources, applications, storage and network connections.

It covers cloud security monitoring, access restrictions, configuration governance, network protection and secure remote access.

The architecture supports the treatment of R-03 (Azure Storage Data Exposure), R-08 (Cloud Workload Compromise) and R-12 (Unauthorised Network Access).

Practical Azure Storage and Microsoft Sentinel activities have also been completed in a separate lab environment to demonstrate selected cloud monitoring and detection capabilities.

The remaining architecture recommendations require organisational approval and validation before production implementation.
