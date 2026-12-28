# System Security Plan (SSP)

## Apex Financial Information System (AFIS)

**Organization:** Apex Financial Services  
**System Identifier:** AFIS-001  
**Document Version:** 0.3  
**Document Status:** Draft  
**Proposed Security Impact Level:** Moderate  
**Framework:** NIST SP 800-53 Revision 5  
**Prepared By:** GRC Analyst  
**Assessment Environment:** Educational Simulation

---

## Document Revision History

| Version | Description | Author |
|---|---|---|
| 0.1 | Initial system identification and description | GRC Analyst |
| 0.2 | Completed preliminary FIPS 199 categorization and revised proposed impact level to High | GRC Analyst |
| 0.3 | Defined proposed system authorization boundary and security control responsibilities | GRC Analyst |

## 1. System Identification

| Attribute | Description |
|---|---|
| System Name | Apex Financial Information System |
| System Acronym | AFIS |
| System Identifier | AFIS-001 |
| Organization | Apex Financial Services |
| Industry | Financial Services |
| Organization Size | 250 Employees |
| System Type | Cloud-Based Information System |
| Hosting Environment | AWS and Microsoft 365 |
| System Lifecycle Phase | Operations and Maintenance |
| Proposed Security Impact Level | High |
| Authorization Status | Not Authorized — Educational Simulation |

## 2. System Ownership and Responsibilities

The following organizational roles are responsible for the governance, operation, security, and assessment of the Apex Financial Information System.

| Role | Responsibility |
|---|---|
| Authorizing Official | Makes simulated risk acceptance and authorization decisions. |
| System Owner | Responsible for system operation, resources, and security requirements. |
| Information System Security Officer (ISSO) | Coordinates system security documentation and continuous monitoring. |
| Information System Security Manager (ISSM) | Provides security program oversight and governance. |
| Security Control Assessor (SCA) | Evaluates security control implementation and effectiveness. |
| Cloud Security Engineer | Manages cloud security configurations and technical safeguards. |
| IT Infrastructure Manager | Maintains system components, patching, and infrastructure security. |
| Data Protection Officer | Oversees sensitive information protection and privacy requirements. |
| Incident Response Manager | Coordinates incident response and recovery activities. |
| GRC Analyst | Maintains compliance documentation, risk records, evidence tracking, and remediation activities. |

All roles are fictional and are assigned for educational purposes.

## 3. System Purpose and Business Functions

The Apex Financial Information System supports the business operations of Apex Financial Services, a fictional financial services organization with approximately 250 employees.

AFIS is designed to process, store, transmit, and manage sensitive customer information and financial records.

### 3.1 Primary Business Functions

- Customer account management.
- Financial record processing and storage.
- Employee collaboration and communication.
- Customer document management.
- Business reporting and analytics.
- Identity and access management.
- Security monitoring and incident response.
- Backup and disaster recovery.

### 3.2 Information Types

The system is assumed to process the following information types:

| Information Type | Description |
|---|---|
| Customer PII | Customer names, addresses, contact information, and identification information. |
| Financial Records | Customer financial information and transaction records. |
| Employee Information | Employee records and business contact information. |
| Authentication Information | User identities, authentication records, and access permissions. |
| Security Logs | System activity, security events, and administrative actions. |
| Business Documents | Internal policies, procedures, reports, and operational records. |

### 3.3 Technology Environment

The proposed system operates within a cloud-based environment consisting of AWS and Microsoft 365.

The assumed technology components include:

- Amazon EC2 for application hosting.
- Amazon RDS for relational database services.
- Amazon S3 for document and object storage.
- AWS IAM for cloud resource access management.
- AWS CloudTrail for activity logging.
- Microsoft Entra ID for organizational identity management.
- Microsoft Exchange Online for email communication.
- Microsoft SharePoint for document collaboration.
- Security logging and monitoring services.
- Backup and recovery services.
- Amazon VPC for cloud network connectivity and segmentation.
- AWS KMS for encryption key management.
- AWS Backup for backup and recovery management.

The listed components represent an assumed architecture. No live cloud configurations have been examined or validated.

