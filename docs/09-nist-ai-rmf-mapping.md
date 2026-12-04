# NIST AI RMF mapping

**This document is a mapping.** It shows where the artifacts in this playbook sit relative to the NIST AI Risk Management Framework (AI RMF) 1.0 Core, and relative to the seven characteristics of trustworthy AI described in that framework. It is not a NIST certification, not an attestation, not an audit opinion, and not a statement that an organization complies with the NIST AI RMF. Using the playbook does not mean NIST has reviewed or endorsed the program.

The mapping is to the Core functions and the characteristics as named in NIST AI RMF 1.0. It does not reproduce the framework text. Where an artifact only partly relates to a function, the table says partial. A partial map is not a gap analysis with a score.

Names used below, as mapping labels only:

- Core functions: GOVERN, MAP, MEASURE, MANAGE.
- Characteristics: valid and reliable; safe; secure and resilient; accountable and transparent; explainable and interpretable; privacy-enhanced; fair with harmful bias managed.

## How to read a row

| Coverage word | Meaning in this file |
| --- | --- |
| Direct | The artifact's job is the same job as that function or characteristic, at the level of a governance operating model. |
| Partial | The artifact supplies one input, and the function or characteristic needs more than this kit contains. |
| None in v1 | This kit does not provide an artifact for that item. The absence is intentional, not a hidden control. |

## Mapping to the four Core functions

| Playbook artifact | GOVERN | MAP | MEASURE | MANAGE |
| --- | --- | --- | --- | --- |
| [RACI and decision rights](01-raci-and-decision-rights.md) | Direct. Names who is accountable. | Partial. Clarifies which role confirms context such as data class. | None in v1. | Partial. Defines who may accept an exception and who may pause a use. |
| [AI acceptable use standard](03-ai-acceptable-use-standard.md) | Direct. States allowed and disallowed use. | Partial. Tells teams which facts to surface before use. | None in v1. | Direct. States when to stop and when to escalate. |
| [Data classification standard](04-data-classification-standard.md) | Partial. Sets a policy-level handling rule. | Direct. Makes data context explicit for a use. | Partial. Asks owners to state quality expectations. It does not compute them. | Partial. Sharing and pause rules are a response. |
| [Intake and risk tiering](02-ai-use-case-intake-and-risk-tiering.md) | Partial. The path is a governance process. | Direct. Captures purpose, users, data, and oversight, and assigns a tier. | Partial. Sets the evidence each tier must hold. It does not test a model. | Direct. Routes high-risk use to a decision before production, and defines exceptions. |
| [Maturity assessment](05-maturity-assessment.md) | Partial. Scores whether governance practices exist. | None in v1. | Direct. A self-assessment method. Not a certified score. | Partial. Each gap has a remediation action. |
| [KPI catalog](06-kpi-catalog.md) | Partial. Reporting is a governance activity. | None in v1. | Direct. Defines measures and formulas. Contains no results. | Partial. Exception aging and the effectiveness measure show where to intervene. |
| [Council charter](07-governance-council-charter.md) | Direct. A decision forum with membership and cadence. | Partial. The agenda forces context into the room. | Partial. The agenda includes the KPI review. | Direct. The council decides the high-tier items and the disputes escalated to it. |
| [Decision log](08-decision-log.md) | Direct. Records accountability for each decision. | Partial. Options considered preserve context. | Partial. Follow-up dates make review possible. | Direct. Exceptions, refusals, pauses, and reopenings are managed here. |
| [Change management plan](10-change-management-plan.md) | Partial. Adoption is part of making governance real. | None in v1. | Partial. Milestones can be counted once dates exist. | Partial. Training and the pause path support response. |
| Templates (intake, tier criteria, exception, agenda, trackers, RACI) | Partial. They make the GOVERN artifacts usable. | Direct for the intake and the tier criteria. | Direct for the scorecard and the KPI tracker, as empty instruments. | Direct for the exception form and the decision log. |

Reading across a function:

- **GOVERN** is carried mainly by decision rights, the acceptable use standard, the council, and the log.
- **MAP** is carried mainly by intake, tier criteria, and classification.
- **MEASURE** is carried mainly by the maturity scorecard and the KPI catalog. Both are empty of results until the organization fills them from its own records. This kit does not define model-evaluation tests, red-team methods, or statistical bias tests.
- **MANAGE** is carried mainly by the tier approval path, the exception path, the pause rule, and the log.

