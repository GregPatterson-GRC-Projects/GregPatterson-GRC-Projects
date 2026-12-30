
# AFIS Data Flow Diagram

## 1. Document Identification

| Attribute | Description |
|---|---|
| Organization | Apex Financial Services |
| System | Apex Financial Information System |
| System Identifier | AFIS-001 |
| Document Identifier | AFIS-DFD-001 |
| Document Version | 0.1 |
| Document Status | Draft |
| Proposed Security Impact Level | High |
| Related SSP Version | 0.3 |
| Prepared By | GRC Analyst |
| Environment | Educational Simulation |

## 2. Purpose

This document identifies proposed information flows
within the Apex Financial Information System (AFIS)
and between AFIS and external entities.

The Data Flow Diagram supports:

- Authorization boundary documentation.
- Information security risk assessments.
- Security control selection.
- Information flow protection.
- Third-party risk management.
- Security assessment planning.
- Audit evidence identification.
- Continuous monitoring.

All information flows represent a proposed logical
design unless otherwise identified.

## 3. Level 0 - Context Diagram

```mermaid
flowchart LR

    USER["Corporate Employees / Managed Endpoints"]
    AFIS("AFIS - Financial Information System")
    VENDOR["Third-Party Application"]

    USER -->|Authentication and business requests| AFIS
    AFIS -->|Financial results and business information| USER

    AFIS -.->|Sensitive financial information - unverified path| VENDOR

    classDef external fill:#f1f5f9,stroke:#64748b,color:#222
    classDef process fill:#e8f0fe,stroke:#2563eb,color:#222
    classDef finding fill:#fee2e2,stroke:#dc2626,color:#222

    class USER external
    class AFIS process
    class VENDOR finding
```

The context diagram identifies AFIS as a single
logical system and illustrates its proposed
external information exchanges.

The third-party application is associated with
audit finding AFIS-FND-001.

Its final boundary treatment remains unresolved.

## 4. Level 1 - Detailed Data Flow Diagram

```mermaid
flowchart TD

    USER["Corporate Employees / Managed Endpoints"]

    subgraph AFIS["AFIS Proposed Authorization Boundary"]

        subgraph IDENTITY["Identity Services"]
            ENTRA("Microsoft Entra ID")
        end

        subgraph AWS["AWS Environment"]

            subgraph VPC["Amazon VPC"]
                ALB("Application Load Balancer")
                EC2("EC2 Financial Application")
                RDS[("RDS Financial Records")]
            end

            S3[("S3 Customer Documents")]
            TRAIL("AWS CloudTrail")
            BACKUP[("AWS Backup Recovery Points")]

        end

        subgraph M365["Microsoft 365 Tenant"]
            EXCHANGE("Exchange Online")
            SHAREPOINT[("SharePoint Documents")]
            AUDIT("Microsoft 365 Audit")
        end

        MONITOR("Centralized Security Monitoring")

        ALB <-->|DF-007 Application traffic| EC2
        EC2 <-->|DF-003 Financial records| RDS
        EC2 <-->|DF-004 Customer documents| S3

        ENTRA -.->|DF-008 Proposed identity assertions| EC2

        TRAIL -->|DF-005 AWS audit events| MONITOR
        ENTRA -->|DF-013 Identity logs| MONITOR
        AUDIT -->|DF-014 Tenant audit events| MONITOR

        RDS -->|DF-011 Database recovery information| BACKUP
        EC2 -->|DF-012 Workload recovery information| BACKUP

    end

    USER <-->|DF-001 Authentication exchange| ENTRA
    USER <-->|DF-002 Financial application traffic| ALB
    USER <-->|DF-009 Email communications| EXCHANGE
    USER <-->|DF-010 Business documents| SHAREPOINT

    VENDOR["Third-Party Application - AFIS-FND-001"]

    EC2 -.->|DF-006 Illustrative transfer - source unverified| VENDOR

    classDef process fill:#e8f0fe,stroke:#2563eb,color:#222
    classDef store fill:#fff3e0,stroke:#d97706,color:#222
    classDef security fill:#e8f5e9,stroke:#16a34a,color:#222
    classDef external fill:#f1f5f9,stroke:#64748b,color:#222
    classDef finding fill:#fee2e2,stroke:#dc2626,color:#222

    class ENTRA,ALB,EC2,EXCHANGE process
    class RDS,S3,SHAREPOINT,BACKUP store
    class TRAIL,AUDIT,MONITOR security
    class USER external
    class VENDOR finding

    style AFIS stroke:#16a34a,stroke-width:2px,stroke-dasharray:5 5
```

