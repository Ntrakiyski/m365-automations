# L1.09 - External webhook intake

**Status:** Deferred — no confirmed external webhook source

**Applies to:** An approved external event provider only when a future or confirmed use case requires it.

## Business objective

Receive a relevant event from an approved external system without requiring periodic polling of that system.

## When it starts

The configured external provider delivers a subscribed event.

## Required context

- Approved provider and event/subscription scope.
- Provider event identifier, payload and required verification context.
- Configured downstream process.

## In scope

- Recognize and verify relevant provider events.
- Normalize the event context sufficiently for the configured process to consume it.
- Preserve event identity and timing for duplicate handling.
- Make delivery, verification and subscription failures visible where applicable.

## Expected outcome

- A verified, traceable external event handed to the intended process, or an explicit rejection/failure.

## Scope limits

- Do not create subscriptions for unapproved systems or assume Workday supports or permits this pattern.
- Do not build a generic webhook platform or introduce Graph as a default dependency.
- Do not interpret external business data or update Excel in the trigger.
- Do not store secrets, subscription tokens or sensitive payloads in the repository or audit lists.

## Business acceptance criteria

- A valid event from the approved provider is accepted and routed with its source ID.
- Unverified, unsupported or repeated deliveries are handled safely.
- The provider-specific verification and subscription constraints are documented.
- No resources are created until a real source is approved.

## Dependencies and notes

Documented to preserve the agreed L1 catalogue; not part of the immediate build backlog.

## Implementation boundary

Follow [project rules](../../../../rules.md) and the [Layer 1 architecture catalogue](../../../layers/layer-1-triggers.md). Copilot chooses the technical design, connector actions, expressions, configuration details and tests consistent with these requirements and the accepted decisions. Use approved resources only; preserve source identifiers and traceability for downstream job/event tracking. No independent business job is created for every technical invocation. Report unsupported requirements instead of inventing new behavior.
