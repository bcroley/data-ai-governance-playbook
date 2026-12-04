# Risk tier criteria

Apply these criteria with [docs/02-ai-use-case-intake-and-risk-tiering.md](../docs/02-ai-use-case-intake-and-risk-tiering.md). If more than one tier matches, assign the highest. Do not average two tiers. Do not lower a tier to avoid an exception.

The four stories at the end are illustrative. Example Retail Co. is fictional. They are not precedents, not test results, and not a record of uses the organization runs.

## Tier 1, Low

Assign Tier 1 only when **every** line is true.

| # | Condition |
| --- | --- |
| 1.1 | The use is assistive. A person reviews the output before anyone relies on it, and that person can reject it. |
| 1.2 | Every dataset is Public or Internal, and the data owner is not in doubt. |
| 1.3 | The use makes no decision about a person, including a customer, employee, or applicant. |
| 1.4 | A customer or the public does not receive unreviewed model output presented as the organization's statement. |
| 1.5 | The tool is already approved for that data class. There is no new vendor. |
| 1.6 | The system cannot write to another system before the human review. |

Approval: governance lead records the tier. See the RACI for the two triggers that add consults (new tool, or any effect on a person, external statement, or contract). Either trigger means this is not Tier 1.

## Tier 2, Moderate

Assign Tier 2 when **at least one** line is true and **no** Tier 3 or Tier 4 line is true.

| # | Condition |
| --- | --- |
| 2.1 | The use needs Confidential data. |
| 2.2 | The output informs a business decision that a person still makes and can reject. |
| 2.3 | Users are internal, or a person reviews any external communication before it is sent. |
| 2.4 | There is a new vendor or tool. It will process only Public or Internal data, it will not train on the organization's content, and security and privacy will review before production. |

Approval: governance lead, after data owner, steward, privacy, security, risk, and technology consults. Legal is consulted when the use creates a contract, makes an external statement, or affects a person. A reviewed external communication can remain Tier 2 under condition 2.3. If any Tier 3 or Tier 4 condition is also true, assign the higher tier.

## Tier 3, High

Assign Tier 3 when **at least one** line is true and **no** Tier 4 line is true.

| # | Condition |
| --- | --- |
| 3.1 | The use needs Restricted data. |
| 3.2 | Customer-facing or employee-facing output has limited human review. |
| 3.3 | The use has a material effect on a customer or an employee, and a person can still override it before the effect is final. |
| 3.4 | Confidential data will be processed by a vendor or tool that is not already approved for Confidential data, or a vendor will train on the organization's content. Restricted data is already covered by 3.1. |
| 3.5 | An agent can take an action in a system of record, and a person can reverse that action. |

Approval: council, before production. Executive sponsor is accountable. Legal, privacy, security, risk, data owner, and technology are consulted. Evidence includes consult notes and a review date.

## Tier 4, Critical

Assign Tier 4 when **any one** line is true.

| # | Condition |
| --- | --- |
| 4.1 | An automated decision about a person, with no meaningful human review before the effect. |
| 4.2 | A safety impact, or any physical-world effect. |
| 4.3 | Restricted data is used broadly, and the risk role judges the oversight too weak for the effect. |
| 4.4 | The model or agent can change access, payments, credit, employment, or eligibility. |
| 4.5 | The purpose is unclear, or the owner cannot name the data classes. |

Approval: council, before production. Sponsor is accountable. Production stays blocked until the decision log records the approval, or records a time-bounded exception that has not expired. Evidence adds options considered, residual risk, compensating control, and a follow-up date.

## Quick test

Read the intake and answer in order. Stop at the first yes.

1. Is any Tier 4 line true? Assign Tier 4.
2. Is any Tier 3 line true? Assign Tier 3.
3. Is any Tier 2 line true? Assign Tier 2.
4. Are all Tier 1 lines true? Assign Tier 1.
5. If none of the above, the purpose or the data class is too unclear for Tier 1. Assign Tier 4 condition 4.5 and return the intake.

## Illustrative uses (fiction only)

Example Retail Co. is fictional. These uses are invented to show the test. Do not cite them as approved uses. Do not copy the facts into a live intake and call it reviewed.

### A. Shift note. Illustrative Tier 1

A store associate drafts an internal shift note with a writing assistant and edits the note before posting it on the staff board. The note contains no customer data and no supplier prices. The data used is Internal. The tool is already approved for Internal data. The assistant cannot post the note. No person's outcome changes.

Every Tier 1 line is true. No higher line is true. The illustration stops at Tier 1. It is not a recorded approval.

### B. Reorder suggestion. Illustrative Tier 2

A merchandising analyst uses a model to suggest reorder quantities from Confidential weekly sales and on-hand units. A buyer approves every order. The model cannot submit an order. There are no customer identifiers. The tool in this fiction is already approved for Confidential data and does not train on the file.

Condition 2.1 is true. No Tier 3 or Tier 4 line is true. The illustration stops at Tier 2. The consults in the Tier 2 row would still be required in a real case. This paragraph does not perform them.

### C. Order-status assistant. Illustrative Tier 3

A customer-service assistant answers order-status questions. It reads a customer account record the privacy role would label Restricted (contact details plus order history). A service agent can take over the conversation. The customer is speaking to the assistant before a person reviews each reply.

Condition 3.1 is true. The illustration treats human review as limited, so 3.2 is also true. It is not Tier 4 in this fiction because a person can still intervene and the assistant cannot change credit, access, or payment. A real privacy review could describe the effect differently. The illustration is not that review. The illustration stops at Tier 3 and does not approve the assistant.

### D. Store-credit decline. Illustrative Tier 4

A model declines a store-credit application and sends the decision to the applicant with no person reviewing the file first.

Condition 4.1 is true. Condition 4.4 is also true, because the model changes a credit outcome. The illustration stops at Tier 4. It is a block on production, not a design to copy.

### What would move B

If the reorder model in story B gains the ability to place the order with no buyer, story B is no longer the same use. Re-run the test. Do not keep the Tier 2 label because an older illustration had it.