## 4. Security Categorization

### 4.1 Categorization Methodology

The Apex Financial Information System (AFIS) has undergone a preliminary security categorization exercise using the principles established in Federal Information Processing Standards Publication 199 (FIPS 199).

The categorization evaluates the potential adverse effects resulting from a loss of confidentiality, integrity, or availability of information processed, stored, or transmitted by the system.

The assessment considers potential impacts to organizational operations, organizational assets, individuals, financial stability, regulatory obligations, and business continuity.

NIST SP 800-60 Volumes I and II are identified as supporting references for information type identification and impact-level determination.

The categorization is preliminary and based on simulated business and technology assumptions.

### 4.2 Information Types

| Information Type | Confidentiality | Integrity | Availability |
|---|---|---|---|
| Customer Personally Identifiable Information | High | High | Moderate |
| Customer Financial and Transaction Records | High | High | High |
| Employee Information | Moderate | Moderate | Moderate |
| Authentication and Access Information | High | High | High |
| Security Logs and Audit Records | Moderate | High | Moderate |
| Internal Business Documents | Moderate | Moderate | Moderate |

These information-type impact ratings are proposed working assumptions. Formal information type mapping and supporting business impact validation have not been completed.

### 4.3 Confidentiality Impact Assessment

**Proposed Impact Level: High**

AFIS is assumed to process and store sensitive customer personally identifiable information and financial records.

Unauthorized disclosure of this information could result in severe adverse effects on Apex Financial Services and its customers.

Potential consequences include:

- Significant direct financial losses.
- Customer identity theft and financial fraud.
- Regulatory penalties and legal liability.
- Applicable breach notification obligations.
- Severe reputational damage.
- Loss of customer confidence and business relationships.

The High impact rating assumes that the scale and sensitivity of the affected information could result in severe organizational or individual harm.

The proposed rating requires validation through data classification, information inventories, legal and regulatory analysis, and financial impact assessments.

### 4.4 Integrity Impact Assessment

**Proposed Impact Level: High**

AFIS supports financial record processing, customer account management, transaction processing, and business reporting.

Unauthorized modification or destruction of financial information could result in severe adverse effects on organizational operations, assets, and individuals.

Potential consequences include:

- Inaccurate customer account balances.
- Corrupted financial transaction histories.
- Unauthorized modification of financial records.
- Unreliable financial statements and business reports.
- Improper financial decisions.
- Significant financial losses.
- Regulatory sanctions and legal disputes.

The accuracy and reliability of financial information are essential to the organization's assumed business operations.

The High impact rating is based on the assumption that significant compromise of financial data integrity could result in severe financial and operational consequences.

### 4.5 Availability Impact Assessment

**Proposed Impact Level: High**

AFIS is assumed to support critical customer services and core financial business operations.

A prolonged disruption of system availability could significantly impair the organization's ability to deliver essential services.

Potential consequences include:

- Interruption of customer account access.
- Disruption of financial transaction processing.
- Failure to meet contractual service commitments.
- Missed regulatory reporting deadlines.
- Significant revenue losses.
- Reduced operational productivity.
- Customer attrition and reputational damage.

A simulated 48-hour outage was considered during the preliminary categorization exercise.

The High impact rating assumes that an extended outage would exceed the organization's tolerable disruption threshold and result in severe operational or financial consequences.

This assumption must be validated through a Business Impact Analysis, approved recovery objectives, maximum tolerable downtime, financial impact estimates, and evaluation of alternative operating capabilities.

### 4.6 Overall System Security Categorization

| Security Objective | Proposed Impact Level |
|---|---|
| Confidentiality | High |
| Integrity | High |
| Availability | High |
| Overall System Impact | High |

The proposed security categorization is expressed as:

**SC(AFIS) = {(Confidentiality, High), (Integrity, High), (Availability, High)}**

Consistent with the FIPS 199 high-water mark principle, the overall system impact level is determined by the highest applicable impact rating.

Based on the preliminary assessment, AFIS is proposed as a High-impact information system.

### 4.7 Security Control Baseline Selection

