# How to use this kit

This file tells a new reader how to adopt the playbook. It is a guide to the documents. It is not a policy, and it is not legal advice.

Read [the README](../README.md) first if you need the short version of what this repository is and is not.

## Adopt the kit in this order

Do the steps in order. A council with no decision rights, and a KPI with no standard behind it, produces meetings rather than governance.

1. **Name who decides.** Start with [RACI and decision rights](01-raci-and-decision-rights.md). Appoint an executive sponsor and a data and AI governance lead. Name data owners for the domains in the first wave. Leave other domains out until those owners exist.
2. **Set the standards.** Adopt the [AI acceptable use standard](03-ai-acceptable-use-standard.md) and the [data classification standard](04-data-classification-standard.md). Send both through legal, privacy, and security review before anyone is asked to follow them. The text here is a starting point for that review.
3. **Open one intake path.** Use [AI use-case intake and risk tiering](02-ai-use-case-intake-and-risk-tiering.md) with the blank [intake form](../templates/ai-use-case-intake.md), the [tier criteria](../templates/risk-tier-criteria.md), and the [exception request](../templates/exception-request.md). Lower-risk uses should be able to finish without waiting for the council. Higher-risk uses should not be able to skip it.
4. **Measure only after the path exists.** Complete a first [maturity self-assessment](05-maturity-assessment.md). Then define local targets in the [KPI catalog](06-kpi-catalog.md). Leave a cell blank until a real source exists. A blank is not a zero.
5. **Run the council on a cadence.** Adopt the [charter](07-governance-council-charter.md), use the [standing agenda](../templates/council-agenda.md), and record every decision in the [decision log](08-decision-log.md).
6. **Manage the change on purpose.** Use the [change management plan](10-change-management-plan.md) so stewards and use-case owners know what they must do differently.
7. **Use the mapping as a mapping.** The [NIST AI RMF mapping](09-nist-ai-rmf-mapping.md) shows where each artifact sits against NIST AI RMF 1.0. It does not attest that the program meets the framework.

## What to tailor

Change these locally. Do not treat the sample wording as mandatory.

- Role titles, so they match the organization chart.
- Which domains are in the first wave.
- The four classification labels, if a scheme already exists. Keep a written map from the old labels to the new ones.
- The boundary between risk tiers. Write the change down and apply it to new intakes. Do not silently re-tier one team.
- Council membership, meeting length, and cadence.
- KPI targets and data-quality thresholds. This kit does not set them.
- Retention periods. Point to the retention schedule. Do not invent periods in the classification standard.

## What not to paste into a production program

Legal, privacy, and security each review the standards, the tier criteria, and the exception path before the organization relies on them.

Also do not:

- Paste an Example Retail Co. illustration into a board paper, a customer commitment, or an audit response.
- Describe the NIST section, or the short ISO/IEC 42001 and NIST CSF 2.0 appendixes, as a certification or a compliance determination.
- Put real personal data, real commercial data, or live credentials into the templates.
- Treat the maturity scale as a certified rating.
- Start production use of a model, agent, or vendor AI feature because a draft intake exists. The approval for that tier has to be recorded first.
- Add code, a catalog product, or a master-data implementation as if v1 included them. Those are out of scope.

## How the files stay in sync

| If you change | Also change |
| --- | --- |
| A role or a RACI letter in document 01 | [templates/raci.csv](../templates/raci.csv) |
| An intake field in document 02 | [templates/ai-use-case-intake.md](../templates/ai-use-case-intake.md) |
| A tier rule | [templates/risk-tier-criteria.md](../templates/risk-tier-criteria.md) |
| An exception field | [templates/exception-request.md](../templates/exception-request.md) |
| A log column in document 08 | [templates/decision-log.csv](../templates/decision-log.csv) |
| A maturity dimension in document 05 | [templates/maturity-scorecard.csv](../templates/maturity-scorecard.csv) |
| A KPI definition in document 06 | [templates/kpi-tracker.csv](../templates/kpi-tracker.csv) |
| The standing agenda in document 07 | [templates/council-agenda.md](../templates/council-agenda.md) |
