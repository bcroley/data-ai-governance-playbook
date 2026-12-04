# RACI and decision rights

This document is the accountability model for the playbook. It names roles, the decisions each role makes, and where a conflict or a high-risk exception goes. It is a template. Adopt it by naming real people to the roles, then keep the written RACI and [templates/raci.csv](../templates/raci.csv) identical.

RACI letters mean:

| Letter | Meaning |
| --- | --- |
| R | Responsible. Does the work. |
| A | Accountable. One owner of the outcome. The decision is recorded in this role's name. |
| C | Consulted. Has a review before the decision, with enough time to object. |
| I | Informed. Told after the decision is recorded. |
| A/R | The same role is both accountable and responsible. Used only where splitting the letters would invent a second role. |

A row has one accountable role. Where a cell says A/R, that single role is the one accountable role.

## Roles

| Role | What this role is |
| --- | --- |
| Executive sponsor | A senior leader who chairs the council, unblocks the program, and is accountable for Tier 3 and Tier 4 decisions and for the standards themselves. |
| Data and AI governance lead | Runs the intake path, the decision log, the council secretariat, and the KPI pack. Does not own every dataset and does not approve their own exception. |
| Data owner | Accountable for a domain of data: who may use it, what class it carries, and whether its quality is fit for a stated use. |
| Data steward | Does the day-to-day stewardship the owner assigns: definitions, class labels, issue triage, and quality checks the owner has agreed. |
| AI use-case owner | The business or product owner of one AI use. Answers for purpose, users, oversight, and for stopping the use when the approval says to stop. |
| Legal | Reviews contractual, external-statement, and rights questions. Does not operate the intake queue. |
| Privacy | Reviews uses that touch personal data, new purposes, or new disclosures. |
| Security | Reviews tools, vendors, access, and the handling of Confidential and Restricted data. |
| Risk | Recommends the risk tier when the use is not an obvious Tier 1, and challenges weak oversight. |
| Technology partner | Owns the platform or integration path and the list of tools the organization has approved for each data class. |

One person may hold two roles only when the conflict rule below is still met. The use-case owner does not approve their own Tier 3 or Tier 4 use, and does not grant their own exception.

## Decisions each role makes

These are decision rights, not a description of meetings.

| Role | Decisions this role may make | Decisions this role may not make |
| --- | --- | --- |
| Executive sponsor | Adopt or change a standard. Approve Tier 3 and Tier 4 production use. Grant a Tier 3 or Tier 4 exception. Accept the KPI pack. Break a council deadlock and record why. | Change a recorded data class without the data owner. Approve their own use case. |
| Data and AI governance lead | Record an obvious Tier 1. Approve Tier 1 and Tier 2 use inside the written criteria. Grant a Tier 1 or Tier 2 exception inside the criteria. Return an incomplete intake. Pause a use that has no recorded tier, or an exception past its expiry. | Approve Tier 3 or Tier 4. Change tier criteria without the sponsor. Waive legal, privacy, or security consult when the row says Consulted. |
| Data owner | Confirm or correct the class of data in their domain. Allow or refuse a use of that data for a stated purpose. Accept a quality remediation for that domain. | Approve an AI use that the tier table assigns to the sponsor or the governance lead. |
| Data steward | Maintain the definition, the class label, and the open quality issues the owner has assigned. Escalate a class they believe is wrong. | Change the class, the sharing rule, or the owner. |
| AI use-case owner | Submit the intake. Choose to stop or narrow the use. Accept conditions on a Tier 1 or Tier 2 approval and carry them out. | Assign their own final tier. Start production use before the accountable approver has recorded it. Extend an exception by editing the old row. |
| Legal | Record a legal objection that blocks approval until it is resolved or the sponsor accepts it in the log. Require contract changes before a vendor use proceeds. | Set the data class. Quietly waive a privacy or security objection. |
| Privacy | Record a privacy objection. Require a narrower purpose, a different class handling, or a disclosure change. | Approve production use on behalf of the governance lead or the sponsor. |
| Security | Approve or refuse a tool for a named data class. Record a security condition that blocks production until it is met. | Reclassify data to make a tool fit. |
| Risk | Recommend a tier when the use is not obvious Tier 1. Disagree in writing when oversight does not match the tier. | Override the sponsor on a Tier 3 or Tier 4 decision. The disagreement is an input, and the decision still names the sponsor. |
| Technology partner | Add or remove a tool on the approved list for a class, after security agrees. Refuse an integration that the platform cannot control. | Accept residual risk for the business use. That acceptance sits with the approver for the tier. |

