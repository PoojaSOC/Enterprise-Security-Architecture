# Incident Response Playbooks

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture  
**Section:** SOC Operations

## 1. Purpose

These incident response playbooks provide the SOC team with clear steps to identify, investigate, contain and recover from common cybersecurity incidents.

The playbooks focus on three incidents relevant to FinRetail Global:

- Phishing and account compromise
- Ransomware infection
- Azure Storage data exposure

## 2. Playbook 1 – Phishing and Account Compromise

**Priority:** High  
**Relevant case study incident:** Finance employee credentials were compromised, allowing attackers to access the mailbox and create malicious forwarding rules.

**Security tools:** Microsoft Entra ID, Microsoft Defender for Office 365, Defender XDR and Microsoft Sentinel.

| Stage | Response action |
|---|---|
| Detection | Review phishing alerts and employee reports. |
| Investigation | Examine suspicious emails, sign-in activity and mailbox forwarding rules. |
| Containment | Block suspicious access, revoke active sessions and secure the affected account. |
| Eradication | Remove malicious inbox rules and emails. Reset credentials. |
| Recovery | Restore approved account access and monitor sign-in activity. |
| Review | Document findings, impact and lessons learned. |

**Expected outcome:** Prevent further unauthorised mailbox access and reduce the risk of another account compromise.

## 3. Playbook 2 – Ransomware Infection

**Priority:** Critical  
**Relevant case study incident:** Ransomware affected 35 employee laptops and one file server, resulting in four days of recovery.

**Security tools:** Microsoft Defender for Endpoint, Defender XDR, Microsoft Sentinel and approved backup services.

| Stage | Response action |
|---|---|
| Detection | Review ransomware alerts and suspicious endpoint activity. |
| Investigation | Identify affected devices, processes and possible spread. |
| Containment | Isolate affected endpoints and restrict suspicious network communication. |
| Eradication | Remove malicious files and address identified security weaknesses. |
| Recovery | Restore systems using verified clean backups. |
| Review | Document the impact, recovery time and security improvements required. |

**Expected outcome:** Limit ransomware spread, restore affected systems safely and reduce future infection risks.

## 4. Playbook 3 – Azure Storage Data Exposure

**Priority:** Critical  
**Relevant case study incident:** Azure Storage was publicly exposed for 12 days, affecting approximately 120,000 records.

**Security tools:** Microsoft Defender for Cloud, Azure Policy, Azure Monitor and Microsoft Sentinel.

| Stage | Response action |
|---|---|
| Detection | Identify alerts or insecure public storage configurations. |
| Investigation | Review storage permissions, configuration changes and access logs. |
| Containment | Restrict unauthorised public access. |
| Eradication | Correct insecure permissions and storage configurations. |
| Recovery | Verify authorised application and business access. |
| Review | Assess potential data exposure and document the findings. |

**Expected outcome:** Prevent unauthorised access to sensitive information and strengthen Azure storage security.

Potential data breaches must be escalated to the Compliance Officer for privacy and regulatory assessment.

## 5. Incident Response Workflow

The following diagram illustrates the proposed response process used across all three playbooks.

```mermaid
flowchart TD
    A["Security Alert Detected"] --> B["SOC Analyst Investigation"]
    B --> C{"Identify Incident"}

    C --> D["Phishing"]
    C --> E["Ransomware"]
    C --> F["Azure Storage Exposure"]

    D --> G["Contain the Threat"]
    E --> G
    F --> G

    G --> H["Eradication"]
    H --> I["Recovery"]
    I --> J["Review and Reporting"]
    J --> K["Lessons Learned"]

    classDef detect fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px
    classDef investigate fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:2px
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px
    classDef incident fill:#FCE7F3,stroke:#DB2777,color:#831843,stroke-width:2px
    classDef contain fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:2px
    classDef recover fill:#D1FAE5,stroke:#059669,color:#064E3B,stroke-width:2px
    classDef review fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px

    class A detect
    class B investigate
    class C decision
    class D,E,F incident
    class G,H contain
    class I recover
    class J,K review
```

## 6. Incident Evidence and Reporting

For each incident, the SOC analyst should record:

- Incident reference number and severity.
- Date and time of detection.
- Affected users, devices or cloud resources.
- Relevant alerts and investigation findings.
- Containment and recovery actions.
- Business impact and final outcome.

Evidence must be securely preserved. Sensitive information must be removed before screenshots or reports are published in the GitHub portfolio.

## 7. Incident Escalation

Incidents must be escalated to the appropriate team depending on their type and business impact.

| Incident Type | Escalation |
|---|---|
| Phishing and account compromise | Identity Administrator and Security Manager |
| Ransomware | Security Manager and Infrastructure Team |
| Azure storage exposure | Cloud Engineer and Compliance Officer |
| Potential customer data breach | Compliance Officer and Management |
| Critical business disruption | Executive Management |

The SOC analyst must record the escalation details and keep the relevant teams informed.

## 8. Proposed SOAR Automation

Microsoft Sentinel and Logic Apps could support the following response activities:

| Incident | Proposed Automation |
|---|---|
| Phishing | Notify the SOC analyst and enrich the incident with affected user details. |
| Ransomware | Retrieve affected device information and notify the Security Manager. |
| Azure storage exposure | Identify the affected storage resource and notify its owner. |

High-impact containment and remediation actions must receive appropriate approval before execution.

## 9. Automation and Approval

Microsoft Sentinel and Defender XDR can support incident investigation and response automation.

Examples include:

- Enriching incidents with user and device information.
- Notifying the SOC team about high-priority alerts.
- Creating investigation tasks.
- Supporting approved containment actions.

High-impact actions, such as isolating critical production systems or disabling important accounts, must follow authorised approval procedures.

## 10. Implementation Status

These playbooks represent proposed incident response procedures for FinRetail Global.

Actual tool configuration, automation and response testing will be documented separately when completed.

**Conclusion:** These playbooks provide the SOC team with a consistent approach to handling phishing, ransomware and cloud data exposure incidents while supporting business recovery and security improvement.
