# FinRetail Global – Cloud and Network Security Architecture

## 1. Introduction

Cloud and network security are important for protecting FinRetail Global's business applications, customer information and internal systems.

The organisation uses Microsoft Azure for its customer portal, mobile banking API, HR system, Azure SQL and Azure Storage.

The purpose of this document is to propose security controls that protect cloud resources, secure network connections and prevent unauthorised access.

## 2. Current Cloud and Network Security Challenges

The case study identifies the following cloud security weaknesses:

- Azure Security Center Basic is currently in use.
- No Cloud Security Posture Management (CSPM) capability is implemented.
- No cloud workload protection is in place.
- No formal cloud governance is established.
- An Azure Storage account was accidentally made publicly accessible for 12 days.
- Approximately 120,000 records were exposed, including customer records, financial reports and internal documents.

These weaknesses highlight the need for stronger cloud configuration management, access restrictions and continuous monitoring.

## 3. Proposed Cloud Security Architecture

### 3.1 Microsoft Defender for Cloud

Microsoft Defender for Cloud is proposed to improve the security of Azure resources.

It can help the organisation:

- Identify cloud security weaknesses.
- Assess the security configuration of Azure resources.
- Provide security recommendations.
- Detect threats affecting supported cloud workloads.
- Improve cloud security visibility.

### 3.2 Cloud Security Posture Management (CSPM)

CSPM helps identify and manage security risks caused by incorrect cloud configurations.

Proposed controls include:

- Review Azure security recommendations.
- Identify publicly accessible storage resources.
- Monitor insecure configurations.
- Apply Azure security policies.
- Regularly review cloud security posture.

**Example:** If an Azure Storage account is accidentally configured for public access, security monitoring and configuration policies can help identify and prevent the exposure.

### 3.3 Azure Storage Security

Azure Storage must be protected because it can contain sensitive customer and business information.

Proposed controls include:

- Disable anonymous public access where it is not required.
- Apply Role-Based Access Control (RBAC).
- Use Microsoft Entra ID authentication where supported.
- Enable encryption for stored data.
- Use private endpoints where appropriate.
- Monitor storage access and configuration changes.
- Regularly review storage permissions.

### 3.4 Cloud Workload Protection

Cloud workloads such as virtual machines, databases and applications should be protected against security threats.

Proposed controls include:

- Microsoft Defender for Cloud workload protection plans.
- Regular security updates and patching.
- Secure configuration of cloud resources.
- Monitoring of suspicious workload activity.
- Restricting unnecessary network access.

The required Defender for Cloud plans and licensing should be reviewed before implementation.

## 4. Proposed Network Security Controls

### 4.1 Azure Firewall

Azure Firewall is proposed to help control network traffic between Azure resources and external networks.

It can help:

- Filter incoming and outgoing traffic.
- Apply network and application rules.
- Restrict unauthorised connections.
- Monitor network traffic.
- Support centralised network security management.

### 4.2 Network Segmentation

Network segmentation separates systems into different network areas according to their business purpose and security requirements.

Proposed network segments include:

- Customer-facing applications.
- Internal business applications.
- Database and storage resources.
- Management and administrative systems.

This helps reduce unnecessary communication between systems and limits the potential impact of a security incident.

### 4.3 Secure Remote Access

FinRetail Global needs secure remote access for employees working outside the office.

Proposed controls include:

- MFA for remote access.
- Conditional Access policies.
- Secure VPN or approved remote access solutions where required.
- Device compliance checks.
- Restricted administrative access.
- Monitoring of remote sign-in activity.

## 5. Proposed Cloud and Network Security Architecture

The following diagram shows the proposed security controls for Azure and the organisation's network.

```mermaid id="7nq2ab"
flowchart TD
    A[Employees and Remote Users] --> B[Microsoft Entra ID]
    B --> C[MFA and Conditional Access]

    C --> D[Secure Network Access]

    D --> E[Azure Firewall]
    E --> F[Network Segmentation]

    F --> G[Customer Portal]
    F --> H[Mobile Banking API]
    F --> I[Internal HR System]

    G --> J[Azure SQL and Storage]
    H --> J
    I --> J

    K[Microsoft Defender for Cloud] --> L[CSPM and Security Recommendations]
    K --> M[Cloud Workload Protection]

    J --> N[Storage Access Monitoring]
    L --> O[Microsoft Sentinel]
    M --> O
    N --> O

    O --> P[Security Monitoring and Incident Response]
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

Microsoft Sentinel can be used to collect and analyse supported security logs from Azure and other connected security services.

## 7. Expected Security Benefits

The proposed cloud and network security controls will help FinRetail Global:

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
5. Design network segmentation based on business needs.
6. Review Azure Firewall and secure remote access requirements.
7. Enable appropriate monitoring and security alerts.
8. Test the controls before production deployment.

Licensing, network design, implementation costs and operational requirements should be reviewed against the AUD $250,000 cybersecurity improvement budget.

## 9. Conclusion

Cloud and network security are essential for protecting FinRetail Global's applications, infrastructure and sensitive information.

By introducing Microsoft Defender for Cloud, CSPM, Azure Firewall, network segmentation and secure storage configurations, the organisation can improve its cloud security posture and reduce the risk of unauthorised access and data exposure.