The proposed High system impact level establishes the basis for considering the NIST SP 800-53B High security control baseline.

Applicable controls and control enhancements would be selected and tailored based on:

- System security categorization.
- Information types and business requirements.
- System architecture and authorization boundary.
- Applicable legal and regulatory requirements.
- Organizational risk management requirements.
- Cloud service provider responsibilities.
- Common and inherited security controls.
- Documented tailoring decisions.

For this educational project, the assessment will evaluate a targeted sample of 20 NIST SP 800-53 Revision 5 base controls and selected relevant control enhancements.

The project does not represent a complete High-baseline assessment.

### 4.8 Categorization Validation Requirements

The following evidence would be required to support formal categorization approval.

| Evidence ID | Evidence Required | Responsible Role | Status |
|---|---|---|---|
| CAT-001 | Business Impact Analysis | Business Continuity Manager | Not Collected |
| CAT-002 | Information Type and Data Inventory | Data Protection Officer | Not Collected |
| CAT-003 | Data Classification Policy | Data Protection Officer | Not Collected |
| CAT-004 | Legal and Regulatory Requirements Analysis | GRC Analyst | Not Collected |
| CAT-005 | Financial Impact Analysis | Finance Manager | Not Collected |
| CAT-006 | Approved RTO and RPO Requirements | System Owner | Not Collected |
| CAT-007 | Maximum Tolerable Downtime Analysis | Business Continuity Manager | Not Collected |
| CAT-008 | Security Categorization Approval Record | Authorizing Official | Pending |

### 4.9 Categorization Review and Approval

| Role | Responsibility | Status |
|---|---|---|
| GRC Analyst | Prepare preliminary categorization | Draft Complete |
| System Owner | Validate business and system impacts | Pending |
| ISSO | Review categorization documentation | Pending |
| ISSM | Review security and risk implications | Pending |
| Authorizing Official or Designated Representative | Approve proposed categorization | Pending |

The security categorization must be reviewed following significant changes to system architecture, information types, business functions, regulatory requirements, or organizational risk exposure.

### 4.10 Categorization Limitations

This security categorization was developed for an educational cybersecurity GRC portfolio project.

The High impact ratings are based on simulated business assumptions and hypothetical adverse consequences. No actual business impact analysis, production system assessment, regulatory determination, or formal authorization review has been conducted.

The proposed categorization does not represent an approved federal security categorization, FedRAMP High designation, or Authority to Operate.

## 5. System Authorization Boundary

### 5.1 Authorization Boundary Overview

The authorization boundary for the Apex Financial Information System (AFIS) defines the logical scope of the information system, including the applications, cloud resources, tenant configurations, data repositories, security services, and supporting components subject to security control assessment.

The proposed boundary includes organizationally managed AWS resources and Microsoft 365 tenant resources supporting AFIS business operations.

The boundary is established to support security control selection, assessment planning, evidence collection, risk management, and security responsibility allocation.

AFIS has a proposed High security impact categorization based on the preliminary FIPS 199 assessment documented in Section 4.

The authorization boundary remains provisional and is subject to system owner review, architecture validation, and formal approval.

### 5.2 In-Scope System Components

| Component ID | System Component | Business or Security Function | Responsible Role |
|---|---|---|---|
| CMP-001 | Amazon EC2 | Application hosting and processing | IT Infrastructure Manager |
| CMP-002 | Amazon RDS | Financial database management | Database Administrator |
| CMP-003 | Amazon S3 | Customer document and object storage | Cloud Security Engineer |
| CMP-004 | AWS IAM | Cloud identity and access management | IT Security Manager |
| CMP-005 | AWS CloudTrail | AWS activity and audit logging | Security Operations Manager |
| CMP-006 | Amazon VPC | Cloud network segmentation and connectivity | Cloud Security Engineer |
| CMP-007 | AWS KMS | Encryption key management | Cloud Security Engineer |
| CMP-008 | AWS Backup | Backup and recovery management | Business Continuity Manager |
| CMP-009 | Microsoft Entra ID | Organizational identity and authentication | IT Security Manager |
| CMP-010 | Exchange Online | Organizational email communication | IT Infrastructure Manager |
| CMP-011 | SharePoint Online | Business document collaboration | IT Infrastructure Manager |
| CMP-012 | Security Monitoring Services | Security event monitoring and alerting | Security Operations Manager |

