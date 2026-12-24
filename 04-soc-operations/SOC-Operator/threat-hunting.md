# FinRetail Global – Enterprise Threat Hunting

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture  
**Section:** SOC Operations  
**Document:** Threat Hunting

## 1. Purpose

Threat hunting is the process of proactively searching for suspicious activity that may not have been detected by normal security alerts.

It helps the SOC team identify possible attacks, investigate unusual behaviour and improve security monitoring.

For FinRetail Global, threat hunting will focus on:

- Employee accounts and authentication activity.
- Endpoint activity and possible ransomware behaviour.
- Phishing emails and suspicious messages.
- Azure cloud resources and unusual storage activity.

Threat hunting activities should be based on business risks, investigation hypotheses and available security data.

## 2. Threat Hunting Objectives

The main objectives are to:

- Detect suspicious user sign-ins and possible account compromise.
- Identify unusual endpoint activity and potential ransomware behaviour.
- Investigate phishing emails and possible malicious activity.
- Identify unusual access to Azure storage and cloud resources.
- Find security weaknesses before they lead to incidents.
- Improve security detection rules based on investigation findings.

## 3. Threat Hunting Scenarios

The following scenarios are proposed for FinRetail Global.

| **Scenario** | **What the SOC analyst investigates** | **Relevant tools** |
|---|---|---|
| Suspicious account activity | Unusual sign-ins, unfamiliar IP addresses and repeated failed attempts | Entra ID, Sentinel |
| Possible ransomware or malicious processes | Suspicious processes and unusual endpoint activity | Defender for Endpoint, Defender XDR |
| Phishing emails | Suspicious emails delivered to employee mailboxes | Defender for Office 365, Defender XDR |
| Unusual cloud activity | Unexpected Azure storage access and configuration changes | Defender for Cloud, Azure Monitor, Sentinel |

## 4. Threat Hunting Process

The SOC team should follow a structured process for each threat hunt.

### Threat Hunting Workflow

```mermaid
flowchart TD
    A["Select Hunting Objective"] --> B["Develop Hunting Hypothesis"]
    B --> C["Identify and Collect Security Data"]
    C --> D["Run KQL Queries"]
    D --> E["Investigate Results"]
    E --> F{"Suspicious Activity Found?"}

    F -->|Yes| G["Analyse Evidence"]
    G --> H["Escalate Possible Security Incident"]
    H --> I["Follow Incident Response Procedures"]

    F -->|No| J["Document Hunt Results"]

    I --> J
    J --> K["Improve Detection Rules"]
    K --> L["Review and Repeat Hunt"]
```

### Simple Explanation

1. Select the security risk to investigate.
2. Create a hypothesis about possible suspicious activity.
3. Identify the relevant security logs.
4. Run a KQL query to search for unusual activity.
5. Investigate any suspicious results.
6. Escalate possible security incidents.
7. Record the findings and improve security monitoring.

## 5. Example Threat Hunting Investigations

The following examples demonstrate how a SOC analyst can use KQL to investigate suspicious activity.

### Hunt 01 – Unusual Authentication Activity

**Platform:** Microsoft Sentinel  
**Data source:** `SigninLogs`

**Hypothesis:** A compromised user account may be used to sign in from several unfamiliar IP addresses.

**KQL Query:**

```kql
SigninLogs
| where TimeGenerated >= ago(7d)
| where ResultType == "0"
| where isnotempty(IPAddress)
| summarize
    UniqueIPs = dcount(IPAddress),
    IPAddresses = make_set(IPAddress, 100),
    SuccessfulSignIns = count()
    by UserPrincipalName
| where UniqueIPs >= 5
| order by UniqueIPs desc
```

**What this query does:**

- Checks successful sign-ins from the last seven days.
- Counts the different IP addresses used by each user.
- Displays users who signed in from five or more IP addresses.
- Shows the IP addresses for further investigation.

**Investigation steps:**

1. Compare the IP addresses with the user's normal sign-in activity.
2. Review locations and device information.
3. Check whether approved VPN or remote working explains the activity.
4. Investigate unfamiliar or unexplained sign-ins.
5. Escalate suspected account compromise.

**Important:** Multiple IP addresses alone do not prove that an account has been compromised.

### Hunt 02 – Suspicious Office Process Activity

**Platform:** Microsoft Defender XDR Advanced Hunting  
**Data source:** `DeviceProcessEvents`

**Hypothesis:** A malicious Office document may cause Word, Excel or PowerPoint to launch unusual command interpreters.

**MITRE ATT&CK:** T1059 – Command and Scripting Interpreter

**KQL Query:**

```kql
DeviceProcessEvents
| where Timestamp >= ago(7d)
| where InitiatingProcessFileName in~ (
    "winword.exe",
    "excel.exe",
    "powerpnt.exe"
)
| where FileName in~ (
    "powershell.exe",
    "pwsh.exe",
    "cmd.exe",
    "wscript.exe",
    "cscript.exe"
)
| project
    Timestamp,
    DeviceName,
    AccountName,
    InitiatingProcessFileName,
    FileName,
    ProcessCommandLine
| order by Timestamp desc
```

**What this query does:**

- Checks endpoint process activity from the last seven days.
- Looks for Word, Excel or PowerPoint starting command interpreters.
- Displays the device, user and process command line.
- Helps identify potentially suspicious activity.

**Investigation steps:**

1. Review the parent and child process relationship.
2. Examine the process command line.
3. Check the device timeline and related security alerts.
4. Identify whether the activity has a legitimate business purpose.
5. Escalate suspicious activity for further investigation.

**Important:** This activity can also occur for legitimate business reasons. The analyst must investigate before deciding whether it is malicious.

