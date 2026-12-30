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

The following diagram shows how endpoint protection, device management, security alerts and centralised monitoring work together. Controls will be applied according to the operating system and capabilities supported by each device.

```mermaid
flowchart TD
    A["Windows 11 Laptops and Desktops"]
    B["Windows and Linux Servers"]
    C["Supported Mobile Devices"]

    A --> D["Endpoint Security Controls"]
    B --> D
    C --> E["Device Management"]

    D --> F["Microsoft Defender Antivirus"]
    D --> G["Microsoft Defender for Endpoint"]
    D --> H["Attack Surface Reduction Rules"]

    E --> I["Microsoft Intune"]
    I --> J["Device Compliance Policies"]

    F --> K["Endpoint Security Telemetry"]
    G --> K
    H --> K
    J --> L["Device Compliance Information"]

    K --> M["Microsoft Defender XDR"]
    M --> N["Microsoft Sentinel"]
    L --> O["Access Decisions"]
    O --> P["Microsoft Entra ID and Conditional Access"]

    classDef device fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef protection fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef monitoring fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef identity fill:#ede9fe,stroke:#7c3aed,color:#4c1d95

    class A,B,C device
    class D,E,F,G,H,I,J protection
    class K,L,M,N monitoring
    class O,P identity
```
## 5. Endpoint Monitoring and Incident Response

Endpoint security alerts and device activity should be monitored to identify suspicious behaviour.

Relevant monitoring activities include:

- Investigating malware and ransomware alerts.
- Reviewing suspicious PowerShell and process activity.
- Checking endpoint protection status.
- Identifying devices with outdated security updates.
- Reviewing device compliance information.

If an endpoint is compromised, the security team should investigate the alert, isolate the device where appropriate, remove malicious activity and validate the device before returning it to normal use.

Detailed alert correlation and SOC response procedures are covered in the SIEM/SOAR Architecture.

## 6. Practical Validation and Evidence

As part of the practical endpoint security work, Microsoft Defender for Endpoint was used to validate endpoint onboarding and security telemetry.

The live endpoint spot check included:

- Checking the pilot device in the Defender device inventory.
- Generating benign PowerShell `Get-Date` activity on WIN11-SOC-02.
- Reviewing the resulting process event in Microsoft Defender XDR Advanced Hunting.
- Comparing the observed process details with the test activity.

This provides practical evidence that the selected endpoint was onboarded and that the tested process activity was collected.

The lab validation demonstrates selected endpoint monitoring capabilities. It does not establish enterprise-wide endpoint deployment or complete ransomware protection across FinRetail Global.

Supporting screenshots are maintained in the practical implementation evidence.

## 7. Implementation Considerations

Before wider deployment, FinRetail Global should:

- Confirm endpoint operating systems and supported security capabilities.
- Review Defender for Endpoint and Intune licensing.
- Define separate requirements for workstations, servers and mobile devices.
- Test antivirus and ASR configurations before wider enforcement.
- Establish device compliance requirements.
- Validate endpoint monitoring and incident response procedures.

Implementation should be coordinated with the wider security rollout and considered within the AUD 250,000 cybersecurity improvement budget.

## 8. Conclusion

This endpoint security architecture explains how FinRetail Global can better protect its laptops, servers and mobile devices.

It covers endpoint protection, EDR, Attack Surface Reduction, device management and security monitoring.

The architecture supports the treatment of R-02 (Ransomware Infection), R-04 (Delayed Threat Detection) and R-07 (Unmanaged Devices and BYOD).

Practical Microsoft Defender for Endpoint validation has also been completed in a separate lab environment. The proposed enterprise-wide controls require further approval and validation before production deployment.
