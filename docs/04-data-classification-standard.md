# Data classification standard

This standard is a practical scheme for labeling data and for handling it once it is labeled. It links the label to stewardship, metadata, quality, sharing, and retention. It is a template. Legal, privacy, and security review it before adoption. It does not claim that a catalog, a master-data product, or any vendor tool is in place.

Labels describe the harm that inappropriate disclosure or use would cause. They do not describe which team is proudest of the dataset.

## Labels

Use these four labels unless the organization already has a scheme. If it does, keep that scheme and write a one-page map into the decision log. Do not run two unlabeled schemes at once.

| Label | Use it when | Illustrative example (fictional) |
| --- | --- | --- |
| Public | The organization intends the information for release outside its walls. | Example Retail Co. publishes store hours on its website. |
| Internal | The information is routine business material and is not meant for the public. Disclosure would be inconvenient, not seriously harmful. | An internal merchandising calendar that lists themes and dates, with no supplier prices and no customer details. |
| Confidential | Disclosure or misuse could harm the organization, a supplier, or a commercial relationship. | A file of supplier unit costs and an unpublished promotion plan. |
| Restricted | Disclosure or misuse could harm a person, or create a serious legal or security exposure. | A payment token, a government identifier, an account credential, or a customer contact record combined with purchase history where the privacy role has marked that combination Restricted. |

The examples are illustrative. Example Retail Co. is fictional. They are not a complete list, and they are not a ruling on any real dataset.

When a collection mixes labels, the whole collection carries the highest label until someone splits it. A spreadsheet with one column of payment tokens is Restricted, even if the other columns are Internal.

If the label is unknown, treat the data as Restricted and ask the data owner. Do not guess a lower label to finish an intake.

## Handling rules

| Rule | Public | Internal | Confidential | Restricted |
| --- | --- | --- | --- | --- |
| Who may access | Anyone | Workforce and contractors with a business need | Named groups the data owner approves | Named individuals, or a named group with extra access control, approved by the data owner and security |
| AI tools | Tools the technology partner allows for public input | Approved tools for Internal data only | Approved tools for Confidential data only, and only after the use has a tier | Approved tools for Restricted data only, named on the intake |
| Storage and sending | Ordinary channels | Organization channels. Not a personal file share | Organization systems approved for Confidential. No personal email and no personal AI account | Systems approved for Restricted. No free-text paste into a general tool. No removable copy without security approval |
| Display | May be published | Do not publish | Mask in broad reports. Show detail to the named group | Mask by default. Show the full value only to the role that must act |
| Printing and downloads | Allowed | Allowed for the business need | Discouraged. The owner may forbid download | Off unless security and the owner allow a specific download |

"Approved tool" means the technology partner and security have agreed the tool may hold that label. A vendor's marketing description is not an approval.

## Stewardship

Every Confidential dataset and every Restricted dataset has a named data owner and a named data steward before an AI use at Tier 2 or above may rely on it. Internal datasets that feed a shared report or a model also get an owner. Public pages still have an owner for corrections, which may be the team that publishes them.

| Role | Duty under this standard |
| --- | --- |
| Data owner | Sets the label, approves sharing for a purpose, and decides whether quality is fit for that purpose. |
| Data steward | Records the definition and the label, triages issues, and runs the checks the owner has agreed. Escalates a label they believe is wrong. Does not change the label alone. |
| Use-case owner | Asks for the label. Does not downgrade it. Stops using the data if the owner withdraws permission. |
| Governance lead | Keeps the owner list current for in-scope domains and will not record a Tier 2 or higher approval without an owner for each Confidential or Restricted source. |

The RACI for these duties is in [RACI and decision rights](01-raci-and-decision-rights.md).

## Metadata

For each in-scope dataset, record four facts. A shared spreadsheet is enough for v1. This standard does not require a data catalog product.

| Fact | What good looks like |
| --- | --- |
| Business definition | One paragraph a new analyst can apply. Name what is in, and what is out. |
| Owner and steward | Roles filled by named people in the local roster. |
| Label | One of the four labels, with the date and the owner who confirmed it. |
| System of record | The system people correct when the value is wrong. Copies are not the system of record. |

If a fact is missing, the dataset can still exist. It cannot be the sole basis for a Tier 2 or higher AI use until the fact is filled in.

## Master data and reference data

Master data and reference data are a knowledge area in this kit, and they are a future control point. They are not a claim that a master-data application is running.

- Master data is the shared identity of a core thing the organization agrees on. Illustrative list for Example Retail Co.: product, store location, supplier, and customer. These identities are fictional examples of categories, not a live record layout.
- Reference data is the agreed code set those records point to. Illustrative list: color, size, and order status.
- The future control point is a governed list of golden sources: one system of record per master object, an owner, and a rule for how copies stay aligned. Write that list when the owners exist. Do not pretend a slide is the control.
- An AI use that creates a new customer, product, or supplier identifier is a write to master data. The technology partner and the data owner both review it. It is not a Tier 1 assistive draft.

## Data quality

The owner states what "fit for this use" means before a Tier 2 or higher AI use depends on the data. This standard uses three example dimensions. It does not set numeric thresholds. The council sets thresholds per dataset, or it records that no threshold exists yet.

| Dimension | Question the owner answers |
| --- | --- |
| Completeness | Which fields must be populated for this use, and what happens when they are blank? |
| Accuracy | Which source is treated as right, and how will a mismatch be found? |
| Timeliness | By when must the data be available, and what happens if it is late? |

The steward runs the check the owner describes. The formulas used in reporting sit in the [KPI catalog](06-kpi-catalog.md). A use-case owner who cannot get an answer does not invent a threshold in the intake. They mark quality expectations as not yet agreed, which blocks Tier 2 and above until the owner agrees.

## Sharing

- Share the lowest label that still meets the purpose. Do not send Restricted detail to answer an Internal question.
- Record the purpose, the recipient, the label, and the date. A row in the same store as the decision log is enough.
- Sharing stops when the purpose ends. The owner, or the governance lead on the owner's request, revokes access.
- A vendor that receives Confidential or Restricted data is a Tier 3 pattern under the [tier rules](02-ai-use-case-intake-and-risk-tiering.md), even if the business question feels routine.
- Aggregates can still be sensitive. If a small group can be singled out, the privacy role confirms the label before the aggregate is treated as Public or Internal.

## Retention

This standard does not set retention periods. Point each dataset at the organization's retention schedule. Legal confirms the period. If no schedule exists, say so in the metadata and do not invent a number of years in this document. Deletion and legal hold follow that schedule and the legal role's instruction. An AI tool's chat history is subject to the same label and the same schedule as the data people pasted into it.

## Illustrative labeling note (not a ruling)

Example Retail Co. is fictional. This note is illustrative.

A buyer exports weekly unit sales and on-hand units for a reorder suggestion. The extract has no customer name and no payment data. The data owner labels it Confidential because it would help a competitor. The use-case owner does not relabel it Internal so a general writing tool will accept the file. The reorder use stays on the Tier 2 path described in the intake document. The writing-tool shortcut is a disallowed use under the [acceptable use standard](03-ai-acceptable-use-standard.md).

## Related documents

- [AI acceptable use standard](03-ai-acceptable-use-standard.md)
- [AI use-case intake and risk tiering](02-ai-use-case-intake-and-risk-tiering.md)
- [KPI catalog](06-kpi-catalog.md)
- [Maturity assessment](05-maturity-assessment.md)
