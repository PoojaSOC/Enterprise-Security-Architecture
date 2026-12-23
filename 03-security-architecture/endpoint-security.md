# FinRetail Global – Endpoint Security Architecture

## 1. Introduction

Endpoint security protects devices such as laptops, desktops and servers from cyber threats.

FinRetail Global uses Windows 11 laptops, Windows servers, Linux servers and mobile devices.

The purpose of this document is to propose endpoint security controls that protect company devices against malware, ransomware, unauthorised access and other security threats.

## 2. Current Endpoint Security Challenges

The case study identifies the following endpoint security weaknesses:

- Microsoft Defender Antivirus is currently in use.
- No Endpoint Detection and Response (EDR) solution is implemented.
- No centralised endpoint monitoring is available.
- Device compliance policies are not configured.
- A ransomware attack affected 35 employee laptops and one file server.
- Recovery from the ransomware incident took four days.

These weaknesses show the need for stronger endpoint protection and centralised security monitoring.

## 3. Proposed Endpoint Security Controls

### 3.1 Microsoft Defender for Endpoint

Microsoft Defender for Endpoint is proposed to provide advanced endpoint protection and Endpoint Detection and Response (EDR).

It can help the security team:

- Detect suspicious endpoint activity.
- Identify malware and ransomware threats.
- Investigate security incidents.
- Monitor endpoint security alerts.
- Isolate compromised devices where appropriate.
- Support incident response.

### 3.2 Microsoft Defender Antivirus

Microsoft Defender Antivirus will provide protection against viruses, malware and other malicious software.

Proposed controls include:

- Enable real-time protection.
- Enable cloud-delivered protection.
- Enable automatic sample submission where appropriate.
- Keep antivirus security intelligence updated.
- Perform regular security scans.
- Review detected threats and protection alerts.

### 3.3 Attack Surface Reduction (ASR)

Attack Surface Reduction rules help reduce common ways attackers can compromise Windows devices.

Proposed ASR protections include:

- Block suspicious applications from downloading malicious content.
- Prevent Office applications from creating potentially malicious child processes.
- Block suspicious executable files.
- Protect against credential theft.
- Restrict potentially dangerous scripts.

ASR rules should initially be tested in audit mode before selected rules are moved to block mode.

### 3.4 Microsoft Intune and Device Compliance

Microsoft Intune is proposed to help manage and monitor company devices.

Proposed controls include:

- Enforce security configuration policies.
- Require supported operating system versions.
- Check antivirus protection status.
- Require appropriate device security settings.
- Identify non-compliant devices.
- Restrict access to sensitive resources from non-compliant devices where appropriate.

### 3.5 Endpoint Protection for Ransomware

Ransomware can encrypt files and interrupt business operations.

Proposed controls include:

- Microsoft Defender Antivirus.
- Defender for Endpoint EDR.
- Attack Surface Reduction rules.
- Controlled Folder Access where appropriate.
- Regular security updates.
- Endpoint monitoring.
- Secure and protected backups.

These controls will help reduce the risk and impact of ransomware attacks.

## 4. Proposed Endpoint Security Architecture

The following diagram shows how endpoint security controls will work together.

```mermaid id="6k2p9a"
flowchart TD
    A[Employee Devices and Servers] --> B[Microsoft Intune]

    B --> C[Device Compliance Policies]
    B --> D[Security Configuration Policies]

    A --> E[Microsoft Defender Antivirus]
    E --> F[Real-Time Protection]
    E --> G[Attack Surface Reduction Rules]

    F --> H[Microsoft Defender for Endpoint]
    G --> H

    H --> I[Endpoint Detection and Response]
    I --> J[Microsoft Defender XDR]

    J --> K[Microsoft Sentinel]
    K --> L[SOC Monitoring and Incident Response]
```

## 5. Endpoint Monitoring and Incident Response

The security team should regularly monitor endpoint security alerts and investigate suspicious activities.

Proposed monitoring activities include:

- Malware detection alerts.
- Ransomware-related activity.
- Suspicious PowerShell activity.
- Unusual process execution.
- Devices with outdated security updates.
- Endpoint protection status.
- Devices that are not compliant with security policies.

If an endpoint is compromised, the response should include:

1. Identify the affected device.
2. Investigate the security alert.
3. Isolate the device where appropriate.
4. Identify the source and impact of the threat.
5. Remove the malicious activity.
6. Apply required security updates.
7. Restore the device if necessary.
8. Monitor the device after recovery.
9. Document the incident and response actions.

## 6. Expected Security Benefits

The proposed endpoint security architecture will help FinRetail Global:

- Improve protection against malware and ransomware.
- Detect suspicious endpoint activity.
- Improve visibility across company devices.
- Reduce the risk of endpoint compromise.
- Improve device compliance.
- Support faster incident investigation and response.
- Protect important business information.

## 7. Implementation Considerations

The organisation should introduce endpoint security controls in stages:

1. Review the existing endpoint security configuration.
2. Identify company devices and operating systems.
3. Assess Microsoft Defender for Endpoint and Intune licensing.
4. Onboard supported endpoints to Defender for Endpoint.
5. Configure antivirus protection.
6. Introduce ASR rules and test them in audit mode.
7. Create device compliance policies.
8. Connect endpoint alerts to central security monitoring.
9. Test incident investigation and device isolation procedures.
10. Review security alerts and improve protection regularly.

Implementation should be planned within the AUD $250,000 cybersecurity improvement budget.

## 8. Conclusion

Endpoint security is important for protecting FinRetail Global's laptops, servers and other devices.

By introducing Microsoft Defender for Endpoint, Defender Antivirus, ASR rules and Microsoft Intune, the organisation can improve endpoint protection and reduce the risk of ransomware and other cyber threats.

The proposed architecture will also improve endpoint monitoring and support faster security incident response.
