# FinRetail Global – Compliance Monitoring and Audit

**Organisation:** FinRetail Global Pty Ltd  
**Project:** Enterprise Security Architecture  
**Document:** Compliance Monitoring and Audit

---

## 1. Objective

The purpose of this document is to describe how FinRetail Global will monitor, assess and improve its compliance with applicable privacy, payment security and information security requirements.

The organisation handles approximately 3 million customer records and processes 250,000 transactions every day. Regular monitoring and independent review help confirm that security controls are working as intended and that gaps are identified and addressed.

This document sets out a proposed monitoring approach, audit activities, evidence requirements, reporting responsibilities and corrective action process.

## 2. Compliance Monitoring Objectives

The compliance monitoring programme aims to:

- Check whether required security controls are implemented and operating effectively.
- Identify gaps against applicable legal, regulatory and contractual requirements.
- Protect customer, employee and payment information.
- Monitor access to important systems and sensitive data.
- Track vulnerabilities, security incidents and corrective actions.
- Maintain reliable evidence for internal and external assessments.
- Report significant compliance risks to management.

Monitoring activities should be proportionate to the organisation's risks and the systems involved.

## 3. Compliance Areas to Monitor

FinRetail Global should monitor the following compliance areas.

| Compliance Area | What Should Be Monitored | Example Evidence |
|---|---|---|
| Australian Privacy Act and APPs | Personal information access, handling, retention, disposal and overseas disclosures | Privacy procedures, access logs, data-flow records and disposal records |
| Notifiable Data Breaches Scheme | Breach identification, assessment, decision-making and notification | Incident records, assessment notes and notification records |
| PCI DSS | Security of the cardholder data environment and connected systems | Scope records, access reviews, vulnerability scans and assessment reports |
| ISO/IEC 27001 | Information security risks, policies, controls and continual improvement | Risk register, policies, audit results and Statement of Applicability |
| ASD Essential Eight | Implementation and maturity of the eight mitigation strategies | Configuration reports, patch reports, MFA evidence and backup test results |
| GDPR, where applicable | Personal data processing, security and breach handling | Processing records, privacy assessments and breach records |

The organisation must first confirm the scope and applicability of each requirement. For example, PCI DSS scope depends on the payment environment, and GDPR applies only where its territorial scope requirements are met.

## 4. Monitoring Activities and Responsibilities

Monitoring should be assigned to people with suitable responsibilities and access.

| Monitoring Activity | Proposed Frequency | Responsible Role |
|---|---|---|
| Security alerts and suspicious activity | Continuous monitoring, with daily review | SOC Analysts |
| Critical security incident escalation | Immediately | SOC Analysts and Security Manager |
| Endpoint protection status | Weekly review | Security Engineers |
| Vulnerability and patch status | Monthly, and after significant changes | Security Engineers |
| User and privileged access | Monthly for privileged access; quarterly for broader access | Security Manager and system owners |
| Privacy and data handling controls | Quarterly | Compliance Officer and data owners |
| Supplier security risks | Annually and when supplier risk changes | Relevant business owner and Compliance Officer |
| Compliance evidence and control status | Quarterly | Compliance Officer |
| Security governance reporting | Quarterly | Security Manager and Compliance Officer |

These are proposed operating frequencies. They should be adjusted where a legal, contractual or payment security requirement specifies a different frequency.

## 5. Internal Audit Programme

Internal audits should assess whether security policies and controls are suitable, implemented and operating effectively.

### 5.1 Proposed Audit Areas

| Audit Area | Example Audit Checks |
|---|---|
| Identity and access management | MFA coverage, privileged access, access approvals and removal of access |
| Endpoint security | Defender onboarding, protection status, security configuration and patching |
| Cloud security | Azure access permissions, secure configurations and public exposure |
| Data protection | Data classification, encryption, DLP and retention practices |
| Security monitoring | Log collection, alert handling, investigation records and escalation |
| Backup and recovery | Backup coverage, access protection and restoration test results |
| Incident response | Incident records, escalation, investigation and lessons learned |
| Supplier security | Supplier assessments, contractual security requirements and access reviews |
| Compliance governance | Policy approvals, risk treatment records and compliance evidence |

### 5.2 Audit Process

The proposed audit process is:

1. **Plan:** Define the audit scope, objectives, criteria and responsible auditor.
2. **Collect evidence:** Review policies, configurations, logs, records and interview relevant staff.
3. **Test controls:** Check whether selected controls are implemented and operating effectively.
4. **Record findings:** Document gaps, supporting evidence and potential business impact.
5. **Report:** Share findings with the relevant control owners and management.
6. **Remediate:** Assign corrective actions, owners and target dates.
7. **Verify:** Retest completed actions and record whether the issue has been resolved.

Auditors should document the evidence reviewed and the basis for their conclusions. Where practical, the person independently reviewing a control should not be the sole person responsible for operating it.

## 6. Compliance Evidence Management

FinRetail Global should maintain a central, access-controlled location for compliance evidence.

Evidence should be accurate, dated, traceable to a control and retained in line with approved retention requirements.

Examples include:

