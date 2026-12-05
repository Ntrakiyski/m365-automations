# L1.06 - Manual trigger

**Status:** Initial priority — useful before mailbox provisioning

**Applies to:** Controlled testing, authorized file processing, and explicitly requested runs for any of the three use cases.

## Business objective

Allow an authorized maintainer or business user to start a known process intentionally when automation is unavailable or a controlled run is needed.

## When it starts

An authorized person explicitly initiates a configured process.

## Required context

- Selected permitted process and required business inputs, such as a designated file or reporting period.
- Initiating user context where available.
- Reference to an existing work item only when explicitly continuing it.

## In scope

- Accept the minimum required inputs and reject incomplete or out-of-scope requests.
- Start the selected process and return an acknowledgement or outcome appropriate to the invocation.
- Preserve source references and identify the initiating actor where available.
- Support controlled testing without the pending shared mailbox or BOT account.

## Expected outcome

- A traceable process invocation and a clear acknowledgement, rejection or failure.

## Scope limits

- Do not expose a generic unrestricted command interface.
- Do not override resource permissions or business validation.
- Do not create a new job for each internal child invocation, or retry arbitrary failed jobs automatically.
- Do not require a separate UI or application.

## Business acceptance criteria

- An authorized user can start an agreed process with valid inputs.
- Invalid inputs and unauthorized scope are rejected.
- The process can distinguish a new request from an explicitly identified continuation.
- The resulting status or handoff is visible.

## Dependencies and notes

Use this entry point for the first controlled deterministic path if appropriate; it does not replace future mailbox intake.

## Implementation boundary

Follow [project rules](../../../../rules.md) and the [Layer 1 architecture catalogue](../../../layers/layer-1-triggers.md). Copilot chooses the technical design, connector actions, expressions, configuration details and tests consistent with these requirements and the accepted decisions. Use approved resources only; preserve source identifiers and traceability for downstream job/event tracking. No independent business job is created for every technical invocation. Report unsupported requirements instead of inventing new behavior.
