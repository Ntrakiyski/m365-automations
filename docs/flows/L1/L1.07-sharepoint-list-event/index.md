# L1.07 - SharePoint list event

**Status:** Conditional — build only for an agreed list-driven process

**Applies to:** Explicit business updates, clarification or status signals if a use case adopts a SharePoint list.

## Business objective

Enable a designated process to react to relevant changes in an approved SharePoint list.

## When it starts

A relevant item is created or modified in the configured list.

## Required context

- Approved site and list, event type and relevant field/change criteria.
- Item reference, available version/time information and actor context if exposed.

## In scope

- Recognize only configured events or meaningful changes.
- Provide the item reference and available change context to the responsible process.
- Avoid repeated processing caused by the automation's own writes where possible.
- Distinguish source evidence from inferred actor or change history.

## Expected outcome

- A traceable list-item event for the configured process, or an explicit indication that required change information is unavailable.

## Scope limits

- Do not subscribe to every list on the site.
- Do not use JOB_QUEUE or JOB_EVENTS updates to dispatch work; they are tracking-only.
- Do not assume all changed fields or actors are available from the source.
- Do not replace the agreed Excel registers or introduce a new business list without approval.

## Business acceptance criteria

- A relevant create/update event is handed off with its source item reference.
- Irrelevant changes and self-generated loops are excluded according to the agreed rule.
- Duplicate events are safe to handle.
- Missing actor/change details are not invented.

## Dependencies and notes

A distinct list-driven business requirement must justify implementation.

## Implementation boundary

Follow [project rules](../../../../rules.md) and the [Layer 1 architecture catalogue](../../../layers/layer-1-triggers.md). Copilot chooses the technical design, connector actions, expressions, configuration details and tests consistent with these requirements and the accepted decisions. Use approved resources only; preserve source identifiers and traceability for downstream job/event tracking. No independent business job is created for every technical invocation. Report unsupported requirements instead of inventing new behavior.
