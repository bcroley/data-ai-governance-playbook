# KPI catalog

This catalog defines a small set of measures for the governance program. Each measure has an owner, a cadence, and a path to the council. The formulas say how to compute a number from local records. They are not results. This repository does not include a baseline, a target percentage, or a sample period.

Enter values only in [templates/kpi-tracker.csv](../templates/kpi-tracker.csv), and only when the source exists. Leave `period` and `value` blank until then. Do not convert a blank to zero. Do not copy a number from a vendor brochure into the tracker.

Targets are a council decision. Where this catalog says the kit sets no target, it means that. Write the target in the decision log when you choose one.

The governance lead prepares the pack. The executive sponsor signs off the pack through the council, as in the [RACI](01-raci-and-decision-rights.md). A measure with no source is reported as "not available", with the reason, and still appears on the agenda so the gap stays visible.

## 1. Governance maturity trend

| Item | Definition |
| --- | --- |
| Question | Is the self-assessment moving toward the targets the council set? |
| Formula | From the current [scorecard](../templates/maturity-scorecard.csv), count the dimensions whose current state is a number and is greater than or equal to that dimension's target. Divide nothing. Report the count, the number of dimensions that have both a current state and a target, and the list of dimensions below target. |
| What not to do | Do not average the eight levels unless the council records that an average is the measure they want. Do not score a dimension from memory to fill the pack. |
| Owner | Data and AI governance lead |
| Cadence | The same cadence as the reassessment. Suggested default: quarterly. The council confirms the cadence. |
| Path | Council agenda, KPI review |
| Source | Two or more saved scorecards. One scorecard can support a level report. A trend needs a prior scorecard. |

## 2. Roadmap milestone completion

| Item | Definition |
| --- | --- |
| Question | Did the change plan finish the milestones that were due? |
| Formula | From the milestone list in the [change management plan](10-change-management-plan.md), count milestones whose due date falls in the period and whose evidence is linked. Divide by the count of milestones whose due date falls in the period. A milestone with a blank due date is not due and stays out of both counts. A milestone is not complete early in the numerator unless the council brought the due date forward in the log. |
| What not to do | Do not count a kickoff as completion. The evidence column defines done. |
| Owner | Data and AI governance lead |
| Cadence | Monthly |
| Path | Council agenda, KPI review |
| Source | The milestone list and the decision-log links |

## 3. Standard adoption

| Item | Definition |
| --- | --- |
| Question | Have in-scope teams acknowledged the current standards? |
| Formula | Count teams that have a recorded acknowledgement of the current [acceptable use standard](03-ai-acceptable-use-standard.md) and the current [classification standard](04-data-classification-standard.md). Divide by the count of teams on the in-scope list. The council names that list before the first report. An acknowledgement of an older version does not count after the standard changes. |
| What not to do | This kit sets no target percentage. Do not treat a leadership email as a team acknowledgement unless the log says that is the method. |
| Owner | Data and AI governance lead |
| Cadence | Monthly until the council says adoption has stabilized, then quarterly |
| Path | Council agenda, KPI review |
| Source | Acknowledgement register kept with the decision log |

## 4. Data quality

These are example measures, not a full quality program. Report them only for a named dataset, a named rule, and a named period. The data owner is accountable. The steward computes the figure. The governance lead will not accept a Tier 2 or higher AI use as "covered" by a quality slide that names no dataset.

### Completeness

Count the required fields that are populated on the records in scope. Divide by the count of required fields across those records. The owner names the required fields in writing. Blank fields count against completeness. Fields the owner did not require stay out of both counts.

### Accuracy

Count the records that match the agreed reference, among the records actually checked. Divide by the count of records checked. The owner names the reference and the check. Do not report a check that did not run as 100 percent.

### Timeliness

Count the records or files that were available by the agreed time. Divide by the count expected in the period. The owner names the clock time and the expected count. A late file that arrives before the council meets is still late for this measure.

| Item | Definition |
| --- | --- |
| Owner | Data owner for that dataset. Steward calculates. |
| Cadence | Monthly for datasets that feed a Tier 2 or higher AI use. Other datasets use the cadence the owner sets. |
| Path | Council agenda when the dataset feeds an in-scope AI use or when the owner escalates a miss |
| Source | The check output the steward can reopen. Paste the fraction inputs in the tracker notes, not only a rounded display. |

Thresholds are local. Leave them blank in the tracker until the owner and the council record one. A miss against a blank threshold is reported as the fraction, without a red or green label.

## 5. Intake cycle time

| Item | Definition |
| --- | --- |
| Question | How long did a complete intake wait for a recorded tier decision? |
| Formula | For each intake that received a tier decision in the period, take the decision date minus the date the governance lead marked the intake complete. Report the median of those day counts, the count of intakes in that median, and the count of complete intakes still waiting. Incomplete drafts are a separate count. They do not enter the median. |
| What not to do | This kit sets no target number of days. Do not start the clock on the first email if required fields were empty. |
| Owner | Data and AI governance lead |
| Cadence | Monthly |
| Path | Council agenda, KPI review |
| Source | Intake register |

The median is the middle value when the day counts are ordered. If the count is even, report both middle values. Do not invent a percentile beyond the median unless the council adds it.

## 6. Exception aging

| Item | Definition |
| --- | --- |
| Question | Which exceptions are past expiry, and which will expire before the next council? |
| Formula | From the decision log, select rows whose type is exception and whose status is open. Split them into past expiry (expiry date is before the report date) and due before the next council date. Report both counts. For past-expiry rows, also report the oldest expiry date. Aging for a past-expiry row is the report date minus the expiry date, in days. |
| What not to do | Do not close an exception by letting it age off the slide. Closure follows the [decision log](08-decision-log.md). |
| Owner | Data and AI governance lead |
| Cadence | Every council meeting |
| Path | Council agenda, exceptions |
| Source | Decision log |

## 7. Responsible AI effectiveness

| Item | Definition |
| --- | --- |
| Question | What share of in-use AI cases have a current risk tier, a named owner, and a review that is not past due? |
| Formula | The council defines which cases are "in use". Suggested default: any model, agent, or vendor AI feature that reached production and has not been recorded as retired. A case counts in the numerator only when all three are true on the report date: a risk tier recorded against the current tier criteria, a named use-case owner, and a review date that is on or after the report date. Divide that count by the count of in-use cases. A case missing any one of the three is in the denominator only. |
| What not to do | Do not drop unknown cases from the denominator. An unknown case is a miss. This kit sets no target percentage. This measure is not a bias test, a security test, or a statement that the cases are safe. |
| Owner | Data and AI governance lead |
| Cadence | Monthly |
| Path | Council agenda, KPI review |
| Source | The use-case register |

Harmful-bias evaluation, security testing, and privacy review are separate evidence on the intake for the tiers that require them. They are not hidden inside this percentage. v1 does not define a bias rate, because this kit does not define a test method or a population. If the council later specifies a test, add a new KPI in the log rather than overloading this one.

## Reporting rules

- Show the numerator and the denominator next to any percentage.
- Name the period in dates.
- Keep the prior period's tracker row. Do not overwrite it.
- The illustrative text in other documents is not a source.
- When a measure is not available, the slide says why and who will close the gap. It does not borrow a number.

## Related documents

- [Maturity assessment](05-maturity-assessment.md)
- [Decision log](08-decision-log.md)
- [Governance council charter](07-governance-council-charter.md)
- [templates/kpi-tracker.csv](../templates/kpi-tracker.csv)
