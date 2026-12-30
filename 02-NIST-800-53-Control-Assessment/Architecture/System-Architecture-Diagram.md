
# AFIS System Architecture Diagram

## 1. Document Identification

| Attribute | Description |
|---|---|
| Organization | Apex Financial Services |
| System | Apex Financial Information System |
| System Identifier | AFIS-001 |
| Document Identifier | AFIS-ARCH-001 |
| Document Version | 0.1 |
| Document Status | Draft |
| Proposed Security Impact Level | High |
| Related SSP Version | 0.3 |
| Prepared By | GRC Analyst |
| Environment | Educational Simulation |

## 2. Purpose

This document provides a proposed logical architecture
for the Apex Financial Information System (AFIS).

The architecture supports authorization boundary
documentation, security control selection, assessment
planning, evidence collection, and risk management.

The architecture has not been validated against an
operational cloud environment.

## 3. System Architecture Diagram

```mermaid
flowchart TD

    USER["Corporate Employees"]
    ENDPOINT["Corporate-Managed Endpoints"]

    USER --> ENDPOINT

    subgraph AFIS["AFIS Proposed Authorization Boundary"]

        ENTRA["Microsoft Entra ID"]

        subgraph AWS["AWS Environment"]

            subgraph VPC["Amazon VPC"]

                subgraph ENTRY["Application Entry Tier"]
                    ALB["Application Load Balancer"]
                end

                subgraph APP["Private Application Tier"]
                    EC2["Amazon EC2 Application"]
                end

                subgraph DATA["Private Database Tier"]
                    RDS["Amazon RDS Financial Database"]
                end

                ALB -->|HTTPS| EC2
                EC2 -->|Encrypted Database Connection| RDS

            end

            S3["Amazon S3 Document Storage"]
            IAM["AWS IAM"]
            KMS["AWS KMS"]
            TRAIL["AWS CloudTrail"]
            BACKUP["AWS Backup"]

            EC2 -->|Authorized Object Access| S3
            IAM -.->|Workload Permissions| EC2
            IAM -.->|Access Policies| S3
            KMS -.->|Encryption Keys| RDS
            KMS -.->|Encryption Keys| S3
            BACKUP -.->|Backup Management| RDS
            BACKUP -.->|Backup Management| EC2

        end

        subgraph M365["Microsoft 365 Tenant"]

            EXCHANGE["Exchange Online"]
            SHAREPOINT["SharePoint Online"]
            AUDIT["Microsoft 365 Audit"]

        end

        MONITOR["Centralized Security Monitoring"]

        ENTRA -.->|Proposed Application Authentication| ALB
        ENTRA -.->|Organizational Authentication| EXCHANGE
        ENTRA -.->|Organizational Authentication| SHAREPOINT

        TRAIL -->|AWS Audit Events| MONITOR
        AUDIT -->|Microsoft 365 Audit Events| MONITOR
        ENTRA -->|Identity Logs| MONITOR

    end

    ENDPOINT -->|Authentication| ENTRA
    ENDPOINT -->|HTTPS Application Access| ALB
    ENDPOINT -->|Authorized Service Access| EXCHANGE
    ENDPOINT -->|Authorized Service Access| SHAREPOINT

    VENDOR["Third-Party Application: AFIS-FND-001"]

    EC2 -.->|Illustrative Integration - Unverified| VENDOR

    PROVIDER["Provider-Managed Infrastructure"]

    PROVIDER -.->|Inherited Service Dependencies| AWS
    PROVIDER -.->|Inherited Service Dependencies| M365

    classDef aws fill:#fff3e0,stroke:#d97706,color:#222
    classDef microsoft fill:#e8f0fe,stroke:#2563eb,color:#222
    classDef security fill:#e8f5e9,stroke:#16a34a,color:#222
    classDef external fill:#f1f5f9,stroke:#64748b,color:#222
    classDef finding fill:#fee2e2,stroke:#dc2626,color:#222

    class ALB,EC2,RDS,S3,IAM,KMS,TRAIL,BACKUP aws
    class ENTRA,EXCHANGE,SHAREPOINT,AUDIT microsoft
    class MONITOR security
    class USER,ENDPOINT,PROVIDER external
    class VENDOR finding

    style AFIS stroke:#16a34a,stroke-width:2px,stroke-dasharray:5 5

```

## 4. Architecture Component Summary

| Component ID | Component | Function | Boundary Treatment |
|---|---|---|---|
| CMP-001 | Amazon EC2 | Application processing | In Scope |
| CMP-002 | Amazon RDS | Financial database | In Scope |
| CMP-003 | Amazon S3 | Document storage | In Scope |
| CMP-004 | AWS IAM | Access management | In Scope |
| CMP-005 | AWS CloudTrail | Audit logging | In Scope |
| CMP-006 | Amazon VPC | Network isolation | In Scope |
| CMP-007 | AWS KMS | Encryption key management | In Scope |
| CMP-008 | AWS Backup | Backup management | In Scope |
| CMP-009 | Microsoft Entra ID | Organizational authentication | In Scope |
| CMP-010 | Exchange Online | Email communication | In Scope |
| CMP-011 | SharePoint Online | Document collaboration | In Scope |
| CMP-012 | Security Monitoring Services | Event monitoring | In Scope |
| CMP-013 | Application Load Balancer | Application traffic distribution | Proposed In Scope |

