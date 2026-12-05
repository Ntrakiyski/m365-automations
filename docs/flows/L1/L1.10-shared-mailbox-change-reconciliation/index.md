# L1.10 - Shared mailbox change reconciliation

**Status:** Proposed conditional requirement — UC03

**Applies to:** UC03 shared mailbox opportunity tracking.

## Business objective

Identify meaningful mailbox changes after the original email arrives, so the business tracker can reflect assignment or work progress that a new-email trigger alone misses.

## When it starts

An agreed reconciliation interval or authorized manual request for the scoped mailbox.

## Required context

- Approved mailbox, relevant folders/categories and agreed reconciliation window.
- Agreed observable change signals and source references.
- Prior observation or available reference state where necessary.

## In scope

- Observe relevant changes such as moves, categories or assignment signals only where the connector exposes them.
- Report changed or newly observed message references and available evidence to the UC03 process.
- Identify what is observable versus unknown; keep a controlled reconciliation scope.
- Reuse the scheduled/manual entry point when that meets the requirement.

## Expected outcome

- Candidate mailbox-change events for downstream UC03 interpretation, or a visible limitation requiring an agreed alternative.

## Scope limits

- Do not infer completion from an empty Inbox; assignment is not completion.
- Do not claim to know who moved or categorized a message without actual actor evidence.
- Do not directly update the opportunity workbook, send reminders or classify the business status.
- Do not introduce a separate polling service or require Graph access.
- Do not mandate an additional standalone physical flow if L1.05 or L1.06 can invoke an existing process module.

## Business acceptance criteria

- Relevant observable moves/categories are surfaced within an agreed synchronization window.
- Unsupported change types and actor information are reported honestly.
- Repeated observations are distinguishable from new changes.
- A supported alternative is agreed if connector capabilities cannot meet the business need.

## Dependencies and notes

This tenth catalogue entry comes from the existing UC03 requirement, not a new use case. Validate connector behavior and agree the reconciliation method before implementation.

## Implementation boundary

Follow [project rules](../../../../rules.md) and the [Layer 1 architecture catalogue](../../../layers/layer-1-triggers.md). Copilot chooses the technical design, connector actions, expressions, configuration details and tests consistent with these requirements and the accepted decisions. Use approved resources only; preserve source identifiers and traceability for downstream job/event tracking. No independent business job is created for every technical invocation. Report unsupported requirements instead of inventing new behavior.