- Approved security policies and policy review records.
- Information security risk register and treatment plans.
- User access approvals and access review results.
- MFA and Conditional Access configuration evidence.
- Microsoft Defender endpoint protection and device status reports.
- Vulnerability assessment and patch management reports.
- Microsoft Sentinel alerts, incident records and investigation notes.
- Backup reports and restoration test results.
- Data classification and DLP configuration evidence.
- Supplier security assessments.
- Privacy impact assessments and data-flow records, where required.
- Internal audit reports and corrective action records.
- Security awareness training completion records.

Sensitive evidence must be protected from unauthorised access and alteration. Screenshots and exported reports should be sanitised where they contain personal information, credentials, tokens or other confidential data.

## 7. Security Performance and Compliance Indicators

The organisation should use indicators to understand whether its controls are operating effectively.

| Indicator | Proposed Target or Measure |
|---|---|
| MFA coverage | 100% of applicable workforce accounts |
| Supported endpoint EDR coverage | 100% of in-scope supported endpoints |
| Privileged access reviews | Completed monthly |
| Critical vulnerabilities | Tracked to approved remediation deadlines |
| Security incidents | Tracked by severity, response time and closure status |
| Compliance audit findings | All findings assigned an owner and target date |
| Overdue corrective actions | Reported and escalated |
| Backup restoration tests | Completed quarterly for selected critical workloads |
| Security policy reviews | Completed at least annually and after significant changes |
| Supplier assessments | Completed according to supplier risk and review schedule |

Targets are proposed measures, not current performance results. The organisation should establish baselines before reporting actual performance.

## 8. Audit Findings and Corrective Actions

All audit and monitoring findings should be recorded in a central findings or corrective action register.

Each finding should include:

- Finding reference and description.
- Relevant system, business process or compliance requirement.
- Supporting evidence.
- Risk rating and business impact.
- Assigned control or risk owner.
- Required corrective action.
- Target completion date.
- Current status.
- Verification results and closure approval.

### 8.1 Finding Priorities

| Priority | Meaning | Expected Handling |
|---|---|---|
| Critical | Immediate or severe risk to important systems, data or operations | Escalate immediately and agree urgent containment and remediation |
| High | Significant security or compliance weakness | Prioritise remediation and monitor closely |
| Medium | A weakness that should be corrected but does not require immediate action | Assign an owner and agreed completion date |
| Low | Limited impact or an improvement opportunity | Track and address through planned improvements |

The Security Manager should oversee significant security findings. The Compliance Officer should track compliance findings and evidence. Control owners are responsible for completing agreed corrective actions.

## 9. Compliance Reporting and Escalation

Compliance and security status should be communicated to management in a consistent format.

### 9.1 Quarterly Management Report

The quarterly report should include:

- Overall compliance status and significant changes.
- High and critical security risks.
- Audit findings and overdue corrective actions.
- Security incidents and relevant lessons learned.
- Vulnerability and patch management status.
- Endpoint and identity protection coverage.
- Supplier security concerns.
- Decisions or resources required from management.

Critical incidents and serious compliance concerns must be escalated promptly rather than waiting for the quarterly report.

### 9.2 Reporting Responsibilities

| Role | Reporting Responsibility |
|---|---|
| SOC Analysts | Report security alerts, incidents and investigation outcomes |
| Security Engineers | Report technical control status, vulnerabilities and remediation progress |
| Compliance Officer | Maintain compliance evidence and report audit findings |
| Security Manager | Consolidate security reporting and escalate significant risks |
| Board and Senior Management | Review significant risks, approve decisions and oversee security performance |

## 10. Continuous Improvement

Compliance monitoring and audits should lead to practical improvements.

FinRetail Global should:

- Review lessons learned from incidents and audits.
- Update policies when business or regulatory requirements change.
- Improve controls where testing identifies weaknesses.
- Reassess risks after major technology or business changes.
- Track corrective actions until they are verified and closed.
- Review monitoring coverage and reporting quality.
- Provide staff training where audit findings identify awareness gaps.

The organisation should use audit results, incidents, risk assessments and management feedback to improve its security programme over time.

## 11. Conclusion

A structured compliance monitoring and audit programme will help FinRetail Global understand whether its security controls are working and whether compliance gaps are being addressed.

By monitoring key controls, maintaining reliable evidence, conducting regular audits and tracking corrective actions, the organisation can strengthen accountability and reduce security and compliance risks.

This programme supports the Security Governance Framework and the wider Enterprise Security Architecture. It should be reviewed regularly as the organisation's systems, business operations and compliance obligations change.

## References

- [Australian Privacy Principles – OAIC](https://www.oaic.gov.au/privacy/australian-privacy-principles)
- [Notifiable Data Breaches – OAIC](https://www.oaic.gov.au/privacy/notifiable-data-breaches)
- [PCI Security Standards Council](https://www.pcisecuritystandards.org/)
- [ISO/IEC 27001 – Information Security Management](https://www.iso.org/standard/27001)
- [ASD Essential Eight – Australian Cyber Security Centre](https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/essential-eight)
- [GDPR – Official European Union Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