### Diagram Legend

| Symbol or Representation | Meaning |
|---|---|
| Rectangle | External entity |
| Rounded rectangle | Information processing function |
| Cylinder | Information storage |
| Solid arrow | Proposed information flow |
| Bidirectional arrow | Proposed request and response exchange |
| Dashed arrow | Unresolved or specifically unverified integration |
| Dashed authorization boundary | Proposed AFIS assessment scope |

All solid and dashed information flows require
validation against supporting evidence.

The dashed DF-006 connection does not establish
that EC2 is the actual source of the transfer.

## 5. Information Flow Summary

| Flow ID | Source | Destination | Information Type | Status |
|---|---|---|---|---|
| DF-001 | Managed Endpoints | Microsoft Entra ID | Authentication information | Proposed |
| DF-002 | Managed Endpoints | Application Load Balancer | Financial application traffic | Proposed |
| DF-003 | Amazon EC2 | Amazon RDS | Customer financial records | Proposed |
| DF-004 | Amazon EC2 | Amazon S3 | Customer documents | Proposed |
| DF-005 | AWS CloudTrail | Security Monitoring | AWS audit events | Proposed |
| DF-006 | AFIS - Source Unverified | Third-Party Application | Sensitive financial information | Unresolved |
| DF-007 | Application Load Balancer | Amazon EC2 | Application traffic | Proposed |
| DF-008 | Microsoft Entra ID | AFIS Application | Identity assertions | Unverified Design |
| DF-009 | Managed Endpoints | Exchange Online | Email communications | Proposed |
| DF-010 | Managed Endpoints | SharePoint Online | Business documents | Proposed |
| DF-011 | Amazon RDS | AWS Backup | Database recovery information | Proposed |
| DF-012 | Amazon EC2 | AWS Backup | Workload recovery information | Proposed |
| DF-013 | Microsoft Entra ID | Security Monitoring | Identity logs | Proposed |
| DF-014 | Microsoft 365 Audit | Security Monitoring | Tenant audit events | Proposed |

The summary identifies primary logical flow directions.

Bidirectional exchanges include applicable responses,
retrieval operations, and returned information.

Detailed protocol, classification, control ownership,
and evidence requirements will be documented in the
AFIS Data Flow Inventory.

## 6. Information Protection Requirements

### 6.1 Data in Transit

Information transmitted between AFIS components
and authorized external systems should be protected
using approved encrypted communication mechanisms.

Proposed requirements include:

- HTTPS and approved TLS configurations.
- Encrypted database connections.
- Secure application programming interfaces.
- Authorized network communication paths.
- Authentication and access enforcement.
- Information flow restrictions.

Actual protocols, ports, certificate configurations,
and encryption settings remain subject to validation.

### 6.2 Data at Rest

Sensitive information stored within AFIS should be
protected against unauthorized access, disclosure,
modification, and destruction.

Proposed requirements include:

- Encryption of applicable RDS databases.
- Encryption of designated S3 objects.
- Protection of Microsoft 365 information.
- Appropriate encryption key management.
- Access restrictions on backup recovery points.
- Information retention and disposal requirements.

Actual storage protection configurations have not
been assessed.

### 6.3 Data in Use

Information processed by AFIS applications should
be protected through appropriate access controls,
workload isolation, and secure application design.

Proposed requirements include:

- Least privilege.
- Role-based access control.
- Workload identity management.
- Application input validation.
- Secure configuration management.
- Monitoring of applicable security events.

## 7. External Information Exchanges

Corporate-managed endpoints are provisionally
classified as external supporting components.

Access to AFIS services should be governed by
organizational authentication, endpoint security,
and applicable access policies.

External information exchanges must be reviewed
for business justification, security requirements,
ownership, and applicable risk.

The public internet is an external network dependency.

Actual network paths and access mechanisms require
validation during the architecture assessment.

## 8. Related Third-Party Audit Finding

| Attribute | Description |
|---|---|
| Finding ID | AFIS-FND-001 |
| Related Data Flow | DF-006 |
| Information Type | Sensitive financial information |
| Source Component | Unverified |
| Destination | Third-Party Application |
| Transfer Protocol | Unverified |
| Encryption Status | Not Assessed |
| Boundary Treatment | Pending Review |
| Provisional Risk Rating | High |
| Finding Status | Open - Simulated |

The third-party application processes sensitive
financial information within the simulated scenario.

The specific transfer mechanism, source component,
destination endpoint, and security configurations
have not been established.

