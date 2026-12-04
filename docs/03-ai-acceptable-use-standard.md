# AI acceptable use standard

This is a standard for how people in the organization use AI. It is written so a business or product team can follow it without a governance glossary. It is not a full legal policy. Legal, privacy, and security review this text before the organization adopts it. Adopting the text does not certify the organization, and it does not mean a particular use is lawful.

The words "model", "assistant", "agent", and "AI tool" below all mean the same thing for this standard: a system that generates, recommends, or acts from a prompt or from data. Vendor features count.

If a rule here conflicts with the recorded decision on a specific use, the recorded decision wins until it expires. If there is no recorded decision, this standard wins, and production use waits for intake.

## Who must follow it

Employees and contractors follow it when they use an AI tool for the organization's work, including a tool on a personal account. Vendors follow the data-handling parts when they process the organization's data. The [use-case owner](01-raci-and-decision-rights.md) is the person who makes a repeated use follow the intake path.

## Before you use a tool

Ask four questions. If any answer is "yes" or "I do not know", stop and file an [intake](../templates/ai-use-case-intake.md) before you rely on the output.

1. Will I rely on the output, send it to anyone, or paste it into a system of record?
2. Does the input include anything other than Public or Internal data?
3. Could the output change an outcome for a customer, an employee, or an applicant?
4. Is the tool absent from the approved list for the data I want to use?

A one-off draft that you rewrite, from Internal notes, in an already approved tool, may stay inside Tier 1. The [tier criteria](../templates/risk-tier-criteria.md) decide. Your preference for speed does not.

## Allowed uses

These uses are allowed when the tier path is followed and the tool is approved for the data class:

- Drafting text that a person edits before it is used.
- Summarizing material the person already has a right to access.
- Searching an approved internal knowledge source.
- Analysis or code assistance inside an approved tool, with a person accountable for what is merged, sent, or decided.
- A pilot that uses only synthetic or Public data and cannot reach a production system.

Allowed does not mean unreviewed. Tier 2 and above still need the consults in the [intake document](02-ai-use-case-intake-and-risk-tiering.md).

## Disallowed uses

Do not:

- Put Confidential or Restricted data into a tool that is not approved for that class. This includes pasting it into a personal account.
- Let a model make a credit, employment, access, eligibility, or payment decision when no qualified person reviews the case first.
- Present model output as a fact, a price, a legal position, or a safety instruction without a qualified person checking it.
- Use an AI tool to bypass access control, monitoring, or a privacy choice.
- Train or fine-tune a model on customer or employee data without a complete intake, a data owner, and a privacy review.
- Hide an automated customer interaction when this standard's transparency rule requires disclosure.
- Move a use into production with no recorded tier and no named owner.
- Keep using a system after an exception expires or after the governance lead pauses it.

If your work seems to require a disallowed use, file an exception or change the design. Do not route around the rule with a different account.

## Human oversight

Oversight means a person can review the output and can stop the action before it counts. A disclaimer in a prompt is not oversight.

- Name the person by role on the intake.
- The person needs the source context, enough time, and the authority to reject the output. A person who cannot reject it is not a reviewer.
- An agent that writes to another system needs a reversal path. If a person cannot reverse the action before it affects a customer, an employee, or money, the use is not Tier 1 or Tier 2.
- The reviewer is accountable for what they approve. "The model said it" is not a reason the council will accept.

## Transparency

Default, which legal may tighten before adoption:

- Tell a customer when they are interacting with an automated system, and tell them how to reach a person.
- Do not label unreviewed model output as an official policy, price, or commitment.
- Inside the organization, a use-case owner does not have to watermark every draft. They do have to say, when asked, which tool produced a result that the team relied on.

Record any tighter rule as a decision, not as a side agreement.

## Data handling

Follow the [data classification standard](04-data-classification-standard.md).

- Use the minimum data the purpose needs.
- Do not type Restricted data into a free-text prompt unless the tool is approved for Restricted data and the intake says so.
- Do not ask a tool to remember customer or employee data for a later, unrelated task.
- If you do not know the class, treat the data as Restricted and ask the data owner before you proceed.
- Synthetic examples in this playbook are not a source of test data for a real system. Make synthetic data on purpose, and keep it free of real records.

## Production use

Production means someone other than the builder relies on the output, or the output reaches a customer, an employee, a partner, or a system of record.

- Production requires a recorded tier and the approval that tier demands.
- A proof of concept that uses real Confidential or Restricted data is already on this path. Calling it a pilot does not change the tier.
- The use-case owner retires the use, or files a new intake, when the purpose or the oversight changes.
- The governance lead may pause a use that has no current tier, no owner, or an exception past its expiry. Pausing is operational. It is not a finding that a law was broken.

## Vendors and agents

- A vendor feature you switch on is a use. File an intake.
- Confirm whether the vendor trains on your prompts or documents. If you do not know, the security and privacy consult is mandatory, and the use is not Tier 1.
- An agent that can create, change, or delete records is reviewed as an actor, not as a chatbot. Name each action it can take.
- Contract terms do not replace the tier. They are an input to legal and security.

## When to escalate

Escalate to the governance lead, and do not wait for the next optional office hour, when:

- Restricted data may already have been placed in an unapproved tool.
- A customer or employee was affected and no person reviewed the output.
- A vendor or agent acted in a system of record outside the approved actions.
- You are being asked to proceed after a refusal, or after an expiry.

The governance lead records the report and, where the [RACI](01-raci-and-decision-rights.md) says so, takes it to the council. Retaliation for a good-faith report is out of bounds for this standard. The organization's own reporting policy, if it has one, still applies. This template does not replace that policy.

## Exceptions

Exceptions are time-bounded, written, and approved by the role in the RACI. The form is [templates/exception-request.md](../templates/exception-request.md). An exception names the rule, the residual risk, the compensating control, and the expiry. It is not a permanent local policy.

## Related documents

- [AI use-case intake and risk tiering](02-ai-use-case-intake-and-risk-tiering.md)
- [Data classification standard](04-data-classification-standard.md)
- [Governance council charter](07-governance-council-charter.md)
