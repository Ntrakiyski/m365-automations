# Decision 006 - SharePoint job queue and audit

- Status: Accepted (two-list architecture and tracking-only MVP); Job Manager implementation details to be finalized
- Date: 2026-12-05

## Accepted architecture

Maintain two SharePoint Lists in a shared, access-controlled site:
- JOB_QUEUE: one item per job, holding its current state.
- JOB_EVENTS: append-only application-level audit events, linked to the job.

The control plane provides business-facing visibility into pending, running, completed and failed end-to-end work. The main row describes the incoming business request/work item in terms the team recognizes, not an individual technical flow execution. Every new inbound business request/email (or equivalent file submission) creates a new row. Follow-up emails belonging to that same request update the existing row and append events. Separate requests remain separate rows even if they share an Opportunity ID or another broader business reference. Each use case keeps its own cloud Excel register as its business data source; RR and OPI identifiers are used to look up and associate business records. The MVP does not create links between different JOB_QUEUE rows. Exact matching rules are use-case-specific; ambiguous associations require clarification.

When a user opens a job, its related JOB_EVENTS must show the meaningful processing stages and the exact Power Automate flow run that executed each stage. Store the flow name/code, layer, environment identifier, flow identifier, run identifier, run timestamp/status and a clickable direct run-history URL where available. This lets a maintainer open the exact run for debugging. A link does not grant access: viewers must already have permission to the Power Automate environment, flow and run.

Keep the first implementation lightweight and expand as actual workloads require. SharePoint is not a transactional job broker such as pg-boss.

## Tracking-only MVP: reusable Layer 2 Job Manager

Centralize queue and audit mutations in one solution-aware child flow, using the existing request/response contract and standard SharePoint connector. Other flows call the Job Manager instead of independently writing to these lists. Reuse its configured connection. Use a runtime operation parameter to select create, start, complete, fail, get or log. A manual retry may be represented as a new attempt or a return to Pending when a parent explicitly starts it again; there is no automatic retry engine in this MVP.

The parent flow remains responsible for executing the business work. The Job Manager only records and returns job state; it does not dispatch, schedule, claim or execute pending jobs.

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

Candidate JOB_EVENTS fields: EventId (unique indexed text), JobId (indexed text), RequestId, EventType, Layer (L1/L2/L3), FlowCode, FlowName, EnvironmentId, FlowId, FlowRunId, FlowRunUrl (hyperlink), StartedAt, FinishedAt, Status, ErrorSummary, SanitizedDetails. Keep one event per meaningful flow execution or business-process milestone, not every internal Power Automate action.

The JOB_QUEUE item should provide a business-friendly title, use-case/process type, business reference(s), source conversation/file reference, overall status, current stage, start/finish times and an owner or team where appropriate. Its detail experience should expose the related JOB_EVENTS for that JobId. A simple first version can link to a filtered JOB_EVENTS view; a customized SharePoint/Power Apps form can present the timeline inline later.

Each state change should append a corresponding audit event. Append-only is an application convention, not a guarantee of tamper-proof storage; restrict permissions accordingly. SharePoint does not provide an atomic transaction spanning the two lists. Test partial failures and use stable operation/event identifiers for safe retries and reconciliation. Do not silently report successful completion if a required audit write failed.

For initial operation, use existing parent flows to create, start and complete jobs via the manager. Pending jobs are only executed when an explicit caller starts them. There is no separate scheduled dispatcher, worker pool or automatic retry engine in the MVP. These can be introduced later without changing the purpose of the two lists.

If multiple workers may claim the same job, require a conditional state transition or single serialized claimant before work begins. Do not assume a read followed by Update item is atomic. SharePoint REST supports ETag/If-Match for conditional updates; verify in the target environment if needed. Keep independent processing parallel and protect conflicting shared writes.

## Implementation constraints and outstanding decisions

- Keep central list configuration in Solution environment variables; operation-specific input in runtime payload.
- Confirm site, list permissions, fields and indexing before provisioning.
- Test how to capture the actual flow run identifiers and generate a valid direct run-history URL in the target Power Automate environment; do not assume a URL template without testing.
- Test valid and invalid state transitions, duplicate requests, and partial failures.
- Defer a separate Layer 1 scheduled dispatcher, worker claiming/leases, automatic retries, cancellation and retention until a real requirement justifies them.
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