The listed components represent the proposed logical system inventory. Detailed configurations, resource identifiers, dependencies, and ownership information will be documented in Section 7.

### 5.3 External Systems and Supporting Services

| External ID | External Component | Boundary Treatment |
|---|---|---|
| EXT-001 | Personal Employee Devices | External; access subject to organizational security policies |
| EXT-002 | Corporate-Managed Endpoints | Separately managed supporting environment |
| EXT-003 | Public Internet | External untrusted network |
| EXT-004 | Third-Party Vendor Systems | External interconnected systems |
| EXT-005 | AWS Physical Infrastructure | Provider-managed infrastructure supporting inherited controls |
| EXT-006 | Microsoft Physical Infrastructure | Provider-managed infrastructure supporting inherited controls |
| EXT-007 | Unrelated Corporate Applications | External systems subject to dependency review |

Exclusion from the AFIS authorization boundary does not eliminate the need to assess associated security risks, inherited controls, dependencies, or external connection requirements.

External systems processing AFIS information must be evaluated to determine whether the proposed boundary remains appropriate.

### 5.4 Logical Authorization Boundary

The proposed authorization boundary includes the following logical security domains:

- AWS application hosting and processing environment.
- AWS database and object storage environment.
- AWS network and security configuration environment.
- AWS identity and access management resources.
- Microsoft Entra ID tenant resources supporting AFIS.
- Microsoft 365 communication and collaboration resources supporting AFIS.
- Security logging and monitoring resources.
- Backup and recovery resources.

Provider-managed physical infrastructure is not directly administered by Apex Financial Services. Applicable provider security controls will be evaluated through inherited control documentation and assurance evidence.

The logical architecture and associated information flows will be documented in Section 6.

### 5.5 Security Control Responsibility Allocation

Security control responsibilities are allocated among Apex Financial Services, its cloud service providers, and designated common control providers.

| Control Classification | Description | Example |
|---|---|---|
| System-Specific | Implemented specifically for AFIS | Application-specific access permissions |
| Common | Centrally managed and available to multiple systems | Enterprise security awareness training |
| Inherited | Received from another system or common control provider | Provider physical security safeguards |
| Hybrid | Implemented partly through common controls and partly through system-specific controls | Enterprise identity services combined with application-specific permissions |

Control responsibility allocations must be documented at the applicable control and control enhancement level.

Inherited control implementation and effectiveness must not be assumed without appropriate supporting evidence.

### 5.6 Cloud Shared Responsibility

Apex Financial Services is responsible for managing applicable customer-controlled security requirements within its AWS and Microsoft 365 environments.

Customer responsibilities may include:

- Identity and access management.
- Customer data protection.
- Security configuration management.
- Application security.
- Applicable operating system patch management.
- Logging and monitoring configurations.
- Incident response coordination.
- Backup and recovery configuration.
- Compliance documentation and risk management.

Cloud service providers are responsible for applicable provider-managed infrastructure and service-level security requirements.

The specific allocation of responsibilities varies according to the cloud service, deployment model, and contractual requirements.

Detailed shared responsibility allocations will be documented in Section 11.

### 5.7 Boundary Protection Requirements

The following safeguards are proposed to protect the AFIS authorization boundary:

- Network segmentation and traffic filtering.
- Restricted administrative access.
- Multifactor authentication.
- Least-privilege access permissions.
- Encryption of sensitive information in transit and at rest.
- Security logging and monitoring.
- External connection approval and review.
- Secure configuration management.
- Vulnerability monitoring and remediation.
- Periodic access and configuration reviews.

These safeguards represent proposed security requirements. Their implementation and effectiveness have not yet been assessed.

### 5.8 Boundary Validation Evidence

