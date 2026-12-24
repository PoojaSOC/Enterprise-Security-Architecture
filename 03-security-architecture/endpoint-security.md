# FinRetail Global – Endpoint Security Architecture

## 1. Introduction

Endpoint security protects devices such as laptops, desktops, servers and mobile devices against cyber threats.

FinRetail Global uses 420 Windows 11 laptops, 30 Windows servers, 20 Linux servers and 50 mobile devices.

This document proposes endpoint security controls to reduce malware, ransomware and device compromise risks.

## 2. Current Endpoint Security Challenges

The case study identifies the following weaknesses:

- Microsoft Defender Antivirus is available.
- Endpoint Detection and Response (EDR) is not implemented.
- Centralised endpoint monitoring is unavailable.
- Device compliance policies are not configured.
- A previous ransomware incident affected 35 laptops and one file server.
- Recovery took four days and caused an estimated AUD $250,000 business impact.

These weaknesses highlight the need for stronger endpoint protection and monitoring.

## 3. Proposed Endpoint Security Controls

### 3.1 Microsoft Defender for Endpoint

Microsoft Defender for Endpoint is proposed to provide advanced endpoint protection and EDR capabilities.

It can help the security team:

- Detect suspicious device activity.
- Identify malware and ransomware threats.
- Investigate endpoint security incidents.
- Generate security alerts.
- Isolate compromised devices where appropriate.

Supported operating systems and licensing must be confirmed before deployment.

### 3.2 Microsoft Defender Antivirus

Microsoft Defender Antivirus provides protection against viruses, malware and other malicious software.

Proposed settings include:

- Enable real-time protection.
- Enable cloud-delivered protection.
- Enable automatic sample submission where appropriate.
- Keep security intelligence updated.
- Perform regular security scans.
- Review detected threats and protection alerts.

### 3.3 Attack Surface Reduction (ASR)

Attack Surface Reduction rules help prevent common techniques used by attackers to compromise Windows devices.

Proposed protections include:

- Block suspicious applications from downloading malicious content.
- Prevent Office applications from creating potentially malicious child processes.
- Block suspicious executable files.
- Protect against credential theft.
- Restrict potentially dangerous scripts.

ASR rules should first be tested in audit mode before selected rules are moved to block mode.

### 3.4 Microsoft Intune and Device Compliance

Microsoft Intune is proposed to manage supported company devices and enforce security requirements.

Proposed controls include:

- Enforce device security configuration policies.
- Require supported operating system versions.
- Check antivirus protection status.
- Identify non-compliant devices.
- Restrict access to sensitive company resources from non-compliant devices where appropriate.

### 3.5 Ransomware Protection

To reduce the risk of ransomware affecting company devices, FinRetail Global should introduce:

- Defender Antivirus.
- Defender for Endpoint EDR.
- ASR rules.
- Controlled Folder Access where appropriate.
- Regular security updates.
- Endpoint threat monitoring.

Backup protection and recovery arrangements are covered separately in the Backup and Disaster Recovery Architecture.

## 4. Proposed Endpoint Security Architecture

The following diagram shows how endpoint protection, device management and security monitoring work together.

```mermaid id="e9k4pv"
flowchart TD
    A["Windows Laptops and Desktops"]
    B["Windows and Linux Servers"]
    C["Supported Mobile Devices"]

    A --> D["Endpoint Protection"]
    B --> D
    C --> E["Mobile Device Management"]

    D --> F["Microsoft Defender Antivirus"]
    D --> G["Defender for Endpoint EDR"]
    D --> H["Attack Surface Reduction"]

    E --> I["Microsoft Intune"]
    I --> J["Device Compliance Policies"]

    F --> K["Endpoint Security Alerts"]
    G --> K
    H --> K
    J --> L["Device Compliance Status"]

    K --> M["Microsoft Sentinel"]
    L --> N["Access Decisions"]
    
    classDef device fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef protection fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef monitoring fill:#fef3c7,stroke:#d97706,color:#78350f

    class A,B,C device
    class D,E,F,G,H,I,J protection
    class K,L,M,N monitoring
```

## 5. Endpoint Monitoring and Incident Response

The security team should monitor endpoint alerts and investigate suspicious device activity.

Important activities include:

- Investigating malware and ransomware alerts.
- Reviewing suspicious PowerShell activity.
- Identifying unusual process execution.
- Checking endpoint protection status.
- Identifying devices with outdated security updates.
- Reviewing device compliance results.

If an endpoint is compromised, the response should include:

1. Identify the affected device.
2. Investigate the security alert.
3. Isolate the device where appropriate.
4. Identify the threat and its impact.
5. Remove malicious activity.
6. Apply required security updates.
7. Restore the device if necessary.
8. Monitor the device after recovery.
9. Document the incident and response actions.

Relevant endpoint alerts can be forwarded to Microsoft Sentinel for centralised monitoring. Detailed alert correlation and SOC workflows are covered in the SIEM/SOAR Architecture.

## 6. Expected Security Benefits

The proposed architecture will help FinRetail Global:

- Improve protection against malware and ransomware.
- Detect suspicious endpoint activity.
- Improve visibility across company devices.
- Reduce the risk of endpoint compromise.
- Improve device compliance.
- Support faster security investigations.

## 7. Implementation Considerations

Proposed implementation activities:

1. Review existing endpoint security settings.
2. Identify company devices and operating systems.
3. Confirm Defender for Endpoint and Intune licensing.
4. Onboard supported endpoints.
5. Configure antivirus protection.
6. Introduce and test ASR rules in audit mode.
7. Create device compliance policies.
8. Connect relevant endpoint alerts to central monitoring.
9. Test device investigation and isolation procedures.
10. Review security alerts and improve protection regularly.

Implementation costs should be considered within the AUD $250,000 cybersecurity improvement budget.

## 8. Conclusion

Endpoint security is important for protecting FinRetail Global's laptops, servers and mobile devices.

The proposed use of Microsoft Defender for Endpoint, Defender Antivirus, ASR and Microsoft Intune will improve endpoint protection, device visibility and security monitoring.

These improvements support the treatment of R-02 (Ransomware Infection), R-04 (Delayed Threat Detection) and R-07 (Unmanaged Devices and BYOD).

These are proposed architecture improvements and have not been deployed in a production environment.
