# FinRetail Global – Backup and Disaster Recovery Architecture

## 1. Introduction

Backup and disaster recovery help protect business information and restore critical services after unexpected incidents.

FinRetail Global previously experienced a ransomware attack affecting 35 employee laptops and one file server. Recovery took four days and resulted in an estimated AUD $250,000 business impact.

This document proposes security controls to reduce data loss, improve recovery and support business continuity.

## 2. Current Backup and Recovery Situation

According to the case study:

- Daily backups are performed.
- A previous ransomware incident affected 35 laptops and one file server.
- Recovery took four days.
- The estimated business impact was AUD $250,000.

The case study does not confirm whether backups are isolated, encrypted, immutable or regularly tested. These areas require further assessment.

## 3. Proposed Backup Security Controls

FinRetail Global should improve its backup protection through the following controls:

- **Regular backups:** Protect critical file servers, Azure databases, Azure Storage, business applications and important Microsoft 365 information.
- **Encryption:** Protect backup data against unauthorised access.
- **Restricted access:** Use separate backup administration permissions and least privilege.
- **Immutable backups:** Maintain protected backup copies that cannot easily be changed or deleted.
- **Monitoring:** Monitor backup jobs and investigate failed or suspicious activities.
- **Restoration testing:** Regularly test backups to confirm that information can be successfully restored.

Microsoft 365 backup requirements should be assessed separately to confirm whether additional backup capabilities are needed.

## 4. Disaster Recovery Planning

A disaster recovery plan explains how the organisation will restore systems and information after a major incident.

The plan should cover ransomware, system failures, cloud service disruptions and accidental data loss.

### Recovery Time Objective (RTO)

RTO is the maximum acceptable time required to restore a system after an incident.

For example, a critical customer application may require faster recovery than a non-critical internal system.

### Recovery Point Objective (RPO)

RPO is the maximum acceptable amount of data loss measured in time.

For example, an RPO of four hours means the organisation aims to restore data from a point no more than four hours before the incident.

Actual RTO and RPO targets must be agreed with business owners through a Business Impact Assessment (BIA).

### Recovery Priorities

Proposed recovery priorities are:

1. Critical customer-facing applications.
2. Customer and financial databases.
3. Essential business systems.
4. File servers and employee business data.
5. Internal support systems.

The final recovery order should be confirmed through a business impact assessment.

## 5. Proposed Backup and Disaster Recovery Architecture

The following diagram shows how business systems, backup protection, monitoring and recovery activities work together.

```mermaid
flowchart TD
    A["Business Applications and File Servers"]
    B["Azure Databases and Storage"]
    C["Microsoft 365 Data"]

    A --> D["Central Backup Process"]
    B --> D
    C --> D

    D --> E["Encrypted Backup Copies"]
    E --> F["Protected and Immutable Backup Storage"]

    F --> G["Regular Recovery Testing"]
    F --> H["Backup Monitoring"]
    H --> I["Backup Alerts"]
    I --> J["IT and Security Team"]

    G --> K["Disaster Recovery Plan"]
    J --> K

    K --> L["Restore Critical Systems"]
    L --> M["Validate Data and Services"]
    M --> N["Return to Normal Operations"]

    classDef source fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef protection fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef monitoring fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef recovery fill:#ede9fe,stroke:#7c3aed,color:#4c1d95

    class A,B,C source
    class D,E,F protection
    class G,H,I,J monitoring
    class K,L,M,N recovery
```

## 6. Ransomware Recovery Process

If ransomware affects company systems, the organisation should follow a controlled recovery process:

1. Identify affected devices and systems.
2. Isolate compromised systems where appropriate.
3. Investigate the incident and identify its scope.
4. Prevent further unauthorised access.
5. Confirm that backup copies are safe to restore.
6. Restore systems and information from clean backups.
7. Apply security updates and review system configurations.
8. Validate that restored systems are working correctly.
9. Monitor for further suspicious activity.
10. Document the incident and recovery results.

Systems should only be restored after the security team has assessed the threat and confirmed that the selected backups are suitable.

## 7. Roles and Responsibilities

The following responsibilities are proposed for the backup and disaster recovery process.

| Role | Responsibility |
|---|---|
| Security Manager | Oversee incident response and recovery decisions. |
| Security Engineers | Support technical investigation and recovery activities. |
| SOC Analysts | Monitor security alerts and identify suspicious activity. |
| IT / Infrastructure Team | Manage backup operations and system restoration. |
| Business Owners | Confirm business recovery priorities and acceptable recovery targets. |
| Compliance Officer | Maintain relevant recovery and compliance evidence. |

## 8. Implementation Priorities

The following activities support the proposed backup and disaster recovery architecture:

- Assess existing backup protection and recovery arrangements.
- Confirm critical systems and business recovery requirements.
- Agree on RTO and RPO targets with business owners.
- Review backup access restrictions and protection.
- Establish protected backup copies where required.
- Schedule and document restoration testing.
- Maintain and periodically review disaster recovery procedures.

Implementation should be coordinated with the wider security rollout and considered within the AUD 250,000 first-year cybersecurity improvement budget.

## 9. Conclusion

This backup and disaster recovery architecture explains how FinRetail Global can better protect its backups and recover important business systems after ransomware attacks or other incidents.

It covers backup protection, restricted access, monitoring, recovery testing and disaster recovery responsibilities.

The architecture addresses two identified risks: R-02 (Ransomware Infection) and R-10 (Inadequate Recovery Readiness).

These controls form part of the proposed security architecture and require approval and validation before implementation in FinRetail Global's production environment.
