# Decision 007 - Tracking-only job queue MVP

- Status: Accepted
- Date: 2026-12-05
- Scope: Initial SharePoint job management capability

## Decision

Start with a tracking-only job queue using the two SharePoint Lists defined in Decision 006.

- `JOB_QUEUE` stores the current state of each job.
- `JOB_EVENTS` stores the append-only application-level event history and technical links for each meaningful L1/L2 flow execution.
- Parent flows remain responsible for executing their own business process.
- A reusable Layer 2 Job Manager child flow centralizes the operations defined in [Job Manager contract](../patterns/job-manager-contract.md), including explicit parent-initiated retry but no automatic retry scheduling.
- Pending jobs are not automatically dispatched or scheduled.

## Explicitly out of scope for the MVP

- A separate dispatcher or worker pool.
- Automatic job claiming and leases.
- Automatic retry scheduling.
- Priority-based scheduling.
- A general-purpose job execution engine.

A parent may explicitly initiate a new attempt. The Job Manager records that attempt or state transition; it does not independently execute the work.

## Initial lifecycle

```text
Parent flow
    |
    v
Create job -> Pending
    |
    v
Start job -> Running
    |
    +----> Complete -> Completed
    |
    +----> Fail ----> Failed
```

Every state transition appends an event to `JOB_EVENTS`. Each meaningful Layer 1 or Layer 2 flow execution also records its flow identity, run identity, outcome and a direct Power Automate run-history link where available.

## Rationale

This gives the framework visibility into work that is waiting, running and finished without introducing a scheduler or worker architecture before it is needed. It is intentionally lighter than pg-boss or a transactional message broker.

## Future expansion

A dispatcher, leases, automatic retries, cancellation, priority scheduling and retention policies can be considered later. The initial implementation should not make these future options unnecessarily difficult, but must not build them preemptively.

## Remaining implementation details

- Validate the Job Manager contract against actual SharePoint connector capabilities and the target tenant.
- Define idempotency implementation and partial-failure recovery between the two SharePoint Lists.
- Define the exact source/request matching rule for each use case. The top-level job is one inbound business request/work item, not an individual L1/L2 run or one Excel row per email.

See [Decision 006 - SharePoint job queue and audit](006-job-queue-and-audit.md).