### Hunt 03 – Phishing Emails Delivered to Users

**Platform:** Microsoft Defender XDR Advanced Hunting  
**Data source:** `EmailEvents`

**Hypothesis:** Some phishing emails may have reached employee mailboxes and require investigation.

**MITRE ATT&CK:** T1566 – Phishing

**KQL Query:**

```kql
EmailEvents
| where Timestamp >= ago(7d)
| where ThreatTypes contains "Phish"
| where DeliveryAction =~ "Delivered"
| project
    Timestamp,
    NetworkMessageId,
    SenderFromAddress,
    RecipientEmailAddress,
    Subject,
    ThreatTypes,
    DeliveryAction
| order by Timestamp desc
```

**What this query does:**

- Checks email activity from the last seven days.
- Looks for messages identified as phishing.
- Filters for messages recorded as delivered.
- Displays sender, recipient, subject and delivery information.

**Investigation steps:**

1. Identify employees who received the phishing emails.
2. Review suspicious links and attachments.
3. Investigate whether users clicked any malicious links.
4. Review subsequent account sign-in activity.
5. Check whether the email was removed or remediated.
6. Escalate suspected account compromise.

**Important:** A delivered phishing email does not prove that the recipient opened it or clicked a link.

### Hunt 04 – Unusual Azure Storage Activity

**Platform:** Microsoft Sentinel and Microsoft Defender for Cloud  
**Potential data sources:** Azure Activity Logs and available Azure Storage diagnostic logs.

**Hypothesis:** An unexpected change to Azure storage permissions or unusual access activity may indicate accidental data exposure or unauthorised access.

**Investigation steps:**

1. Review Azure Activity Logs for changes to storage account settings.
2. Look for unexpected changes to public network access or anonymous access settings.
3. Review available storage diagnostic logs for unusual access patterns.
4. Identify the account responsible for configuration changes.
5. Check whether the activity was authorised.
6. Escalate suspected data exposure or unauthorised access.

**Important:** Azure Activity Logs and storage diagnostic logs provide different information. Activity Logs help investigate management and configuration changes, while storage diagnostic logs can provide information about data access when the relevant logging is enabled.

The required logging and data connections must be configured before this investigation can be performed.

## 6. Threat Hunting Tools

| **Tool** | **Purpose** |
|---|---|
| Microsoft Sentinel | Search and analyse security logs using KQL |
| Microsoft Defender XDR | Investigate security incidents across supported Microsoft services |
| Microsoft Defender for Endpoint | Investigate suspicious endpoint activity |
| Microsoft Entra ID | Review user sign-ins and identity activity |
| Microsoft Defender for Office 365 | Investigate phishing and malicious email activity |
| Microsoft Defender for Cloud | Identify cloud security risks and recommendations |
| Azure Monitor | Collect and review supported Azure monitoring data |

**Note:** Sentinel and Defender XDR use different investigation environments and data tables. The relevant data sources, permissions and licensing must be available before running the queries.

## 7. Threat Hunting Documentation

Every hunt should be recorded so the SOC team can review what was investigated and what was discovered.

The investigation record should include:

| **Field** | **Information to Record** |
|---|---|
| Hunt ID | Unique investigation reference |
| Date | Date of investigation |
| Analyst | Analyst name |
| Objective | What the hunt is investigating |
| Hypothesis | What suspicious activity is expected |
| Data Source | Sentinel or Defender XDR |
| Query | KQL query used, if applicable |
| Findings | Results of the investigation |
| False Positives | Legitimate activity identified |
| Conclusion | Investigation outcome |
| Recommended Action | Further action or escalation required |
| Evidence | Relevant screenshots or investigation records |

### Possible Hunt Outcomes

- **Suspicious activity identified:** Further investigation or incident escalation is required.
- **False positive:** The activity was investigated and found to have a legitimate explanation.
- **No findings:** No matching suspicious activity was identified during the hunt.

## 8. Proposed Threat Hunting Schedule

The following is a proposed schedule for FinRetail Global's SOC team.

| **Hunting Activity** | **Frequency** |
|---|---|
| Identity and authentication threats | Weekly |
| Endpoint and suspicious process activity | Weekly |
| Phishing and email threats | Weekly |
| Cloud configuration and storage risks | Weekly |
| Emerging threat indicators | As required |

The schedule can be adjusted based on security risks, available resources and new threat information.

## 9. Findings and Reporting

After each hunt, the SOC analyst should:

- Record the investigation results.
- Identify suspicious activity and possible false positives.
- Preserve relevant evidence.
- Escalate suspected security incidents.
- Recommend improvements to security monitoring.
- Update detection rules when necessary.

Hunt findings should also be reviewed to identify repeated patterns and areas where additional security controls may be required.

## 10. Implementation Status

This document describes a proposed threat hunting approach for FinRetail Global.

The KQL queries and investigation scenarios are examples for authorised testing.

Actual hunting activities, findings and evidence should be recorded separately after testing in the lab environment.

Queries must be checked against the available tables, fields and permissions before being used.

The proposed hunting schedule does not represent an established production SOC process.

## 11. Conclusion

Threat hunting helps FinRetail Global identify suspicious activity that may not be detected by existing security alerts.

By regularly investigating identity, endpoint, email and cloud activity, the SOC team can improve threat detection, reduce security risks and strengthen incident response.

**Project status:** Proposed SOC threat-hunting procedures and investigation examples. Production threat-hunting activities have not been claimed.

## References

- [Microsoft Sentinel documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Microsoft Defender XDR Advanced Hunting](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-overview)
- [Microsoft Entra sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
