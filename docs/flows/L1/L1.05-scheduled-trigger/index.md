# L1.05 - Scheduled trigger

**Status:** Initial priority when an agreed scheduled task exists

**Applies to:** UC01 fallback intake checks, UC03 reconciliation and reminders if required.

## Business objective

Allow a process to start at an agreed time or interval without a person initiating it.

## When it starts

The configured calendar time or recurring interval is reached.

## Required context

- Agreed frequency, time zone and processing scope.
- Configured downstream process and parameters.
- Relevant time window or reporting period where required.

## In scope

- Initiate the designated process with the scheduled occurrence and necessary time context.
- Support business-defined intervals and calendar schedules.
- Make missed, duplicate or overlapping occurrences visible where relevant; preserve traceability.

## Expected outcome

- A scheduled invocation of the selected process, with occurrence/time-window context.
- Visible start or handoff failure.

## Scope limits

- Do not implement a global job dispatcher, queue polling engine, automatic retry scheduler or worker pool.
- Do not decide what data is stale, which reminders to send, or how to reconcile business records.
- Do not assume all use cases need polling; use event-driven intake where proven.
- Do not invent reminder timing or business-day rules.

## Business acceptance criteria

- The process starts according to the agreed schedule and time zone.
- The configured process receives its intended time window.
- Repeated or overlapping starts do not silently duplicate business outcomes.
- Unconfigured schedules do not run.

## Dependencies and notes

A reusable schedule is an entry point, not the Job Manager's execution mechanism.

## Implementation boundary

Follow [project rules](../../../../rules.md) and the [Layer 1 architecture catalogue](../../../layers/layer-1-triggers.md). Copilot chooses the technical design, connector actions, expressions, configuration details and tests consistent with these requirements and the accepted decisions. Use approved resources only; preserve source identifiers and traceability for downstream job/event tracking. No independent business job is created for every technical invocation. Report unsupported requirements instead of inventing new behavior.
