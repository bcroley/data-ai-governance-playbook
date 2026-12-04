# Exception request

Use this form only when a use cannot yet meet the standard and the owner wants to proceed for a limited time. Do not use it to lower a tier. The rules are in [docs/02-ai-use-case-intake-and-risk-tiering.md](../docs/02-ai-use-case-intake-and-risk-tiering.md) and the [RACI](../docs/01-raci-and-decision-rights.md).

- Tier 1 or Tier 2: the governance lead is accountable and may grant or refuse.
- Tier 3 or Tier 4: the executive sponsor is accountable. The council decides.
- A granted exception has a compensating control and an expiry. `None` is not a compensating control.
- On the expiry date the use stops unless a **new** decision-log row says otherwise. Do not edit the old expiry.

No illustrative grant is filled in here. A fictional refusal is described in [docs/08-decision-log.md](../docs/08-decision-log.md) so this blank form stays blank.

## Request

| Field | Your answer |
| --- | --- |
| Exception id (secretariat assigns) | |
| Related intake id | |
| Use-case name | |
| Use-case owner (role and name) | |
| Recorded or proposed risk tier | |
| Date of request | |
| Requested start | |
| Requested expiry | |

The expiry is a date, not "until further notice".

## What will not be met

| Field | Your answer |
| --- | --- |
| Rule or tier condition you cannot meet | |
| Why the design cannot meet it before the start date | |
| What you considered instead (at least: wait, narrow the use, or stop) | |
| Why those options were rejected | |

## Residual risk and compensating control

| Field | Your answer |
| --- | --- |
| Residual risk. What can still go wrong, to whom, while the exception is open | |
| Data labels in scope during the exception | |
| Compensating control. What you will do, who does it, and how often | |
| How a person can tell the control happened | |
| What you will do on the expiry date if no new approval exists | |

## Decision (approver only)

| Field | Record |
| --- | --- |
| Approver role required by the RACI | |
| Decision (`granted` / `refused` / `returned`) | |
| Conditions | |
| Expiry accepted (must be on or before the requested expiry) | |
| Follow-up date | |
| Decision-log id | |
| Date of decision | |

A grant is not in force until the decision-log id is filled and the row status is `live`.
