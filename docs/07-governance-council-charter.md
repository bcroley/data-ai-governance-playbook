# Governance council charter

This charter sets up a data and AI governance council and the working groups it may create. The council is a working forum for alignment, prioritization, issue resolution, and adoption. It is not a meeting whose purpose is to show slides.

The charter is a template. It takes effect when the executive sponsor records an adoption decision in the [decision log](08-decision-log.md). Until that row exists, this file is a proposal.

## Purpose

The council:

- Adopts and changes the standards and the tier criteria.
- Decides Tier 3 and Tier 4 production use, and exceptions at those tiers.
- Prioritizes which domains and which uses are in scope.
- Resolves disputes the [RACI](01-raci-and-decision-rights.md) sends upward.
- Reviews the KPI pack and the maturity scorecard and assigns remediation owners.
- Checks that decisions in the room match decisions in the log.

The council does not design models, write vendor contracts, or replace legal, privacy, or security review. Those roles consult. The council decides where the RACI says it decides.

## Membership

| Seat | Who | Duty in the room |
| --- | --- | --- |
| Chair | Executive sponsor | Calls the decision, is accountable for Tier 3 and Tier 4 outcomes, and will not close a meeting with an unlogged decision. |
| Secretariat | Data and AI governance lead | Publishes the agenda, checks that papers are complete, writes the log, and reports open items. |
| Standing members | Data owners for in-scope domains, legal, privacy, security, risk, and the technology partner | Come prepared. A consult that was skipped before the meeting is done in the meeting or the item is deferred. It is not waved through. |
| As needed | The AI use-case owner for a case on the agenda | Explains purpose, users, data classes, and oversight. Does not vote on their own exception. |
| As needed | The data steward for a data issue on the agenda | Brings the definition, the label, and the quality evidence. |

Name the people in a roster the secretariat keeps. This charter uses roles so it can be adopted before the roster exists. A standing member who cannot attend sends a delegate who can state that member's position. Silence from an absent member is not consent on a Tier 3 or Tier 4 item. The secretariat defers the item or records the objection as "not heard" and the chair decides whether to proceed. If the chair proceeds, the log says which consult was not heard.

Suggested default size: keep standing membership small enough that the people in the room are the people who can decide. Add a domain owner when that domain enters scope. Remove a standing seat only by a logged decision.

## Decision rights

The council uses the RACI without restating a second, conflicting matrix.

| Topic | Where it is decided |
| --- | --- |
| Standards and tier criteria | Council. Sponsor accountable. |
| Obvious Tier 1, and Tier 1 or Tier 2 approval inside the criteria | Governance lead, outside the meeting. Reported on the agenda so the council can challenge a pattern. |
| Tier 3 or Tier 4 approval | Council. Sponsor accountable. |
| Tier 1 or Tier 2 exception | Governance lead. Reported on the agenda. |
| Tier 3 or Tier 4 exception | Council. Sponsor accountable. |
| KPI pack | Council sign-off. Sponsor accountable. Governance lead prepares it. |
| Data class and fitness for use | Data owner. The council hears it only when the escalation path says so. |

A working group may recommend. It may not approve production use or grant an exception.

## Cadence

Suggested default, confirmed in the adoption decision:

- One regular meeting a month.
- Long enough to decide the items on the agenda. A sixty-minute default is a planning assumption, not a measured optimum. Change it in the log if the agenda does not fit.
- The secretariat issues the [standing agenda](../templates/council-agenda.md) with papers attached in time for members to read them. The council records the actual lead time in its first meeting. Until then, papers that members have not had time to read are deferred, not approved.
- The sponsor calls an ad hoc meeting when a use is already in production without a tier, or when an exception is past its expiry. The governance lead pauses that use in the meantime.

Cancel a regular meeting only by a logged note. Do not cancel the review of past-expiry exceptions. Those are decided asynchronously in the log by the same approver the RACI names, and reported at the next meeting.

## How issues get on the agenda

The secretariat accepts an item from:

- A complete [intake](../templates/ai-use-case-intake.md) that the tier rules send to the council.
- An [exception request](../templates/exception-request.md) at Tier 3 or Tier 4, or an appeal of a Tier 1 or Tier 2 decision.
- A KPI or maturity paper from the governance lead.
- A short issue note: the decision requested, the options, the roles consulted, and the date a delay starts to matter.

Items that do not name a decision are returned. "Awareness" is not an agenda type. Status that needs no decision goes in the pre-read, not in the spoken agenda.

## How a meeting runs

Use the standing agenda:

1. Intake review for items the tier rules assign to the council, plus any Tier 1 or Tier 2 decision a member challenges.
2. Exceptions, including anything past expiry.
3. KPI review, including measures reported as not available.
4. Standard updates.
5. Decisions needed, stated as questions.
6. Confirmation that the log matches what the chair called.

Each decision states the options considered, the choice, the owner, the risk tier when the item is a use or an exception, and the follow-up date. Those fields are defined in the [decision log](08-decision-log.md).

The chair may defer. The chair may not approve by saying the council "generally supported" an item. Support that is not a logged decision has no effect on production use.

## Escalation

Inside the council, the sponsor decides when members disagree, and the log records the disagreement. If the sponsor is the use-case owner or the data owner in the dispute, the log names that conflict. The sponsor may still decide. If the sponsor will not, the sponsor escalates to the executive they report to and records the handoff. This charter does not name that forum and does not create it.

Outside the council, follow the escalation steps in the RACI document. Production use is not a way to finish an argument.

## Working groups

The council may create a working group when a question needs work between meetings. Each group has:

- One question, written so the group knows when it is done.
- One chair, who is not asked to approve their own use.
- Members from the roles the question actually needs.
- A date to report back, on a council agenda.
- No authority to grant an exception, change a standard, or start production use.

The secretariat closes the group on the report-back date unless the council logs an extension. A standing committee with no question is out of scope for this charter. Create one only by amending the charter in the log.

## Records

- Decisions and exceptions go in the decision log before the secretariat sends the note that the meeting is closed.
- Attendance is a list of roles present, not a transcript.
- Papers stay linked from the log row. This charter does not choose a document product.
- The log is the evidence of what was decided. Chat messages are not.

The records support later review of why a use was allowed. They are not, by themselves, a certification or an audit opinion.

## Related documents

- [RACI and decision rights](01-raci-and-decision-rights.md)
- [AI use-case intake and risk tiering](02-ai-use-case-intake-and-risk-tiering.md)
- [Decision log](08-decision-log.md)
- [KPI catalog](06-kpi-catalog.md)
- [templates/council-agenda.md](../templates/council-agenda.md)
