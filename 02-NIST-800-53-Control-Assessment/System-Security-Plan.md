# System Security Plan (SSP)

## Apex Financial Information System (AFIS)

**Organization:** Apex Financial Services  
**System Identifier:** AFIS-001  
**Document Version:** 0.1  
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

Pending development.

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
