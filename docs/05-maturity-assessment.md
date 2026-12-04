# Maturity assessment

This is a self-assessment template for a data and AI governance program. It is not a certified maturity rating, not an audit opinion, and not a score you can compare with another organization as if the scales matched.

Score the program you actually run. Leave a cell blank until you have evidence. Do not copy the illustrative row at the bottom into a report.

The grid to fill in is [templates/maturity-scorecard.csv](../templates/maturity-scorecard.csv). The CSV ships with empty score cells on purpose.

## Scale

The scale is local to this template. A higher number means the practice is more consistently owned and reviewed. It does not mean the organization complies with a framework.

| Level | Name | What you should be able to show |
| --- | --- | --- |
| 1 | Initial | The practice depends on individuals. Little is written. Outcomes change when people change. |
| 2 | Repeatable | Some teams share a habit. It is not the way the rest of the organization works, and a new team would not know to use it. |
| 3 | Defined | A written standard exists. Named roles use it for every domain the council has put in scope. |
| 4 | Managed | The council sees measures for the practice and changes the work when the measures show a gap. |
| 5 | Optimizing | On a cadence the council set, the organization revises or retires the standard based on evidence that it is or is not used. |

Score the current state and the target as integers from 1 to 5. The target is a management choice for the planning horizon the council names. This kit does not set a required target.

The gap is a sentence: what is missing between the current evidence and the target. The remediation is one action, one owner, and the evidence that will show the action happened. A remediation of "improve governance" is not done.

## Dimensions

Score each dimension. Do not award a single blended grade for the whole program. The KPI catalog can count how many dimensions meet their target. That count is a local calculation, and this document does not supply a sample count.

| Dimension | Current state is at least a 3 when |
| --- | --- |
| Framework design | The standards, the tier rules, and the council charter are written, reviewed by legal, privacy, and security, and adopted in the decision log. |
| Decision rights | The RACI names an accountable role for standards, intake, tiering, exceptions, and KPI sign-off, and those people know it. |
| Standards adoption | In-scope teams have acknowledged the current acceptable use standard and the classification standard, and new joiners are pointed at them. |
| Metadata and stewardship | In-scope Confidential and Restricted datasets have a definition, an owner, a steward, a label, and a system of record. |
| Data quality | For datasets that feed Tier 2 or higher AI uses, the owner has stated completeness, accuracy, and timeliness expectations, and the steward runs those checks. |
| AI intake and oversight | Every in-scope production use has one intake, a current tier, a named owner, and the oversight the tier requires. |
| Measurement | The council receives the KPI pack on the agreed cadence, and each reported number has a source. Blank sources are not presented as zero. |
| Change management | Stewards and use-case owners have been trained for the current standards, and the milestone plan has an owner. |

"In scope" means the domains and the uses the council listed. A high score on a pilot, with the rest of the organization untouched, is a 2 on that dimension, not a 4.

## How to run the assessment

1. The governance lead drafts the evidence links. The draft is not the score.
2. Each data owner scores the dimensions that sit in their domain. The governance lead scores framework design, decision rights, measurement, and change management, then the owners challenge those scores.
3. Where two scores differ, write both evidences in the gap column and take the disagreement to the council. Do not average.
4. The council records the agreed current state, target, and remediation in the scorecard and points the decision log at that file.
5. Re-score on the cadence the council sets. The [KPI catalog](06-kpi-catalog.md) uses the new scorecard for the maturity trend. Keep the prior file so the trend has two real assessments behind it.

## What a completed row contains

| Column | Content |
| --- | --- |
| Dimension | One row from the table above. |
| Current state | 1 to 5, or blank. |
| Target | 1 to 5, chosen by the council, or blank if not chosen. |
| Gap | The missing evidence, in one or two sentences. |
| Remediation action | One change, the role that owns it, and the proof you will accept. |
| Evidence | Links or file names. No link, no score above 1. |

## Illustrative row (do not report this)

The following row is illustrative. Example Retail Co. is fictional. These are not measured results. Delete them from any copy you use for a real assessment.

| Field | Illustrative content |
| --- | --- |
| Dimension | AI intake and oversight |
| Current state | 2 |
| Target | 3 |
| Gap | A few teams keep a local form. There is no single register, and two teams use different tier words for the same kind of chatbot. |
| Remediation | The governance lead publishes the tier criteria, opens one intake path, and puts the register on the next council agenda. Proof is the register link in the decision log. |
| Evidence | None. This row is an illustration of the shape, not a finding. |

The matching CSV does not contain this row. Put real scores only in the CSV, after a real self-assessment.

## Related documents

- [How to use this kit](00-how-to-use.md)
- [KPI catalog](06-kpi-catalog.md)
- [Change management plan](10-change-management-plan.md)
- [templates/maturity-scorecard.csv](../templates/maturity-scorecard.csv)
