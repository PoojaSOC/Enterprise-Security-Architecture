# FinRetail Global – Incident Response Playbooks

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture  
**Section:** SOC Operations  
**Document:** Incident Response Playbooks

## 1. Purpose

The purpose of this document is to provide step-by-step incident response procedures for the Security Operations Centre (SOC) team at FinRetail Global.

An incident response playbook explains what security analysts should do when a cybersecurity incident is detected.

These procedures help the SOC team investigate security alerts, contain threats, reduce business impact and support recovery.

The playbooks are based on the security incidents and risks identified in the FinRetail Global case study.

## 2. Incident Response Objectives

The main objectives are to:

- Detect and investigate security incidents.
- Identify affected users, devices and systems.
- Contain threats to prevent further damage.
- Remove malicious activity where possible.
- Support safe recovery of affected systems.
- Preserve evidence for investigation.
- Document lessons learned and improve security controls.

## 3. Incident Response Process

The SOC team should follow a structured incident response process.

### Incident Response Workflow

```mermaid
flowchart TD
    A["Security Alert or Incident Report"] --> B["Initial Triage"]
    B --> C["Investigate and Validate"]
    C --> D{"Confirmed Security Incident?"}
    D -->|No| E["Document and Close Alert"]
    D -->|Yes| F["Classify and Prioritise"]
    F --> G["Contain the Threat"]
    G --> H["Remove Malicious Activity"]
    H --> I["Recover Affected Systems"]
    I --> J["Monitor for Further Activity"]
    J --> K["Document and Review Lessons Learned"]
```

### Simple Explanation

1. **Detection:** A security alert or incident report is received.
2. **Triage:** The analyst checks whether the alert requires investigation.
3. **Investigation:** The analyst identifies what happened and which systems are affected.
4. **Classification:** The incident is assigned an appropriate severity.
5. **Containment:** Actions are taken to prevent further damage.
6. **Eradication:** Malicious activity is removed.
7. **Recovery:** Affected systems and services are safely restored.
8. **Monitoring and lessons learned:** Monitor affected systems for further suspicious activity, document the incident and identify security improvements.

## 4. Incident Severity Classification

The SOC team should classify incidents based on their potential business impact, affected systems and urgency.

| **Severity** | **Description** | **Example** |
|---|---|---|
| Critical | Major business disruption or serious compromise of sensitive systems or information | Widespread ransomware or major customer data exposure |
| High | Confirmed compromise affecting important accounts, devices or systems | Compromised finance account |
| Medium | Suspicious activity requiring investigation, with limited confirmed impact | Unusual sign-in activity |
| Low | Minor security event with no confirmed compromise | Isolated unsuccessful login attempts |

The SOC analyst should escalate incidents according to the organisation's approved incident management and escalation procedures.

## 5. Incident Response Playbooks

### Playbook 01 – Phishing Email

**Scenario:** An employee receives a suspicious email that may contain a malicious link or attachment.

**Relevant tools:**
- Microsoft Defender for Office 365.
- Microsoft Defender XDR.
- Microsoft Sentinel.
- Microsoft Entra ID.

**Response steps:**

1. Review the phishing alert or employee report.
2. Identify the sender, recipient, subject and suspicious email content.
3. Check whether other employees received the same email.
4. Investigate whether the recipient clicked a link or opened an attachment.
5. Check for related suspicious sign-in activity.
6. Remove or quarantine malicious emails where appropriate and authorised.
7. Escalate if an account or device may have been compromised.
8. Record the investigation findings.

**Expected outcome:** Malicious emails are investigated and contained, and any affected users or devices are identified.

### Playbook 02 – Compromised User Account

**Scenario:** A user's account may have been compromised through phishing, stolen credentials or suspicious sign-in activity.

**Relevant tools:**
- Microsoft Entra ID.
- Microsoft Defender XDR.
- Microsoft Sentinel.
- Microsoft 365.

**Response steps:**

1. Review the suspicious sign-in alert.
2. Identify the affected user and source IP address.
3. Review sign-in locations, devices and authentication details.
4. Check for suspicious mailbox forwarding rules and inbox rules.
5. Restrict or disable the affected account where appropriate.
6. Reset the user's password using the approved identity recovery process.
7. Revoke active sessions and tokens where supported.
8. Remove unauthorised mailbox rules and forwarding settings.
9. Review the account's recent activity for further suspicious actions.
10. Document the incident and escalate if additional systems or accounts are affected.

**Expected outcome:** The compromised account is secured, unauthorised access is restricted and suspicious activity is investigated.

### Playbook 03 – Malware or Ransomware Infection

**Scenario:** A company endpoint shows signs of malware infection or ransomware activity.