CMP-013 is a proposed architecture addition requiring
reconciliation with the SSP and system inventory.

Microsoft 365 Audit is treated as a supporting capability
of the Microsoft 365 tenant resources.

## 5. Network Architecture

The proposed AWS environment uses an Amazon Virtual
Private Cloud with logically separated application
entry, application processing, and database tiers.

The Application Load Balancer provides a controlled
application entry point.

Application servers and database resources are proposed
to operate within private network segments.

Security groups, route tables, and applicable network
controls will restrict unauthorized communications.

The actual subnet design, load balancer exposure,
network routes, and security group configurations
remain subject to validation.

## 6. Identity and Access Architecture

Microsoft Entra ID provides proposed organizational
identity and authentication services.

AWS IAM manages applicable AWS resource permissions
and workload identities.

Multifactor authentication, least privilege,
role-based access, and periodic access reviews
are proposed security requirements.

The specific application federation mechanism and
AWS administrative federation design remain unverified.

## 7. Information Storage and Protection

Amazon RDS supports structured financial records.

Amazon S3 supports designated customer documents
and object storage.

Microsoft 365 supports organizational communications
and document collaboration.

AWS KMS supports applicable encryption key management.

Encryption in transit and at rest is proposed.
Actual encryption configurations have not been assessed.

## 8. Logging and Security Monitoring

AWS CloudTrail provides applicable AWS activity records.

Microsoft Entra ID and Microsoft 365 provide applicable
identity and tenant audit records.

Designated security events are proposed to be collected
through centralized security monitoring services.

Log sources, retention periods, event coverage,
monitoring configurations, and alerting capabilities
remain subject to assessment.

## 9. Backup and Recovery

AWS Backup supports proposed backup management for
designated AWS workloads.

Backup schedules, retention periods, recovery objectives,
and restoration testing requirements will be evaluated
during subsequent security control assessments.

Microsoft 365 recovery and retention responsibilities
will be evaluated separately.

## 10. External Systems and Dependencies

Corporate-managed endpoints are provisionally treated
as a separately managed supporting environment.

AWS and Microsoft provider-managed infrastructure
supports applicable inherited security controls.

The third-party application associated with
AFIS-FND-001 is provisionally represented outside
the authorization boundary.

The application's actual connection path, ownership,
security responsibilities, and final boundary treatment
remain unresolved.

## 11. Related Audit Finding

| Finding ID | Description | Status |
|---|---|---|
| AFIS-FND-001 | Undocumented third-party application processing sensitive financial information | Open - Simulated |

Related finding:

[AFIS-FND-001](../Findings/AFIS-FND-001-Undocumented-Third-Party-Application.md)

The architecture represents the application as an
unverified external dependency pending investigation.

Its representation does not constitute approval
of the external connection or acceptance of risk.

## 12. Architecture Validation Evidence

| Evidence ID | Evidence Requirement | Status |
|---|---|---|
| ARCH-EV-001 | Approved architecture diagram | Pending |
| ARCH-EV-002 | AWS resource inventory | Not Collected |
| ARCH-EV-003 | VPC, subnet and route table configurations | Not Collected |
| ARCH-EV-004 | Security group configurations | Not Collected |
| ARCH-EV-005 | Load balancer configuration | Not Collected |
| ARCH-EV-006 | EC2 and RDS configurations | Not Collected |
| ARCH-EV-007 | S3 access and encryption configurations | Not Collected |
| ARCH-EV-008 | IAM policies and role inventory | Not Collected |
| ARCH-EV-009 | Entra ID authentication configuration | Not Collected |
| ARCH-EV-010 | Microsoft 365 tenant configuration | Not Collected |
| ARCH-EV-011 | Logging and monitoring configurations | Not Collected |
| ARCH-EV-012 | Backup and recovery configurations | Not Collected |
| ARCH-EV-013 | Third-party integration documentation | Not Collected |
| ARCH-EV-014 | Cloud control responsibility documentation | Not Collected |

## 13. Architecture Assumptions and Limitations

- All system components are simulated.
- The architecture represents a proposed logical design.
- No production AWS or Microsoft 365 resources
  have been inspected.
- Proposed security safeguards have not been validated.
- External system connections require further review.
- The authorization boundary remains provisional.
- The architecture does not represent an approved ATO
  or FedRAMP authorization.

## 14. References

- NIST SP 800-53 Revision 5.
- NIST SP 800-53A Revision 5.
- NIST SP 800-37 Revision 2.
- AFIS System Security Plan, Version 0.3.
- AFIS-FND-001 Security Assessment Finding.
- AWS Shared Responsibility Model.
- Microsoft Cloud Shared Responsibility Model.