## Mapping to the seven characteristics

| Characteristic | Where this kit touches it | Coverage | What v1 does not do |
| --- | --- | --- | --- |
| Valid and reliable | Intake asks for purpose and oversight. Data quality expectations are required before Tier 2 and above. The reviewer must be able to reject the output. | Partial | No test protocol, no accuracy target, no monitoring design for a model. |
| Safe | Tier 4 includes safety impact and physical-world effect as triggers that block unapproved production use. | Partial | No hazard analysis method and no safety case template. |
| Secure and resilient | Classification handling rules, the disallowed use of unapproved tools, and the security consult on new tools and on higher tiers. | Partial | No security control catalog and no resilience test. |
| Accountable and transparent | Named owners, a single approver per RACI row, the decision log, and the customer-disclosure default in the acceptable use standard. | Direct at the governance layer | No public transparency report and no requirement for a technical model card. |
| Explainable and interpretable | The oversight rule requires the reviewer to have enough context to reject an output. Tier 3 and Tier 4 evidence includes consult notes. | Partial | No explainability technique and no interpretability standard. |
| Privacy-enhanced | Privacy consult when a person is affected or the data class requires it. Restricted and Confidential handling. Minimum-data sharing rule. | Partial | No privacy impact method, and no claim about any privacy law. |
| Fair, with harmful bias managed | Intake asks whether the use changes an outcome for a person. Those uses cannot stay in Tier 1. The effectiveness KPI refuses to pretend it is a bias test. | Partial | No fairness metric, no population definition, and no bias-test procedure. Add one only when the council specifies the test. |

A "direct" cell at the governance layer means the operating model has a place to put the decision. It does not mean a given model is valid, safe, secure, explainable, private, or fair.

## Optional appendix A: ISO/IEC 42001 themes (mapping only)

**This appendix is a mapping.** It is not an ISO/IEC 42001 certification, not a statement of conformity, and not an implementation of an AI management system.

| Theme named for this mapping | Playbook artifact that relates to it | Coverage |
| --- | --- | --- |
| AI management system | The kit is a document operating model: roles, standards, intake, council, log, measures, and change. It is not a full management system. | Partial |
| AI policy | The acceptable use standard is a standard, and the charter says it is not a full legal policy until legal, privacy, and security review it. | Partial |
| Risk and impact assessment | Tier criteria and the intake are a screening method. They are not a complete impact assessment. | Partial |
| Lifecycle | Intake covers new use and material change, including the move to production and a later change in oversight. Retirement is a logged decision. Design, training, and decommission procedures are not in v1. | Partial |
| Third-party AI | Vendor features use the same intake. New vendors and vendor handling of Confidential or Restricted data change the tier and the consults. Contract review stays with legal. | Partial |

## Optional appendix B: NIST CSF 2.0 Govern (mapping only)

**This appendix is a mapping.** It is not a NIST Cybersecurity Framework certification and not a statement that the Govern function is implemented.

NIST CSF 2.0 includes a Govern function. At the level of this playbook, the following artifacts are the ones that relate to organizational oversight of cybersecurity-relevant decisions inside the AI and data program:

| Govern concern, stated in plain language | Related artifact | Coverage |
| --- | --- | --- |
| Roles and accountability for how the organization oversees risk | RACI, council charter | Partial. Limited to data and AI governance decisions in this kit. |
| Policy for acceptable use of AI and for data handling | Acceptable use standard, classification standard | Partial. Pending legal, privacy, and security review. |
| Oversight of supplier and platform use | Intake tier rules for vendors and tools, technology partner decision rights | Partial. No supplier-risk methodology. |
| Review and improvement of the oversight process | Maturity scorecard, KPI pack, council cadence, change plan | Partial. Instruments only, until local results exist. |

This appendix does not map the CSF Identify, Protect, Detect, Respond, or Recover functions. Those are out of scope for v1.

## Related documents

- [How to use this kit](00-how-to-use.md)
- [AI use-case intake and risk tiering](02-ai-use-case-intake-and-risk-tiering.md)
- [KPI catalog](06-kpi-catalog.md)
