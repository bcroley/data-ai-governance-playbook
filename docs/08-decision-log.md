# Decision and exception log

This document defines the decision and exception log: what is recorded, how an item closes, and how an item reopens. The log is the record the council and the governance lead rely on. A decision that is not in the log is not a decision of this program.

The column layout is [templates/decision-log.csv](../templates/decision-log.csv). The CSV contains one illustrative row so the shape is visible. That row is marked illustrative. Delete it before the file holds real decisions. Do not present it as history.

The log supports review of what was decided, by whom, and on what follow-up. It is evidence of the program's own decisions. Keeping a log does not certify the organization and does not, by itself, satisfy a regulator or a framework.

## What gets a row

Write a row when any of these happen:

- A standard or the tier criteria are adopted or changed.
- A tier is recorded, including an obvious Tier 1.
- A production use is approved, refused, or paused.
- An exception is requested, granted, refused, or expires.
- The council sign-off of a KPI pack changes a target or accepts a gap.
- A dispute is resolved under the [escalation path](01-raci-and-decision-rights.md).
- A milestone in the [change plan](10-change-management-plan.md) is accepted as done.

Do not log status chatter, draft comments, or a meeting that made no decision. The agenda note can say "no decision".

## Fields

| Column | What to record |
| --- | --- |
| record_status | `illustrative` or `live`. Only `live` rows count in KPIs. |
| id | A stable identifier. Do not reuse an id after close. |
| date | The date the decision was made. Blank only on an illustrative row. |
| type | `decision` or `exception`. |
| summary | The question, in one or two sentences, including the use or standard it concerns. |
| options_considered | The real options, including "do not proceed". A single option means the review was incomplete. Say so if the council chose to proceed anyway. |
| decision | What was decided, including conditions. "Approved" with no conditions text is incomplete when the tier requires conditions. |
| owner_role | The role accountable for follow-up. Name the person in the local roster, not only the role, once the roster exists. |
| risk_tier | Tier 1, Tier 2, Tier 3, Tier 4, or `not applicable` for items that are not a use or an exception. |
| residual_risk | What can still go wrong after the decision. `None identified` is allowed only if the consults actually said that. |
| compensating_control | The control that makes an exception or a condition tolerable. `None` is valid on a refusal. It is not valid on a granted exception. |
| follow_up_date | When the owner must come back. Exceptions use this as the expiry. |
| status | `open`, `closed`, or `reopened`. See below. |
| closed_date | Blank while open. |
| reopen_reason | Blank unless this row reopens an earlier one. |
| related_id | The earlier id, when this row continues or reopens another. |

Dates are the organization's local calendar dates. This template does not require a time of day.

## Status

| Status | Meaning |
| --- | --- |
| open | The decision is in force and the follow-up is not done, or an exception has not reached expiry and has not been closed early. |
| closed | Follow-up is done, or the use stopped, and the evidence is linked. |
| reopened | Do not flip an old row to mean "open again" by editing its decision. Add a new row that references the old id, and set the old row's status to `reopened` only as a pointer. The new row carries the new decision. |

An exception that passes its follow-up date without a new decision stays `open` in the log so [exception aging](06-kpi-catalog.md) can see it. The use itself stops. The log row does not silently become `closed` because the date passed.

## How to close

The secretariat closes a row when all of the following are true:

1. The follow-up condition is met, or the approver for that tier records an explicit waiver as its own decision row.
2. The evidence a reviewer would ask for is linked from the row. A link can be a file path the council can open. This kit does not name a system.
3. For an exception, the use is either back inside the standard, stopped, or covered by a new row with a new expiry.
4. `closed_date` is set, and the decision text is not rewritten. Corrections of a typo are noted in a new row, not by painting over history.

The use-case owner may ask for closure. The secretariat checks the evidence. The approver who was accountable for the original decision confirms closure when the evidence is disputed.

## How to reopen

Reopen when there is a new fact, when an expired exception needs a fresh decision, or when the council votes to reopen. Reopening is a new row:

- `related_id` points at the old id.
- `reopen_reason` says why the old decision is no longer enough.
- The old decision text stays readable.
- The tier is assigned again if the facts changed. Do not inherit a tier that the new facts would raise.

A reopen does not delete the old approval from history. It stops that approval from authorizing the new facts.

## Illustrative row (not a decision)

Example Retail Co. is fictional. This is an illustration of how a refusal looks. It is not an incident and not an approval.

A store associate asks to paste a customer phone number into an unapproved writing tool to draft a callback note. Options considered: use the approved service-desk tool, wait for a Tier 3 review, or grant a same-day exception. The illustrative decision is a refusal. There is no compensating control, because nothing was granted. The phone number stays in the approved system. The matching CSV row uses `record_status` of `illustrative` and an id of `EX-000`. Delete that row before live use.

## How the log is used

**Review.** A later reader can see the date, the options, the decision, the owner, the tier, and the follow-up without interviewing the meeting. That is the audit-ready property this template aims for: the program can show its own decisions. It is not a claim that an auditor has accepted the log, and it is not a control test.

**Delivery reporting.** At each council the secretariat reports three lists, counted from `live` rows only: items still open, items closed since the previous meeting, and exceptions past expiry. The counts come from the log. This document does not supply sample counts. Those three lists are also the source for exception aging and for milestone evidence in the [KPI catalog](06-kpi-catalog.md).

**What the log is not.** It is not a substitute for the intake form, the contract, or the security review notes. It points to them. It is not a place to store the underlying customer or employee data. Summaries stay free of Restricted values. Refer to the dataset by name and label, not by pasting the records.

## Related documents

- [Governance council charter](07-governance-council-charter.md)
- [AI use-case intake and risk tiering](02-ai-use-case-intake-and-risk-tiering.md)
- [KPI catalog](06-kpi-catalog.md)
- [templates/decision-log.csv](../templates/decision-log.csv)