The flow is documented to support investigation
and does not constitute approval of the connection.

Related finding:

[AFIS-FND-001](../Findings/AFIS-FND-001-Undocumented-Third-Party-Application.md)

## 9. Preliminary Security Control Mapping

| Control ID | Control Name | Relevant Information Flows |
|---|---|---|
| AC-3 | Access Enforcement | DF-001 through DF-014, as applicable |
| AC-4 | Information Flow Enforcement | DF-002, DF-003, DF-004, DF-006, DF-007, DF-009, DF-010 |
| AC-6 | Least Privilege | DF-003, DF-004, DF-006, DF-011, DF-012 |
| IA-2 | Identification and Authentication | DF-001, DF-002, DF-008, DF-009, DF-010 |
| SC-7 | Boundary Protection | DF-001, DF-002, DF-006, DF-007, DF-009, DF-010 |
| SC-8 | Transmission Confidentiality and Integrity | Applicable information transfers |
| SC-12 | Cryptographic Key Establishment and Management | Applicable encrypted information flows |
| SC-28 | Protection of Information at Rest | DF-003, DF-004, DF-009, DF-010, DF-011, DF-012 |
| CA-3 | Information Exchange | DF-006 |
| AU-2 | Event Logging | DF-005, DF-013, DF-014 |
| AU-12 | Audit Record Generation | DF-005, DF-013, DF-014 |
| CP-9 | System Backup | DF-011, DF-012 |
| SA-9 | External System Services | DF-006 |

These mappings are preliminary assessment candidates.

Controls outside the approved assessment sample
require documented scope review before formal testing.

No control effectiveness determination is made
within this document.

## 10. Data Flow Validation Evidence

| Evidence ID | Evidence Requirement | Status |
|---|---|---|
| DFD-EV-001 | Approved information flow diagrams | Pending |
| DFD-EV-002 | Application endpoint and API inventory | Not Collected |
| DFD-EV-003 | Entra ID authentication configuration | Not Collected |
| DFD-EV-004 | Load balancer listener and TLS configuration | Not Collected |
| DFD-EV-005 | Database connection security configuration | Not Collected |
| DFD-EV-006 | S3 access and encryption configuration | Not Collected |
| DFD-EV-007 | Network security groups and route tables | Not Collected |
| DFD-EV-008 | CloudTrail event configuration | Not Collected |
| DFD-EV-009 | Microsoft 365 audit configuration | Not Collected |
| DFD-EV-010 | Centralized monitoring log source inventory | Not Collected |
| DFD-EV-011 | Backup encryption and access configuration | Not Collected |
| DFD-EV-012 | Third-party integration specifications | Not Collected |
| DFD-EV-013 | External information exchange agreements | Not Collected |
| DFD-EV-014 | Information classification inventory | Not Collected |
| DFD-EV-015 | Application identity federation configuration | Not Collected |
| DFD-EV-016 | Microsoft 365 sharing and access configuration | Not Collected |

Evidence must be evaluated for relevance, accuracy,
completeness, currency, and applicability.

## 11. Related Architecture Documentation

[AFIS System Architecture Diagram](System-Architecture-Diagram.md)

[AFIS System Security Plan](../System-Security-Plan.md)

The architecture and data flow documentation must
remain consistent with the system inventory,
authorization boundary, external connection inventory,
and security assessment scope.

## 12. Data Flow Change Management

Information flow documentation should be reviewed
when significant changes occur, including:

- New applications or system components.
- New external information exchanges.
- Changes to authentication mechanisms.
- Changes to data storage locations.
- Changes to information classification.
- Changes to encryption requirements.
- Changes to network architecture.
- Changes to third-party service providers.

Significant changes should undergo applicable
security impact analysis and approval.

## 13. Assumptions and Limitations

- AFIS is a fictional information system.
- All proposed information flows are simulated.
- No production network traffic has been inspected.
- No actual security configurations have been tested.
- Encryption requirements represent proposed safeguards.
- The application federation design remains unverified.
- DF-006 requires additional investigation.
- Backup flows represent logical service operations,
  not verified network packet paths.
- The diagram does not represent an approved ATO
  or FedRAMP authorization.

## 14. References

- NIST SP 800-53 Revision 5.
- NIST SP 800-53A Revision 5.
- NIST SP 800-37 Revision 2.
- FIPS Publication 199.
- AFIS System Security Plan, Version 0.3.
- AFIS System Architecture Diagram, Version 0.1.
- AFIS-FND-001 Security Assessment Finding.
- AWS Shared Responsibility Model.
