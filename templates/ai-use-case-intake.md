# AI use-case intake

File one form per use. Models, agents, and vendor AI features all use this form. The rules are in [docs/02-ai-use-case-intake-and-risk-tiering.md](../docs/02-ai-use-case-intake-and-risk-tiering.md). The tier test is in [risk-tier-criteria.md](risk-tier-criteria.md).

Leave a field blank only if you write `none` or `unknown`. `Unknown` on data class, purpose, or oversight stops the intake from being complete.

Do not put real customer, employee, or partner records in this form. Name the dataset and its label. Do not paste the rows.

An illustrative completed example is at the bottom of this file. It is fiction. Delete it from any copy you submit.

## 1. Identity

| Field | Your answer |
| --- | --- |
| Intake id (secretariat assigns) | |
| Use-case name | |
| AI use-case owner (role and name) | |
| Business or product area | |
| Date submitted | |
| Date marked complete (secretariat) | |
| Is anyone already relying on this use? (`no` / `yes, paused` / `yes, still live`) | |

## 2. Purpose and users

| Field | Your answer |
| --- | --- |
| Purpose, in one paragraph a reviewer can disagree with | |
| Type (`model` / `agent` / `vendor feature` / combination; name each) | |
| Intended users (`internal` / `customer` / `employee` / `public`; who, by role) | |
| People affected. Does the output change an outcome for a person? If yes, which outcome? | |
| What decision or action could change because of the output? | |
| Desired production date, or `no production planned` | |

## 3. Data

Confirm labels with the data owner. Do not guess downward. Labels are defined in [docs/04-data-classification-standard.md](../docs/04-data-classification-standard.md).

| Dataset name | Label (Public, Internal, Confidential, Restricted, or unknown) | Data owner | System of record | Personal data? (`yes` / `no` / `unknown`) |
| --- | --- | --- | --- | --- |
| | | | | |

| Field | Your answer |
| --- | --- |
| If a label is unknown, who was asked, and when? | |
| Quality expectations from the owner (completeness, accuracy, timeliness), or `not yet agreed` | |

`Not yet agreed` blocks Tier 2 and above. It does not block finishing the form.

## 4. Tool, vendor, and actions

| Field | Your answer |
| --- | --- |
| Tool or vendor name | |
| Already approved for every label in section 3? (`yes` / `no` / `unknown`) | |
| Will the vendor train on prompts or documents? (`yes` / `no` / `unknown`) | |
| If this is an agent, list each action it can take in another system | |
| Can a person reverse that action before it affects a person, money, or a record that others rely on? | |

`Unknown` on vendor training is not Tier 1.

## 5. Human oversight

| Field | Your answer |
| --- | --- |
| Who reviews the output, by role? | |
| What can that person see when they review? | |
| Can they reject or change the output before it counts? | |
| Can the system act before that review? | |
| Where is the reviewer accountable recorded (team procedure, system step, or `not written`)? | |

A prompt that says "be careful" is not an oversight answer.

## 6. Owner's tier view

The owner records a view. Risk and the governance lead assign the tier, except for the obvious Tier 1 path in the RACI. This box does not approve the use.

| Field | Your answer |
| --- | --- |
| Highest tier whose condition you think is met, and which condition | |
| Consults you believe are required | |
| Related exception request id, or `none` | |

## 7. Secretariat (leave blank when you submit)

| Field | Record |
| --- | --- |
| Complete? (`yes` / returned) | |
| Recorded tier | |
| Approver role | |
| Decision-log id | |
| Conditions, or `none` | |
| Review date | |

## Illustrative completed example (delete before submission)

**Illustrative. Not an intake. Example Retail Co. is fictional. Do not file this section.**

| Field | Illustration |
| --- | --- |
| Use-case name | Suggested reorder quantities |
| Owner | Merchandising use-case owner (role only; no person is named because this is fiction) |
| Purpose | Suggest weekly reorder quantities for a sample of stores so a buyer can edit them |
| Type | Vendor model inside an analytics workspace |
| Users | Internal buyers |
| People affected | None. No customer or employee outcome |
| Data | Weekly unit sales and on-hand units. Data owner label: Confidential. No customer identifiers. System of record: the fictional merchandising ledger |
| Quality | Owner agrees the extract is complete for stores in the sample, matches the ledger, and is available Monday before the buyer works the list. No numeric threshold is stated in this illustration |
| Tool | Already approved for Confidential data in this fiction. Vendor does not train on the extract |
| Agent actions | None. The model cannot place an order |
| Oversight | The buyer reviews every suggestion and places any order. The buyer can reject the suggestion |
| Owner's tier view | Tier 2, because the data is Confidential and a person still makes the order decision. No Tier 3 or Tier 4 condition is met |
| What happens next in the fiction | The governance lead does not approve it from this example. The real path still requires the Tier 2 consults |

This illustration is the same fact pattern as illustrative use B in the tier criteria. If the model later places the order by itself, the oversight answer changes and the old tier does not carry over.