## RACI

The same grid is in [templates/raci.csv](../templates/raci.csv).

| Activity | Sponsor | Gov. lead | Data owner | Steward | Use-case owner | Legal | Privacy | Security | Risk | Technology |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Approve a new or revised standard | A | R | C | C | I | C | C | C | C | C |
| Submit an AI use-case intake | I | A | C | C | R | I | I | I | I | C |
| Record a tier when every Tier 1 condition is met and none is in doubt | I | A/R | I | I | C | I | I | I | I | I |
| Assign a tier in every other case | I | A | C | C | C | C | C | C | R | C |
| Approve Tier 1 production use | I | A | I | I | R | I | I | I | I | I |
| Approve Tier 2 production use | I | A | C | C | R | I | C | C | C | C |
| Approve Tier 3 or Tier 4 production use | A | R | C | I | C | C | C | C | C | C |
| Grant a Tier 1 or Tier 2 exception | I | A | C | I | R | I | C | C | C | C |
| Grant a Tier 3 or Tier 4 exception | A | R | C | I | C | C | C | C | C | C |
| Sign off the KPI pack | A | R | C | C | C | I | I | I | C | I |

Two triggers change a Tier 1 row without a new matrix:

- A new tool or a new vendor moves Security and the technology partner from Informed to Consulted before the tool is used.
- Any effect on a person, any external statement, or any contract moves Legal and Privacy from Informed to Consulted, and the use is no longer obvious Tier 1. Assign the tier on the full row.

Tier definitions sit in [AI use-case intake and risk tiering](02-ai-use-case-intake-and-risk-tiering.md) and in [templates/risk-tier-criteria.md](../templates/risk-tier-criteria.md).

## Escalation

Use this path when roles disagree, or when someone asks to proceed outside the standard. Do not resolve either case by starting production use.

1. The governance lead restates the question as a decision the table already names: data class, tier, approval, or exception.
2. For a Tier 1 or Tier 2 fact question, the governance lead decides against the written criteria and records the options considered. Either party may ask the council to reopen. Reopening follows [the decision log](08-decision-log.md). It does not pause the log entry that already exists.
3. For a Tier 3 or Tier 4 use, a change to a standard, or any exception at Tier 3 or Tier 4, the council decides. The executive sponsor is accountable. The case uses the [standing agenda](../templates/council-agenda.md).
4. If the sponsor is a party to the dispute, the log says so. The sponsor may still decide, and the options considered must include the objection. If the sponsor will not decide, the sponsor escalates to the executive they report to and records that handoff. This template does not name that executive forum.
5. A high-risk exception is time-bounded. The use-case owner files [templates/exception-request.md](../templates/exception-request.md). Only the sponsor can grant it. The governance lead cannot convert a refused Tier 3 or Tier 4 approval into a Tier 1 or Tier 2 exception by rewriting the tier.

Suggested default, which the council confirms at its first meeting: an unresolved dispute waits for the next scheduled council unless the use is already in production or an exception is past its expiry. In those two cases the governance lead pauses the use and the sponsor calls an ad hoc council.

## Worked escalation (illustrative)

This example is illustrative. It is not a recorded decision. Example Retail Co. is fictional.

A merchandising use-case owner wants a reorder model to read a file of supplier unit costs. The data owner says the file is Confidential and is not approved for that vendor tool. The use-case owner says the file is only Internal.

The governance lead does not average the two views. The data owner is the role that confirms the class. The class stays Confidential until the owner changes it. Confidential data is not a Tier 1 condition, so the full tier row applies. The vendor tool is not on the approved list for Confidential data, so the Tier 3 condition for an unapproved tool is met, and Security is Consulted before any production use. If the owner still wants to proceed for a short pilot, that request is a Tier 3 exception. The sponsor is accountable. It is not a quieter Tier 2 intake. The tier, not the urgency, picks the approver.

Delete this story before you use the document as your own procedure. Do not cite it as an incident.

## Related documents

- [How to use this kit](00-how-to-use.md)
- [AI use-case intake and risk tiering](02-ai-use-case-intake-and-risk-tiering.md)
- [Governance council charter](07-governance-council-charter.md)
- [Decision log](08-decision-log.md)
- [templates/raci.csv](../templates/raci.csv)
