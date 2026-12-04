# AI use-case intake and risk tiering

This document describes one intake path for a new or materially changed AI use. Models, agents, and vendor AI features all use this path. There is not a side door for a proof of concept that already touches real data.

The path captures purpose, data classes, human oversight, and intended users, then assigns a risk tier. The tier sets the reviews, the evidence, and the approver. Lower-risk uses move with fewer consults. Higher-risk uses get more scrutiny and a council decision. The path ties to the [exception request](../templates/exception-request.md) and to the [council charter](07-governance-council-charter.md).

This is a template operating procedure. It is not a risk acceptance, and it is not a statement that a real use is safe.

## What must come through intake

File one intake for each use, not one intake per model release, unless the release changes one of the items below.

File a new intake, or update the open one, when any of these change:

- The purpose, including a new decision the output will inform.
- A data class, or a new dataset whose class is not yet confirmed.
- The people the use affects, or the population of users.
- Human oversight, including a step that used to require a person and no longer does.
- The vendor, the tool, or the action an agent can take in another system.
- The move from a closed pilot to production.

A person trying a public example on data they invented, in a tool already approved for Internal data, with no plan to rely on the output, does not by itself require a council paper. The moment the output is relied on, repeated as a team practice, or pointed at non-public data, file the intake.

When someone finds a tool already in use with no intake, they file one. Until a tier is recorded, treat that use as not approved for production. If Restricted data may be involved, the governance lead pauses it and the tier row is the full consult, not the obvious-Tier-1 row.

## What the intake captures

Use [templates/ai-use-case-intake.md](../templates/ai-use-case-intake.md). The minimum content is:

| Field | Why it is there |
| --- | --- |
| Use-case name and owner | So the register has a person who can stop the use. |
| Purpose, in one paragraph a reviewer can disagree with | Vague purpose is a Tier 4 trigger. |
| Type: model, agent, vendor feature, or a combination | Agents that can act in another system are not scored as a chatbot. |
| Intended users | Internal, customer, employee, or the public. |
| People affected, if the output changes an outcome for a person | This is what pulls Legal and Privacy into consult. |
| Data classes and datasets | Class comes from the data owner, using the [classification standard](04-data-classification-standard.md). The use-case owner does not pick a lower class to speed the review. |
| Human oversight | Who reviews, what they can change, and whether the system can act before that review. |
| Tool or vendor, and whether it is already approved for those classes | An unapproved tool is a security consult, not a footnote. |
| Desired date and whether anyone is already using it | So a live use is paused or excepted on purpose. |

An intake is complete when every field has an answer or an explicit "none". The governance lead returns incomplete intakes. The cycle-time measure in the [KPI catalog](06-kpi-catalog.md) starts when the intake becomes complete, not when a draft is first saved.

## Tier rules

Full criteria and the illustrative uses sit in [templates/risk-tier-criteria.md](../templates/risk-tier-criteria.md). The summary below is the rule the approver applies. If a use meets a condition of more than one tier, assign the highest tier. Do not average.

### Tier 1, Low

Every condition is true:

- The use is assistive. A person reviews the output before anyone relies on it.
- Data is Public or Internal only, and the data owner is not in doubt.
- The use makes no decision about a person.
- A customer or the public does not receive unreviewed model output as the organization's statement.
- The tool is already approved for that data class. No new vendor.

The governance lead records the tier. Other roles are informed unless a trigger in the [RACI](01-raci-and-decision-rights.md) upgrades the consult.

### Tier 2, Moderate

At least one condition is true, and no Tier 3 or Tier 4 condition is true:

- The use needs Confidential data.
- The output informs a business decision that a person still makes.
- Users are internal, or an external communication is reviewed by a person before it is sent.
- There is a new vendor or tool. It will process only Public or Internal data, it will not train on the organization's content, and security and privacy will review before production.

The governance lead approves. Privacy, security, risk, the data owner, and the technology partner are consulted.

### Tier 3, High

At least one condition is true, and no Tier 4 condition is true:

- The use needs Restricted data.
- Customer-facing or employee-facing output has limited human review.
- The use has a material effect on a customer or an employee, and a person can still override it before the effect is final.
- Confidential data will be processed by a vendor or tool that is not already approved for Confidential data, or a vendor will train on the organization's content. Restricted data is already Tier 3 under the Restricted-data condition.
- An agent can take an action in a system of record, and a person can reverse that action.

The council approves before production. The executive sponsor is accountable. Legal, privacy, security, risk, the data owner, and the technology partner are consulted.

### Tier 4, Critical

Any one condition assigns Tier 4:

- An automated decision about a person, with no meaningful human review before the effect.
- A safety impact, or any physical-world effect.
- Restricted data used broadly, with oversight the risk role judges too weak for the effect.
- The model or agent can change access, payments, credit, employment, or eligibility.
- The purpose is unclear, or the owner cannot name the data classes.

The council approves. The sponsor is accountable. Production stays blocked until the approval is in the decision log, or until a time-bounded Tier 4 exception is granted and has not expired.

## Reviews and evidence by tier

|  | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
| --- | --- | --- | --- | --- |
| Approver | Governance lead | Governance lead | Council, sponsor accountable | Council, sponsor accountable |
| Consults | None beyond the triggers in the RACI | Data owner, steward, privacy, security, risk, technology | Those, plus legal | Those, plus legal |
| Evidence before production | Complete intake, owner, tool name, recorded tier | Tier 1 evidence, plus data-owner confirmation of class, and a written oversight step | Tier 2 evidence, plus consult notes and a review date | Tier 3 evidence, plus options considered, residual risk, compensating control, and a follow-up date |
| Council slot | No | No, unless someone escalates | Yes, before production | Yes, before production |

Evidence is stored where the council can open it from the decision log. This kit does not specify a product for that storage.

## Exceptions

If a use cannot meet the standard yet, and the owner wants to proceed for a limited time, they file an exception. They do not lower the tier to avoid the exception.

- The request states the rule that will not be met, the residual risk, the compensating control, the expiry, and the approver role the RACI requires.
- Tier 1 and Tier 2 exceptions are approved by the governance lead and expire on the date in the log.
- Tier 3 and Tier 4 exceptions are approved by the sponsor through the council.
- On the expiry date the use stops, unless a new decision is recorded. Editing the old expiry is not a new decision.
- A refused approval is not refiled as a lower tier with the same facts.

The form is [templates/exception-request.md](../templates/exception-request.md). The log rules are in [the decision log](08-decision-log.md).

## Illustrative walk-through (not a real intake)

Example Retail Co. is fictional. This walk-through is illustrative. Do not report it as a submitted case.

A buyer wants suggested reorder quantities. The intake says: users are buyers; data is weekly unit sales and on-hand units; the data owner confirms Confidential; the model cannot place an order; a buyer approves every order; the tool is already approved for Confidential data; no customer identifiers; no effect on a person.

No Tier 3 or Tier 4 condition is met. Confidential data meets a Tier 2 condition. The tier is Tier 2. The governance lead approves only after the data owner, privacy, security, risk, and the technology partner have been consulted. The council does not have to hear it unless one of those roles escalates.

If the same model later submits orders with no buyer, the oversight change is a new intake. That fact pattern is no longer Tier 2.

## Related documents

- [RACI and decision rights](01-raci-and-decision-rights.md)
- [AI acceptable use standard](03-ai-acceptable-use-standard.md)
- [Data classification standard](04-data-classification-standard.md)
- [templates/ai-use-case-intake.md](../templates/ai-use-case-intake.md)
- [templates/risk-tier-criteria.md](../templates/risk-tier-criteria.md)
