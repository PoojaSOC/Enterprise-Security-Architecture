# Threat Hunting

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture  
**Section:** SOC Operations

## 1. Purpose

Threat hunting is the process of proactively searching for suspicious activity that may not have been detected by normal security alerts.

For FinRetail Global, threat hunting helps the SOC team identify possible attacks against employee accounts, endpoints and Azure cloud resources.

## 2. Threat Hunting Objectives

The SOC team should focus on:

- Detecting suspicious user sign-ins and possible account compromise.
- Identifying unusual endpoint activity and potential ransomware behaviour.
- Investigating suspicious access to Azure storage.
- Finding security weaknesses before they lead to incidents.

## 3. Threat Hunting Scenarios

| Scenario | What the SOC analyst investigates | Relevant tools |
|---|---|---|
| Suspicious account activity | Unusual sign-ins, unfamiliar locations and repeated failed attempts | Entra ID, Sentinel |
| Possible ransomware | Suspicious processes, file activity and endpoint alerts | Defender for Endpoint, Defender XDR |
| Unusual cloud activity | Unexpected storage access and configuration changes | Defender for Cloud, Azure Monitor, Sentinel |

## 4. Threat Hunting Process

The following diagram shows the proposed threat hunting process for FinRetail Global.

```mermaid
flowchart TD
    A["Select Hunting Objective"] --> B["Collect Security Data"]
    B --> C["Develop Hunting Hypothesis"]
    C --> D["Investigate Activity"]
    D --> E{"Suspicious Activity Found?"}

    E -->|Yes| F["Analyse Findings"]
    E -->|No| G["Document Results"]

    F --> H["Create or Escalate Security Incident"]
    H --> I["Support Incident Response"]
    I --> J["Document Findings"]

    G --> K["Improve Detection Rules"]
    J --> K
    K --> L["Review and Repeat Hunt"]

    classDef planning fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px
    classDef investigation fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:2px
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px
    classDef alert fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:2px
    classDef review fill:#D1FAE5,stroke:#059669,color:#064E3B,stroke-width:2px

    class A,B,C planning
    class D,F investigation
    class E decision
    class H,I alert
    class G,J,K,L review
```

## 5. Example Threat Hunting Investigation

**Scenario:** Possible suspicious Microsoft 365 account activity.

**Objective:** Identify repeated failed sign-in attempts that may indicate an account compromise attempt.

**Investigation steps:**

1. Open Microsoft Sentinel.
2. Review available sign-in logs.
3. Search for repeated failed sign-in attempts.
4. Identify the affected user and source IP address.
5. Check whether successful sign-ins followed the failed attempts.
6. Investigate any unusual activity and escalate suspicious findings.

### Example KQL Query

The following query searches Microsoft Entra sign-in logs for failed sign-in attempts
