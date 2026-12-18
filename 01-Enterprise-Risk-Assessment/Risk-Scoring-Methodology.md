
# Risk Scoring Methodology
## Apex Financial Services

**Project:** Enterprise Cybersecurity Risk Assessment  
**Framework Reference:** NIST Cybersecurity Framework 2.0  
**Assessment Type:** Enterprise Cybersecurity Risk Assessment  
**Document Status:** Draft - Educational Simulation

---

## 1. Purpose

The purpose of this methodology is to establish a consistent and repeatable process for identifying, analyzing, evaluating, and prioritizing cybersecurity risks.

This methodology provides a standardized approach for evaluating risk likelihood, business impact, inherent risk, and residual risk.

## 2. Scope

This methodology applies to the fictional Apex Financial Services organization and covers:

- Cloud infrastructure
- Identity and access management
- Customer information systems
- Network security
- Employee endpoints
- Third-party service providers
- Security monitoring
- Incident response
- Business continuity

## 3. Risk Assessment Methodology

The assessment uses a qualitative and semi-quantitative 5 x 5 risk scoring model.

Risk is calculated using:

Risk Score = Likelihood x Impact

Each factor receives a numerical value from 1 through 5.

## 4. Likelihood Definitions

| Score | Rating | Definition |
|---|---|---|
| 1 | Rare | Extremely unlikely to occur |
| 2 | Unlikely | Could occur under unusual circumstances |
| 3 | Possible | May occur at some point |
| 4 | Likely | Expected to occur in many circumstances |
| 5 | Almost Certain | Expected to occur frequently or imminently |

## 5. Impact Definitions

| Score | Rating | Definition |
|---|---|---|
| 1 | Negligible | Minimal business disruption |
| 2 | Minor | Limited operational impact |
| 3 | Moderate | Noticeable business disruption |
| 4 | Major | Significant financial or operational impact |
| 5 | Severe | Major financial loss, sensitive data exposure, or substantial business disruption |

Impact should consider:

- Financial loss
- Regulatory and legal exposure
- Customer impact
- Operational disruption
- Reputational damage
- Confidentiality, integrity, and availability

## 6. Risk Rating Classification

| Risk Score | Risk Level | Recommended Action |
|---|---|---|
| 1-4 | Low | Monitor and maintain existing controls |
| 5-9 | Moderate | Evaluate improvements and monitor |
| 10-16 | High | Develop and prioritize mitigation |
| 17-25 | Critical | Escalate promptly and prioritize treatment |

## 7. Inherent Risk

Inherent risk represents the level of exposure before considering the effectiveness of existing controls.

Formula:

Inherent Risk = Inherent Likelihood x Inherent Impact

## 8. Residual Risk

Residual risk represents the remaining exposure after considering existing controls and their assessed effectiveness.

Formula:

Residual Risk = Residual Likelihood x Residual Impact

Residual risk ratings must be supported by evidence of control design and operating effectiveness.

For this educational assessment, residual ratings are preliminary estimates and are not verified control-testing results.

## 9. Risk Treatment Strategies

The organization may select one of four risk treatment approaches:

### Mitigate
Implement additional controls to reduce likelihood or impact.

### Avoid
Discontinue the activity creating unacceptable risk.

### Transfer
Transfer or share financial consequences through contractual arrangements or insurance, while recognizing that accountability may remain.

### Accept
Formally acknowledge and approve the remaining risk within established authority.

## 10. Risk Acceptance and Escalation

Proposed governance thresholds:

- Critical: Immediate escalation to executive management.
- High: Escalation to the designated risk owner and senior management.
- Moderate: Documented treatment or acceptance decision.
- Low: Routine monitoring.

No risk is considered formally accepted solely because it has been assigned a rating. Acceptance must be documented and approved by an authorized risk owner or management representative.

## 11. Risk Review Frequency

Proposed review schedule:

| Risk Level | Review Frequency |
|---|---|
| Critical | Monthly or upon significant change |
| High | Quarterly |
| Moderate | Semiannually |
| Low | Annually |

Risks should also be reassessed following major incidents, infrastructure changes, significant vulnerabilities, or changes in business operations.

## 12. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| GRC Analyst | Conduct assessments and maintain risk register |
| IT Security Manager | Review security risks and controls |
| Risk Owner | Own risk treatment and remediation |
| Executive Management | Approve risk acceptance and strategic decisions |
| Internal Audit | Independently evaluate governance and controls |

## 13. Framework Alignment

This methodology references:

- NIST Cybersecurity Framework 2.0
- NIST SP 800-30: Guide for Conducting Risk Assessments
- NIST SP 800-37: Risk Management Framework
- ISO/IEC 27001:2022

## 14. Conclusion

This methodology establishes a consistent process for evaluating cybersecurity risk exposure, prioritizing corrective actions, and supporting informed management decisions.

The risk assessment should be reviewed and updated periodically to reflect changes in threats, technology, business operations, and the organization's risk environment.

---

**Document Owner:** GRC Analyst  
**Organization:** Apex Financial Services  
**Classification:** Educational Simulation
Add Enterprise Risk Scoring Methodology
