# L1.02 - Shared mailbox email intake

**Status:** Planned — production mailbox pending

**Applies to:** UC02, UC03 and subsequent authorized email-driven processes.

## Business objective

Provide one reusable entry point for incoming messages in an approved shared mailbox, so teams do not maintain their own copies of the central intake logic.

## When it starts

A new message arrives in a configured, authorized shared-mailbox folder.

## Required context

- Mailbox and folder approved for this process.
- Optional intake filters and a configured downstream processing destination.
- Source message and available conversation identifiers.

## In scope

- Capture message reference, mailbox context, received time, subject, sender and available recipient/conversation information.
- Preserve references to email content and attachments for downstream retrieval.
- Pass sufficient original-message context for forwarded messages; distinguish original sender from forwarding employee where available.
- Hand off to the configured processing path, with source identity and traceability.
- Recognize repeated deliveries as candidates for duplicate handling, not new independent business requests.

## Expected outcome

- An identifiable incoming-message event available to the appropriate process module.
- Visible failure or unresolved source context if handoff cannot be completed.

## Scope limits

- Do not determine business ownership, RR/OPI matching, attachment interpretation or Excel updates.
- Do not assume the new-email event detects later moves, categories or status changes (see L1.10).
- Do not activate against jarvis.agent before it is provisioned or assume a BOT identity exists.
- Do not monitor unrelated mailboxes or send replies as a side effect.

## Business acceptance criteria

- A relevant new message reaches the configured process with its source reference and timestamps.
- Forwarded mail preserves usable original-message context or flags missing context.
- Duplicate event deliveries can be recognized by the downstream process.
- Unrelated messages are not passed into the configured business process.

## Dependencies and notes

The shared mailbox and BOT account remain pending. A maintainer-approved test mailbox may be used if needed; production activation waits for the intended mailbox and permissions.

## Implementation boundary

Follow [project rules](../../../../rules.md) and the [Layer 1 architecture catalogue](../../../layers/layer-1-triggers.md). Copilot chooses the technical design, connector actions, expressions, configuration details and tests consistent with these requirements and the accepted decisions. Use approved resources only; preserve source identifiers and traceability for downstream job/event tracking. No independent business job is created for every technical invocation. Report unsupported requirements instead of inventing new behavior.
