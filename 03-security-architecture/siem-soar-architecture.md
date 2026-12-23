# FinRetail Global – SIEM and SOAR Architecture

## 1. Introduction

FinRetail Global needs better security monitoring to identify cyber threats and respond to security incidents quickly.

The case study identifies that the organisation currently has basic log collection but does not have a centralised SIEM or SOAR solution. It also has no formal threat hunting process.

The purpose of this document is to propose a SIEM and SOAR architecture using Microsoft Sentinel and Microsoft security solutions.

## 2. Current Security Monitoring Challenges

The case study identifies the following weaknesses:

- Basic security log collection.
- No centralised SIEM solution.
- No SOAR capability.
- No formal threat hunting process.
- Limited visibility of security events across the organisation.
- Previous phishing and ransomware incidents demonstrate the need for better detection and response.

These gaps can make it difficult for the security team to identify suspicious activity and investigate incidents quickly.

## 3. Proposed SIEM Architecture

### 3.1 What is SIEM?

SIEM stands for Security Information and Event Management.

A SIEM solution collects and analyses security logs from different systems in one central location.

It helps security teams identify suspicious activity, investigate threats and respond to security incidents.

**Proposed technology: Microsoft Sentinel.**

Microsoft Sentinel will help FinRetail Global:

- Collect security logs from connected systems.
- Analyse security events.
- Detect suspicious activities.
- Generate security alerts.
- Investigate incidents.
- Support threat hunting.

### 3.2 Log Collection and Data Connectors

A data connector connects a system or service to Microsoft Sentinel so that its security logs can be collected.

Proposed log sources include:

- Microsoft Entra ID sign-in logs.
- Microsoft 365 and Exchange Online activity.
- Microsoft Defender for Endpoint alerts.
- Microsoft Defender XDR incidents.
- Azure activity logs.
- Microsoft Defender for Cloud alerts.
- Firewall and network security logs.

The required connectors, permissions and licensing should be reviewed before implementation.

### 3.3 Security Analytics and Detection Rules

Microsoft Sentinel analytics rules can analyse collected data and identify suspicious activities.

Proposed detection scenarios include:

- Multiple failed sign-in attempts.
- Suspicious sign-ins.
- Unusual administrator activity.
- Suspicious mailbox forwarding rules.
- Malware and ransomware alerts.
- Unusual access to Azure resources.

Kusto Query Language (KQL) can be used to search and analyse security data.

**Example KQL query to identify failed sign-in attempts:**

```kql
SigninLogs
| where ResultType != "0"
| summarize FailedAttempts = count() by UserPrincipalName
| order by FailedAttempts desc
```

This query searches sign-in logs, counts unsuccessful sign-in attempts for each user and displays users with the highest number of failures.

The query requires the relevant sign-in data to be connected and available in Sentinel.

## 4. Proposed SOAR Architecture

### 4.1 What is SOAR?

SOAR stands for Security Orchestration, Automation and Response.

SOAR helps security teams automate repetitive incident response tasks.

It can reduce manual work and help the SOC respond to security incidents more consistently.

### 4.2 Microsoft Sentinel Automation

Microsoft Sentinel can use automation rules and playbooks to support incident response.

Playbooks can use Azure Logic Apps to perform approved response actions.

Proposed automation activities include:

- Notify the security team when a high-priority incident occurs.
- Create incident notifications.
- Assign incidents to the appropriate analyst.
- Collect additional investigation information.
- Support approved account or endpoint containment actions.

Sensitive response actions should require appropriate approval and testing.

## 5. Proposed SIEM and SOAR Architecture Diagram

The following diagram shows how security logs are collected, analysed and used for incident response.

````mermaid
```mermaid
    flowchart TD
    A[Microsoft Entra ID] --> E[Log Collection]
    B[Microsoft Defender XDR] --> E
    C[Azure Resources] --> E
    D[Microsoft 365] --> E
    F[Firewall and Network Logs] --> E

    E --> G[Microsoft Sentinel]

    G --> H[Analytics Rules and KQL]
    H --> I[Security Alerts]
    I --> J[Incident Investigation]

    J --> K[SOC Analyst]

    K --> L[Automation Rules]
    L --> M[SOAR Playbooks]
    M --> N[Approved Response Actions]

    N --> O[Incident Resolution and Reporting]
```
````

## 6. SOC Monitoring and Incident Response

The SOC team should use Microsoft Sentinel and Defender XDR to monitor and investigate security incidents.

Proposed monitoring activities include:

- Reviewing security alerts.
- Investigating suspicious sign-ins.
- Analysing malware and ransomware alerts.
- Monitoring unusual mailbox activity.
- Reviewing Azure security events.
- Identifying repeated security incidents.
- Documenting investigation findings.

### Example: Phishing Incident Response

If an employee account is compromised through phishing, the proposed response process is:

1. Detect suspicious sign-in activity.
2. Generate a security alert.
3. Investigate the affected account.
4. Disable or restrict the compromised account where appropriate.
5. Reset the password and revoke active sessions.
6. Remove malicious mailbox forwarding rules.
7. Review affected emails and account activity.
8. Document the incident and recovery actions.

## 7. Threat Hunting

Threat hunting involves proactively searching for suspicious activity that may not have generated an alert.

The security team can use KQL in Microsoft Sentinel to investigate patterns such as:

- Repeated failed sign-ins.
- Unusual account activity.
- Suspicious network connections.
- Unexpected administrator activity.
- Unusual access to sensitive information.

Threat hunting should be introduced as a regular SOC activity.

## 8. Expected Security Benefits

The proposed SIEM and SOAR architecture will help FinRetail Global:

- Improve centralised security monitoring.
- Detect suspicious activities earlier.
- Improve visibility across cloud and endpoint environments.
- Reduce manual incident response activities.
- Improve investigation and response processes.
- Support threat hunting.
- Improve security reporting and incident documentation.

## 9. Implementation Considerations

The organisation should introduce the proposed architecture in stages:

1. Review existing security log sources.
2. Assess Microsoft Sentinel licensing and costs.
3. Connect priority data sources.
4. Configure analytics rules and KQL detection queries.
5. Develop incident investigation procedures.
6. Create and test automation rules and playbooks.
7. Define approval requirements for automated response actions.
8. Train SOC analysts.
9. Review detection effectiveness and improve rules regularly.

Implementation should be planned within the AUD $250,000 cybersecurity improvement budget.

## 10. Conclusion

A SIEM and SOAR solution will help FinRetail Global improve security monitoring and incident response.

Microsoft Sentinel can provide centralised log collection, security analytics and threat hunting capabilities, while automation rules and playbooks can help the SOC respond to incidents more efficiently.

This proposed architecture will strengthen the organisation's ability to detect, investigate and respond to cybersecurity threats.