| Evidence ID | Evidence Requirement | Responsible Role | Status |
|---|---|---|---|
| BND-001 | Approved authorization boundary diagram | System Owner | Not Collected |
| BND-002 | AWS resource inventory | Cloud Security Engineer | Not Collected |
| BND-003 | Microsoft 365 tenant resource inventory | IT Infrastructure Manager | Not Collected |
| BND-004 | Network architecture and segmentation diagram | Cloud Security Engineer | Not Collected |
| BND-005 | External system connection inventory | ISSO | Not Collected |
| BND-006 | Information flow diagram | System Owner | Not Collected |
| BND-007 | Cloud shared responsibility documentation | GRC Analyst | Not Collected |
| BND-008 | Inherited control documentation and assurance evidence | ISSO | Not Collected |
| BND-009 | Boundary review and approval record | System Owner | Pending |

Evidence must be reviewed for relevance, accuracy, completeness, and applicability to the defined authorization boundary.

### 5.9 Authorization Boundary Change Management

The authorization boundary must be reviewed periodically and following significant system changes.

Examples of changes requiring review include:

- Introduction of new cloud services.
- Deployment of new applications or databases.
- Establishment of external system connections.
- Changes to sensitive information processing.
- Significant network architecture changes.
- Changes to cloud service providers.
- Changes to security control responsibilities.
- Changes affecting the system security categorization.

Proposed boundary changes must be documented, evaluated for security impact, and reviewed by appropriate stakeholders.

Approved changes must be reflected in the SSP, system inventory, architecture diagrams, risk register, and applicable assessment documentation.

### 5.10 Boundary Review and Approval

| Role | Responsibility | Status |
|---|---|---|
| GRC Analyst | Document the proposed boundary | Draft Complete |
| Cloud Security Engineer | Validate cloud resources and configurations | Pending |
| IT Infrastructure Manager | Validate system components and dependencies | Pending |
| ISSO | Review security scope and control responsibilities | Pending |
| System Owner | Validate system scope and business requirements | Pending |
| Authorizing Official or Designated Representative | Review boundary as part of the authorization process | Pending |

### 5.11 Authorization Boundary Limitations

The authorization boundary described in this section was developed for an educational cybersecurity GRC portfolio project.

All system components, cloud resources, external connections, security configurations, and responsibility allocations are simulated.

No production environment discovery, configuration inspection, evidence validation, or formal boundary approval has been performed.

The proposed authorization boundary does not represent an approved federal authorization boundary or a FedRAMP-authorized cloud environment.

## 6. System Architecture and Data Flow

Pending development.

## 7. System Component Inventory

Pending development.

## 8. System Interconnections

Pending development.

## 9. Security Control Selection

Pending development.

## 10. Security Control Implementation Statements

Pending development.

## 11. Cloud Shared Responsibility Model

Pending development.

## 12. Continuous Monitoring Strategy

Pending development.

## 13. Document Approval and Maintenance

Pending development.

## References

- NIST SP 800-53 Revision 5 — Security and Privacy Controls for Information Systems and Organizations.
- NIST SP 800-53A Revision 5 — Assessing Security and Privacy Controls in Information Systems and Organizations.
- NIST SP 800-37 Revision 2 — Risk Management Framework.
- NIST SP 800-18 Revision 1 — Guide for Developing Security Plans for Federal Information Systems.
- NIST SP 800-53B — Control Baselines for Information Systems and Organizations.
- FIPS 199 — Standards for Security Categorization of Federal Information and Information Systems.
- FIPS 200 — Minimum Security Requirements for Federal Information and Information Systems.
- NIST SP 800-60 Volume I — Guide for Mapping Types of Information and Information Systems to Security Categories.
- NIST SP 800-60 Volume II — Appendices to Guide for Mapping Types of Information and Information Systems to Security Categories.

## Disclaimer

This System Security Plan is an educational cybersecurity GRC portfolio deliverable.

Apex Financial Services and the Apex Financial Information System are fictional. System architecture, organizational roles, information types, and security control implementations are simulated.

This document does not represent an approved federal System Security Plan, FedRAMP authorization package, Authority to Operate, or verified security assessment.

---

End of Draft Document
