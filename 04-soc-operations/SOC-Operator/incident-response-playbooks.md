# FinRetail Global – Enterprise Threat Hunting

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture  
**Document:** SOC Operations – Threat Hunting

## 1. Objective

The objective of threat hunting is to proactively search for suspicious activity that may not have generated an existing security alert.

Threat hunting helps the SOC team identify possible security threats, investigate unusual behaviour and improve security monitoring.

Hunting activities are based on business risks, security hypotheses and available security data.

A suspicious result does not automatically mean that a security incident has occurred. The SOC analyst must investigate the evidence before reaching a conclusion.

## 2. Threat Hunting Scenarios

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
- Excludes records without an IP address.
- Counts the different IP addresses used by each user.
- Displays users who signed in from five or more IP addresses.
- Shows the IP addresses for further investigation.

**Investigation steps:**

1. Compare the IP addresses with the user's normal sign-in activity.
2. Review locations, device information and sign-in details.
3. Check whether approved VPN or remote working explains the activity.
4. Investigate unfamiliar or unexplained sign-ins.
5. Escalate suspected account compromise.

**Important:** Multiple IP addresses alone do not prove that an account has been compromised. VPNs, mobile networks and legitimate travel can produce similar activity.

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

**Important:** Office applications can legitimately start other processes in some business situations. The analyst should examine the process command line, device activity and surrounding events before deciding whether the activity is malicious.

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

**Important:** A phishing email being delivered does not prove that the recipient opened it or clicked a link. Additional investigation is required.

## 3. Threat Hunting Methodology

The SOC team should follow a structured process for each threat hunt.

### Threat Hunting Process

1. **Select a security risk:** Choose an area that requires investigation.
2. **Create a hypothesis:** Describe the suspicious activity being investigated.
3. **Identify data sources:** Find the relevant security logs and tables.
4. **Run a KQL query:** Search for unusual activity.
5. **Investigate results:** Review suspicious events and gather evidence.
6. **Record findings:** Document what was discovered.
7. **Escalate where necessary:** Follow the incident response process if a possible security incident is identified.
8. **Improve detection:** Update detection rules or recommend additional security controls.

## 4. Hunt Documentation Template

Every investigation should be recorded so the SOC team can review what was checked and what was discovered.

| **Field** | **Investigation Record** |
|---|---|
| Hunt ID | Assign a unique reference |
| Date | Date of investigation |
| Analyst | Analyst name |
| Hypothesis | What suspicious activity are we looking for? |
| Data Source | Sentinel or Defender XDR |
| Query | KQL query used |
| Findings | Results of the investigation |
| False Positives | Legitimate activity identified |
| Conclusion | Investigation outcome |
| Recommended Action | Further action or escalation required |
| Evidence | Relevant screenshots, event details or investigation records |

### Possible Hunt Outcomes

- **Suspicious activity identified:** Further investigation or incident escalation is required.
- **False positive:** Activity was investigated and found to have a legitimate explanation.
- **No findings:** No matching suspicious activity was identified during the hunt.

## 5. Proposed Hunting Schedule

The following is a proposed schedule for FinRetail Global's SOC team.

| **Hunting Activity** | **Frequency** |
|---|---|
| Identity and authentication threats | Weekly |
| Endpoint and suspicious process activity | Weekly |
| Phishing and email threats | Weekly |
| Cloud configuration risks | Weekly |
| Emerging threat indicators | As required |

The schedule can be adjusted based on security risks, available resources and new threat information.

## 6. Security Tools

| **Tool** | **Purpose** |
|---|---|
| Microsoft Sentinel | Search and analyse security logs using KQL |
| Microsoft Defender XDR | Investigate security incidents across supported Microsoft services |
| Microsoft Defender for Endpoint | Review endpoint activity and suspicious processes |
| Microsoft Entra ID | Investigate user sign-ins and identity activity |
| Microsoft Defender for Cloud | Review cloud security risks and recommendations |

**Note:** Sentinel and Defender XDR use different investigation environments and data tables. The required data sources, permissions and licensing must be available before running the queries.

## 7. Findings and Reporting

After each hunt, the SOC analyst should:

- Record the investigation results.
- Identify suspicious activity and possible false positives.
- Preserve relevant evidence.
- Escalate suspected security incidents.
- Recommend improvements to security monitoring.
- Update detection rules when necessary.

Hunt findings should also be reviewed to identify repeated patterns and areas where additional security controls may be required.

## 8. Implementation Status

The hunting queries and investigation scenarios in this document represent proposed threat-hunting activities.

Actual findings, evidence and confirmed incidents will only be recorded after authorised testing in the lab environment.

Queries must be checked against the available tables, fields and permissions before being used.

The Sentinel `SigninLogs` table and Defender XDR Advanced Hunting tables must be available in their respective environments.

The proposed hunting schedule is a recommendation and does not represent an established production SOC process.

## 9. Conclusion

Threat hunting helps FinRetail Global identify suspicious activity that may not be detected by existing security alerts.

By regularly investigating identity, endpoint, email and cloud activity, the SOC team can improve threat detection, reduce security risks and strengthen incident response.

**Project status:** Proposed SOC threat-hunting procedures and investigation queries. Production threat-hunting activities have not been claimed.

## References

- [Microsoft Sentinel documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Microsoft Defender XDR Advanced Hunting](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-overview)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