**Relevant tools:**
- Microsoft Defender for Endpoint.
- Microsoft Defender XDR.
- Microsoft Sentinel.
- Microsoft Intune.

**Response steps:**

1. Review the malware or ransomware alert.
2. Identify the affected device and logged-in user.
3. Investigate related endpoint alerts and suspicious processes.
4. Isolate the affected device using an approved endpoint response action where appropriate.
5. Escalate the incident if multiple devices or servers are affected.
6. Identify potentially affected files, systems and accounts.
7. Preserve relevant investigation evidence, then remove malicious files and activity using approved security procedures.
8. Confirm that the affected endpoint is safe before reconnecting it.
9. Coordinate recovery with the IT and infrastructure teams.
10. Document the investigation and recovery actions.

**Expected outcome:** The affected device is contained, malicious activity is addressed and safe recovery is coordinated.

**Important:** Do not immediately reconnect an infected device to the network. Confirm that it has been investigated and secured first.

### Playbook 04 – Azure Storage Data Exposure

**Scenario:** An Azure Storage Account may have been exposed through incorrect public access settings or unauthorised access.

**Relevant tools:**
- Microsoft Defender for Cloud.
- Azure Activity Logs.
- Azure Monitor.
- Microsoft Sentinel.
- Microsoft Entra ID.

**Response steps:**

1. Review the cloud security alert or reported exposure.
2. Identify the affected Azure Storage Account and resources.
3. Check public access and network access settings.
4. Review recent configuration changes and identify who made them.
5. Investigate available storage access logs for unusual activity.
6. Restrict public access where appropriate and authorised.
7. Review access permissions and remove unnecessary access.
8. Escalate possible customer information exposure to the security and privacy teams.
9. Preserve relevant logs and investigation evidence.
10. Document the incident and recommend improvements to cloud security controls.

**Expected outcome:** Unnecessary exposure is restricted, affected resources are identified and possible data access is investigated.

**Important:** A publicly accessible storage account does not automatically prove that information was downloaded. Actual access must be investigated using available evidence.

## 6. Incident Escalation and Responsibilities

The following responsibilities are proposed for FinRetail Global.

| **Role** | **Responsibility** |
|---|---|
| SOC Analyst | Review alerts, investigate activity and document findings |
| SOC Team Lead | Review investigation findings and coordinate escalation |
| IT Support Team | Assist with affected devices, accounts and system recovery |
| Cloud Administrator | Investigate and remediate Azure security issues |
| Security Manager | Coordinate major incidents and security decisions |
| Privacy or Compliance Team | Assess potential privacy and regulatory reporting requirements |
| Business Management | Approve major business-impacting decisions where required |

Actual role assignments and escalation contacts must be confirmed by management.

## 7. Evidence Collection and Documentation

Every security incident should have an investigation record.

The SOC analyst should document:

| **Field** | **Information to Record** |
|---|---|
| Incident ID | Unique incident reference |
| Detection Date | Date and time the incident was identified |
| Incident Type | Phishing, account compromise, malware or data exposure |
| Severity | Critical, High, Medium or Low |
| Affected Assets | Users, devices, accounts or cloud resources |
| Alert Source | Sentinel, Defender XDR or another source |
| Investigation | Actions performed and findings |
| Containment | Actions taken to limit the incident |
| Recovery | Actions taken to restore services |
| Evidence | Relevant logs, screenshots and investigation records |
| Escalation | Teams or management notified |
| Final Status | Open, Investigating, Contained or Closed |

Evidence should be stored securely and handled according to the organisation's evidence retention and access requirements.

## 8. Lessons Learned and Continuous Improvement

After an incident has been resolved, the SOC team should review what happened and identify improvements.

The review should consider:

- How the incident was detected.
- Whether the response was effective.
- Which security controls failed or were missing.
- Whether additional monitoring is required.
- Whether existing detection rules need improvement.
- Whether staff awareness or security training needs updating.
- Whether incident response procedures need revision.

The findings should be used to improve the organisation's security posture and reduce the likelihood of similar incidents.

## 9. Implementation Status

This document describes proposed incident response procedures for the fictional FinRetail Global case study.

The playbooks are design recommendations and have not been implemented as production procedures.

Actual response actions must be tested in an authorised lab environment and approved before being used in production.

Automated response actions should also be reviewed for permissions, business impact and approval requirements.

## 10. Conclusion

Incident response playbooks help the SOC team respond to cybersecurity incidents in a consistent and organised way.

By following these procedures, FinRetail Global can improve its ability to investigate phishing, compromised accounts, malware and cloud data exposure.

The proposed playbooks provide a foundation for stronger incident management, faster containment and continuous security improvement.

**Project status:** Proposed SOC incident response procedures. Production implementation has not been completed or claimed.
