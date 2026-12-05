# Decision 006 - SharePoint job queue and audit

- Status: Accepted (two-list architecture); reusable Job Manager design proposed
- Date: 2026-12-05

## Accepted architecture

Maintain two SharePoint Lists in a shared, access-controlled site:
- JOB_QUEUE: one item per job, holding its current state.
- JOB_EVENTS: append-only application-level audit events, linked to the job.

The control plane provides visibility into pending, running, completed and failed work. Keep the first implementation lightweight and expand as actual workloads require. SharePoint is not a transactional job broker such as pg-boss.

## Proposed MVP: reusable Layer 2 Job Manager

Centralize queue and audit mutations in one solution-aware child flow, using the existing request/response contract and standard SharePoint connector. Other flows call the Job Manager instead of independently writing to these lists. Reuse its configured connection. Use a runtime operation parameter to select create, start, complete, fail, retry, get or log. The precise operation schemas remain to be tested.

Example request:
```json
{
  "requestId": "unique-invocation-id",
  "correlationId": "process-id",
  "source": "L3.01",
  "payload": {
    "operation": "complete",
    "jobId": "job-id"
  }
}
```

Candidate JOB_QUEUE fields: JobId (unique indexed text), CorrelationId, TargetFlow, Status, Priority, SourceReference, CreatedAt, StartedAt, FinishedAt, AttemptCount, NextRunAt, ErrorSummary. Keep payloads and sensitive content out of the audit lists; use approved references rather than storing document contents, credentials or email bodies.

Candidate JOB_EVENTS fields: EventId (unique indexed text), JobId (indexed text), RequestId, EventType, EventTime, SourceFlow, SanitizedDetails.

Each state change should append a corresponding audit event. Append-only is an application convention, not a guarantee of tamper-proof storage; restrict permissions accordingly. SharePoint does not provide an atomic transaction spanning the two lists. Test partial failures and use stable operation/event identifiers for safe retries and reconciliation. Do not silently report successful completion if a required audit write failed.

For initial operation, use existing parent flows to create, start and complete jobs via the manager. Do not require a separate scheduled dispatcher or sophisticated retry engine on day one. Pending jobs are only executed when an explicit caller starts them; automatic scheduling can be added later.

If multiple workers may claim the same job, require a conditional state transition or single serialized claimant before work begins. Do not assume a read followed by Update item is atomic. SharePoint REST supports ETag/If-Match for conditional updates; verify in the target environment if needed. Keep independent processing parallel and protect conflicting shared writes.

## Implementation constraints and outstanding decisions

- Keep central list configuration in Solution environment variables; operation-specific input in runtime payload.
- Confirm site, list permissions, fields and indexing before provisioning.
- Test valid and invalid state transitions, duplicate requests, and partial failures.
- Decide later whether a separate Layer 1 scheduled dispatcher, leases, automated retries, cancellation and retention are needed.
- Define logging coverage incrementally; avoid a recursive audit loop for the Job Manager itself.
- No lists or flows have been provisioned as part of this documentation decision.

## References

- [Create child flows](https://learn.microsoft.com/en-us/power-automate/create-child-flows) — Reusable Job Manager invocation.
- [SharePoint connector](https://learn.microsoft.com/en-us/connectors/sharepoint/) — List item creation, retrieval, update and REST actions.
- [Working with lists and list items with REST](https://learn.microsoft.com/en-us/sharepoint/dev/sp-add-ins/working-with-lists-and-list-items-with-rest) — Conditional updates using ETag and If-Match.
- [Add an index to a list or library column](https://support.microsoft.com/en-us/sharepoint/data-and-lists/add-an-index-to-a-list-or-library-column) — Efficient indexed queue queries.
- [Edit list settings](https://support.microsoft.com/en-us/sharepoint/lists/data-and-lists/edit-list-settings) — Column settings, unique values and indexing.
- [Power Automate limits and configuration](https://learn.microsoft.com/en-us/power-automate/limits-and-config) — Concurrency and platform constraints.

These references describe building blocks, not a native transactional SharePoint job broker.
