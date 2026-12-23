# FinRetail Global – Backup and Disaster Recovery Architecture

## 1. Introduction

Backup and disaster recovery are important for protecting FinRetail Global's business information and keeping critical services available during unexpected incidents.

The organisation experienced a ransomware attack that affected 35 employee laptops and one file server. Recovery took four days and resulted in an estimated financial impact of AUD $250,000.

The purpose of this document is to propose backup and disaster recovery controls to reduce data loss, improve recovery and support business continuity.

## 2. Current Backup and Recovery Challenges

According to the case study:

- Daily backups are currently performed.
- A ransomware incident affected 35 employee laptops and one file server.
- Recovery took four days.
- The financial impact was approximately AUD $250,000.

The case study does not provide details about backup isolation, backup encryption or restoration testing. These areas should be assessed before finalising the recovery design.

## 3. Proposed Backup Security Controls

### 3.1 Regular Backups

FinRetail Global should maintain regular backups of important business information.

Proposed backup coverage includes:

- Critical file servers.
- Azure databases.
- Azure Storage data.
- Business applications.
- Important Microsoft 365 information.

Backup frequency should be based on business importance and how much data the organisation can afford to lose.

### 3.2 Backup Protection

Backups must be protected against accidental deletion, unauthorised access and ransomware.

Proposed controls include:

- Restrict access to backup systems.
- Use separate backup administration permissions.
- Encrypt backup data.
- Maintain protected or immutable backup copies where supported.
- Monitor backup activity.
- Keep secure copies separate from normal production access.

### 3.3 Backup Testing

Backups are only useful if the organisation can successfully restore information.

The IT and security teams should:

- Test backup restoration regularly.
- Verify that restored information is complete.
- Document restoration results.
- Investigate failed backup jobs.
- Maintain recovery procedures.

## 4. Disaster Recovery Planning

Disaster recovery describes how the organisation restores systems and information after a major incident.

FinRetail Global should develop a disaster recovery plan covering ransomware, system failures, cloud service disruptions and accidental data loss.

### 4.1 Recovery Time Objective (RTO)

RTO means the maximum acceptable time required to restore a system after an incident.

For example, a critical customer application may require a shorter recovery time than a non-critical internal system.

### 4.2 Recovery Point Objective (RPO)

RPO means the maximum acceptable amount of data loss measured in time.

For example, an RPO of four hours means the organisation aims to restore data from a point no more than four hours before the incident.

Actual RTO and RPO targets should be agreed with business owners based on business impact and recovery costs.

### 4.3 Recovery Priorities

Proposed recovery priorities include:

1. Critical customer-facing applications.
2. Customer and financial databases.
3. Essential business systems.
4. File servers and employee business data.
5. Internal support systems.

The final order should be confirmed through a business impact assessment.

## 5. Proposed Backup and Disaster Recovery Architecture

The following diagram shows the proposed backup and recovery process.

```mermaid id="8xq2ld"
flowchart TD
    A[Business Applications and Servers] --> B[Backup Process]
    C[Azure Databases and Storage] --> B
    D[Microsoft 365 Data] --> B

    B --> E[Encrypted Backup Storage]

    E --> F[Protected Backup Copies]
    E --> G[Backup Monitoring]

    F --> H[Recovery Testing]

    G --> I[Backup Alerts]
    I --> J[IT and Security Team]

    H --> K[Disaster Recovery Plan]
    J --> K

    K --> L[Restore Critical Systems]
    L --> M[Validate Data and Services]
    M --> N[Return to Normal Operations]
```

## 6. Ransomware Recovery Process

If ransomware affects company systems, the organisation should follow a controlled recovery process.

Proposed steps include:

1. Identify affected devices and systems.
2. Isolate compromised endpoints and systems where appropriate.
3. Investigate the incident and identify its scope.
4. Prevent further unauthorised access.
5. Confirm that backup copies are safe to restore.
6. Restore systems and data from clean backups.
7. Apply security updates and check system configurations.
8. Validate that systems are working correctly.
9. Monitor restored systems for further suspicious activity.
10. Document the incident and recovery results.

The organisation should not restore systems until the security team has assessed the threat and confirmed that the selected backups are suitable.

## 7. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Security Manager | Oversee incident response and recovery decisions |
| Security Engineers | Investigate incidents and support technical recovery |
| SOC Analysts | Monitor alerts and identify suspicious activity |
| IT Team | Manage backups and restore systems |
| Business Owners | Confirm business recovery priorities |
| Compliance Officer | Maintain relevant recovery and compliance evidence |

## 8. Expected Security Benefits

The proposed backup and disaster recovery architecture will help FinRetail Global:

- Reduce the risk of permanent data loss.
- Improve ransomware recovery.
- Protect important business information.
- Reduce service downtime.
- Improve backup reliability.
- Support business continuity.
- Improve recovery planning and testing.

## 9. Implementation Considerations

The organisation should introduce these controls in stages:

1. Review the existing daily backup process.
2. Identify critical systems and business information.
3. Complete a business impact assessment.
4. Agree on RTO and RPO targets.
5. Review backup access permissions and security.
6. Introduce protected backup copies where appropriate.
7. Schedule regular restoration testing.
8. Document disaster recovery procedures.
9. Conduct recovery exercises and update the plan.

Implementation costs and recovery requirements should be considered within the AUD $250,000 cybersecurity improvement budget.

## 10. Conclusion

Backup and disaster recovery are essential for protecting FinRetail Global against ransomware, system failures
