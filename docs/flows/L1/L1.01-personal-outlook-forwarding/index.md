# L1.01 - Personal Outlook forwarding

**Status:** Implemented baseline — preserve existing Flow 1

**Applies to:** UC02 and any approved process whose emails arrive in personal mailboxes.

## Business objective

Allow employees to forward only relevant incoming business emails to an approved central destination without maintaining a separate business automation for each employee.

## When it starts

A new email arrives in the configured employee's personal Inbox.

## Required context

- Approved destination mailbox (one address).
- Employee-configured sender, To recipient, subject, body and sender-domain filters; at least one populated filter.
- An employee's own authorized Outlook connection.

## In scope

- Forward matching emails, with their original content and attachments where permitted.
- Support the current all/any combination of populated filters; multiple values within a filter are alternatives (OR).
- Leave the original message unchanged; make nonmatching emails a no-op.
- Preserve the existing independent-copy onboarding model; prevent forwarding loops.

## Expected outcome

- Relevant email delivered to the configured mailbox, or visibly recorded failure when forwarding fails.
- Nonmatching or loop-marked mail is not forwarded.

## Scope limits

- Do not analyze attachments, identify RR/OPI, route by use case, or update business registers.
- Do not change existing filter semantics: subject/body are substring matches, To excludes CC/BCC, domains are exact.
- RR AND OPI validation belongs downstream; the current subject array is OR.
- Do not migrate the existing flow to a Solution or modify it merely to conform to this catalogue.
- Do not activate forwarding to an unprovisioned mailbox; approved interim test destinations only.

## Business acceptance criteria

- Matching and nonmatching emails behave according to configuration.
- Blank/invalid configuration does not cause indiscriminate forwarding.
- Representative attachments are preserved where permitted; original email is unchanged.
- Loop-marked messages are skipped; duplicate-delivery limitations remain documented.

## Dependencies and notes

Existing implementation reference: [Flow 1](../../flow-1-email-forwarding.md). This is documentation of the working baseline, not a request to rebuild it.

## Implementation boundary

Follow [project rules](../../../../rules.md) and the [Layer 1 architecture catalogue](../../../layers/layer-1-triggers.md). Copilot chooses the technical design, connector actions, expressions, configuration details and tests consistent with these requirements and the accepted decisions. Use approved resources only; preserve source identifiers and traceability for downstream job/event tracking. No independent business job is created for every technical invocation. Report unsupported requirements instead of inventing new behavior.
