# L1.08 - HTTP request trigger

**Status:** Conditional — depends on an approved caller and available tooling/licensing

**Applies to:** Independent flow-to-flow or approved external service invocation when direct child-flow calls are unsuitable.

## Business objective

Provide an authorized entry point for another flow or approved system to request a known business operation.

## When it starts

An authorized caller submits a request to the configured endpoint.

## Required context

- Approved caller, operation and allowed resource scope.
- Common request envelope or a documented external request shape.
- Request identifier, correlation context and required operation inputs.

## In scope

- Accept only valid, authorized requests for the configured operation.
- Preserve or establish traceability and hand off to the designated process.
- Return a clear acknowledgement, synchronous result or error according to the agreed interaction.
- Handle repeated requests safely.

## Expected outcome

- A validated, traceable invocation and its agreed response; malformed or unauthorized requests are rejected.

## Scope limits

- Do not expose a public unauthenticated business endpoint or store endpoint secrets in GitHub.
- Do not create a general-purpose execution API, gateway or new orchestration service.
- Do not use HTTP merely to replace a working child flow.
- Do not claim an acknowledgement means business work completed.

## Business acceptance criteria

- A valid approved request starts the intended process with the required context.
- Invalid or unauthorized requests are rejected without business side effects.
- Repeated deliveries do not duplicate outcomes.
- The response accurately distinguishes acceptance from completion.

## Dependencies and notes

Confirm CLI support, connector licensing, endpoint authentication and policy before implementation.

## Implementation boundary

Follow [project rules](../../../../rules.md) and the [Layer 1 architecture catalogue](../../../layers/layer-1-triggers.md). Copilot chooses the technical design, connector actions, expressions, configuration details and tests consistent with these requirements and the accepted decisions. Use approved resources only; preserve source identifiers and traceability for downstream job/event tracking. No independent business job is created for every technical invocation. Report unsupported requirements instead of inventing new behavior.
