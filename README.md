# Data and AI Governance Playbook

This playbook is a document-only starter kit for an enterprise data and AI governance program. It shows how I would define decision rights and accountability, write usable standards, run a governance council, measure maturity and adoption, and map the work to the NIST AI Risk Management Framework (AI RMF). It is a practical operating model, not a narrative essay.

Framework mappings are labeled as mappings. There is no claim of ISO/IEC 42001, ISO/IEC 27001, NIST, or HIPAA certification or compliance. Nothing in this repository is legal advice, an audit opinion, or a statement that an organization meets a regulation or a standard.

Examples use a fictional organization, Example Retail Co., and invented data elements. Each example is marked illustrative. Do not treat an example as a record from a real program, and do not copy example text into a report as if it were a result.

## How the documents fit together

The operating model is a sequence: decide who decides, set standards, intake and tier AI use, measure maturity and KPIs, run a council, and manage the change so the model is actually used.

| Step | Document | Job in the model |
| --- | --- | --- |
| Start here | [How to use this kit](docs/00-how-to-use.md) | Adoption order, what to tailor, and what needs review before anyone uses it in production |
| Decide who decides | [RACI and decision rights](docs/01-raci-and-decision-rights.md) | Roles, the decisions each role makes, and escalation when people disagree |
| Set standards | [AI acceptable use standard](docs/03-ai-acceptable-use-standard.md) | Allowed use, disallowed use, human oversight, and when to stop |
| Set standards | [Data classification standard](docs/04-data-classification-standard.md) | Labels, handling, stewardship, and sharing rules |
| Intake and tier | [AI use-case intake and risk tiering](docs/02-ai-use-case-intake-and-risk-tiering.md) | One path for models, agents, and vendor AI, with review depth set by tier |
| Measure | [Maturity assessment](docs/05-maturity-assessment.md) | A self-assessment across eight dimensions |
| Measure | [KPI catalog](docs/06-kpi-catalog.md) | A small set of measures, how to compute them, and who reports them |
| Run the council | [Governance council charter](docs/07-governance-council-charter.md) | Membership, cadence, decision rights, and escalation |
| Run the council | [Decision log](docs/08-decision-log.md) | What is recorded, and how an item is closed or reopened |
| Map the work | [NIST AI RMF mapping](docs/09-nist-ai-rmf-mapping.md) | A mapping from these artifacts to NIST AI RMF 1.0. A mapping, not an attestation |
| Land the change | [Change management plan](docs/10-change-management-plan.md) | Stakeholders, communication, training, adoption, and milestones |

Blank forms and trackers live in [templates/](templates/).

## Out of scope for v1

This kit has no code, no dashboard, and no live data catalog. It does not implement a master-data product. It is not a company policy. Using the kit does not make an organization compliant with any framework.

## License

[MIT](LICENSE).
