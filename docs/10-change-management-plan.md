# Change management plan

This plan describes how the governance operating model lands in the organization: who is affected, what they hear, what they practice, and how you know a milestone is done. It is a template method for this program. It is not a certification in a change-management method, and it is not an IT service-management certification.

Dates, owners' names, and status cells ship blank. Fill them from the program you are running. Do not backfill them with hypothetical progress.

## Outcome

The change is done, for the first wave, when all of the following are true and linked from the [decision log](08-decision-log.md):

- The sponsor and the governance lead are named, and in-scope data owners are named.
- Legal, privacy, and security have reviewed the two standards and the tier criteria.
- New production AI use is coming through one intake path.
- The council has met and adopted the charter in the log.
- Stewards and use-case owners in the first wave have been shown the forms they must use.
- The maturity scorecard and the KPI tracker contain local entries or an explicit "not available", and contain no illustrative rows.

Until then the playbook is a proposal, even if the files are published.

## Stakeholder map

Fill the named person locally. The stakes below are the template's assumptions, written so you can correct them.

| Stakeholder | What changes for them | What they need to do | Channel |
| --- | --- | --- | --- |
| Executive sponsor | Their name is on Tier 3 and Tier 4 decisions and on the standards. | Chair the council and refuse undocumented approvals. | Council, plus a short note from the governance lead before the first meeting. |
| Data and AI governance lead | They run the path, the log, and the pack. | Return incomplete intakes. Pause unapproved production use. | Direct responsibility. This plan is their checklist. |
| Data owners | Their label and their fitness-for-use call become visible. | Confirm classes and quality expectations for in-scope data. | Working session, then council when a dispute is escalated. |
| Data stewards | A definition, a label, and agreed checks become part of the job. | Attend the steward session. Escalate wrong labels. Do not invent a class. | Training session and the classification standard. |
| AI use-case owners | A repeated or production use needs an intake, a tier, and an owner. | File the intake before relying on the output. Stop at expiry. | Training session, office hours, and the intake form. |
| Legal, privacy, security, risk | Consults become scheduled inputs, not late surprises. | Review the standards once, then review the uses the tier sends them. | Review comments on the standards, then council papers. |
| Technology partner | The approved-tool list becomes a decision, not a rumor. | Publish the list by data class, with security. | The list itself, linked from the log. |
| Teams in the first wave | Local habits give way to the standard where they conflict. | Acknowledge the current standards. | The acknowledgement register used for the adoption KPI. |
| Teams out of scope | Nothing yet, except that they should not start a shadow path. | Know who to call if they are about to rely on an AI tool. | A short notice that names the governance lead. |

People outside the first wave are informed, not trained, until their domain is in scope. Pulling everyone into training before the path works creates a launch with nowhere to send an intake.

## Communication

Each message says four things: what is changing, why, what the reader must do differently, and where to ask a question. A message that only says governance matters does not belong in this plan.

| When | Audience | Content | Owner |
| --- | --- | --- | --- |
| Before the standards are final | Legal, privacy, security, data owners | The draft standards and tier criteria, with a review question: what would you refuse to stand behind? | Governance lead |
| When the charter is adopted | First-wave teams and council members | The path is open. Production use needs a recorded tier. Here is the intake link and the office-hour time. | Sponsor, sent by the governance lead |
| When a use is paused | That use-case owner and their leader | What was paused, which rule applies, and the next decision date. No blame language. The fact and the next step. | Governance lead |
| When an exception is close to expiry | The use-case owner | The expiry date and the choices: return to the standard, stop, or file a new request. | Governance lead |
| After the first council cycle | Council | What was logged, what is open, and which milestone moved. Counts come from the log, or the report says the log is not in use yet. | Governance lead |

Do not announce a KPI target in these messages until the council has set one. The catalog ships without targets.

## Training

Training here means a working session plus the template the person will fill in. It is not a course catalog, and completing it is not a professional certification.

**Stewards**

- Walk one fictional dataset through Public, Internal, Confidential, and Restricted, then discard the fiction.
- Practice writing a definition, a label, an owner, and a system of record.
- Practice the escalation when a use-case owner wants a lower label.
- Leave with the classification standard and the name of their data owner.

**Use-case owners**

- Complete the intake form for a fictional use, then throw that form away.
- Apply the tier criteria to the four illustrative stories in [templates/risk-tier-criteria.md](../templates/risk-tier-criteria.md) and compare answers. Those stories are illustrations, not a scored exam.
- Walk an exception through to an expiry and show that the use stops.
- Leave with the acceptable use standard and the intake link.

**Council members**

- Read the charter and the RACI before the first meeting. The first meeting's first decision is adoption, if they are ready, or a dated list of objections if they are not.
- Practice logging one decision in the empty log format, marked so it cannot be mistaken for a live row, then delete the practice row.

The governance lead keeps an attendance note for the first-wave sessions. Attendance is evidence for the change milestone. It is not, by itself, the adoption KPI. Adoption is the acknowledgement defined in the [KPI catalog](06-kpi-catalog.md).

## Adoption activities

- Hold office hours after the path opens, while the first real intakes arrive. The governance lead runs them. Questions that change a rule become log items, not verbal waivers.
- Start with a first wave the sponsor can name. A first wave is a list of teams or domains, not a slogan.
- Keep the acknowledgement register next to the decision log.
- After the first full council cycle, the secretariat writes a short retro: which intakes were incomplete, which consult arrived late, and which template field people could not fill. The retro changes the template or the agenda. It does not change a tier for one team in secret.
- When a local habit conflicts with the standard, the standard wins until the council changes the standard. Document the conflict in the log if a team asks for a local exception.

## System and process checklist

v1 changes the process and the records. It does not deploy a platform. For each line, record where the organization will actually do the thing. Leave the "where" blank until that is true.

| Check | Done when | Where (fill locally) |
| --- | --- | --- |
| Intake has one store people can open | A new owner can file without emailing around for the form | |
| The decision log has one store, and edits do not destroy old rows | The secretariat can show a closed row and a reopen row | |
| The approved-tool list exists by data class | Security and the technology partner have both agreed the current list | |
| Classification is visible where stewards already work | At least the in-scope datasets show label, owner, and system of record | |
| Pause is possible | The governance lead knows who can disable a tool or a feature, and that person is named | |
| KPI tracker is not the illustrative documents | Period and value cells are blank or sourced. No example numbers | |
| Illustrative rows are gone from live files | `record_status` of `illustrative` does not remain in the live log | |

If a line has no "where", the milestone that depends on it is not done.

## Dependencies and risks

Track these as program risks, not as a claim that they have occurred. Status stays blank until you review them.

| Id | Dependency or risk | If it is true, what happens | Owner role | Status |
| --- | --- | --- | --- | --- |
| D1 | Legal, privacy, or security review of the standards is not finished | Do not ask teams to follow unpublished rules. Council adoption waits. | Governance lead | |
| D2 | In-scope data owners are not named | Tier 2 and above cannot be approved. Do not substitute the governance lead as the data owner. | Sponsor | |
| D3 | A tool is already in wide use with no tier | The governance lead pauses or excepts it through the written path. Do not grandfather it by silence. | Governance lead | |
| D4 | A local policy conflicts with this standard | The council logs which text wins. Until then the unreviewed local text is not an approval. | Sponsor | |
| D5 | The approved-tool list does not exist | New tools cannot be Tier 1. Security and the technology partner are Consulted. | Technology partner | |
| D6 | Teams paste real data into the templates while practicing | Stop the practice, delete the data from the template store, and follow the security and privacy incident path the organization already has. This plan does not define that incident path. | Governance lead | |

Add rows. Do not delete a risk by clearing the cell. Close it with a log note.

## Milestone plan

Suggested sequence. Target dates are blank on purpose. Status is blank on purpose. A milestone is complete only when its evidence exists. The completion KPI uses these rows and no others, unless the council adds a row in the log.

| Id | Milestone | Evidence that it is done | Depends on | Target date | Status |
| --- | --- | --- | --- | --- | --- |
| M1 | Sponsor, governance lead, and first-wave data owners are named | Roster linked from the decision log | None | | |
| M2 | Legal, privacy, and security have reviewed the acceptable use standard, the classification standard, and the tier criteria | Review notes linked from a decision-log row. Open objections are either resolved or explicitly carried | M1 | | |
| M3 | One intake path is the path the council will accept | Log row, plus the live form location. Illustrative examples are not filed as if they were intakes | M2 | | |
| M4 | First council is held and the charter is adopted or sent back with dated objections | Agenda, roles present, and the log row | M1 | | |
| M5 | First-wave stewards and use-case owners have attended the working session | Attendance note | M3 | | |
| M6 | First maturity self-assessment is entered | Scorecard with local scores or explicit blanks, and no illustrative row presented as a result | M4 | | |
| M7 | First KPI review uses only sourced figures or "not available" | Tracker rows for the period, with notes that name the source or the gap | M6, and a log that can supply exception and intake dates | | |

M4 can happen before M2 if the first decision is "standards are still in review". Do not use that meeting to approve a Tier 3 or Tier 4 use.

## What this plan will not claim

- It will not claim a percentage of people who changed behavior. Measure adoption with the acknowledgement KPI once the register exists.
- It will not claim a tool was configured, because v1 does not configure tools.
- It will not use Example Retail Co. as a case study of success. That name marks fiction.

## Related documents

- [How to use this kit](00-how-to-use.md)
- [Governance council charter](07-governance-council-charter.md)
- [KPI catalog](06-kpi-catalog.md)
- [Maturity assessment](05-maturity-assessment.md)
