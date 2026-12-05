# Decision 008 - Business-facing jobs and Power Automate run links

- Status: Accepted
- Date: 2026-12-05
- Scope: SharePoint job tracking and technical debugging

## Decision

The main `JOB_QUEUE` row represents an end-to-end business process instance that the business team recognizes. It does not represent an individual L1/L2 flow run.

Examples:
- A new resource request email/request being processed.
- A new opportunity-related work request/email conversation being handled (Opportunity ID is a related business reference; separate requests under the same Opportunity ID can have separate jobs).
- An incoming employee attendance export/submission for a reporting cycle.

**Job creation rule:** every new incoming business request/email (or equivalent inbound work item such as a file submission) creates a new top-level job row. Subsequent emails that belong to the same request update that existing job and append new events; they do not create another top-level row. A genuinely new independent request creates a new row, even if it relates to the same broader opportunity or customer.

The source conversation/thread identifier and message identifiers should be captured where available to associate replies with the original request. Business identifiers such as Resource Request ID (RR ID) and Opportunity ID (OPI ID) are useful references for matching and display. Each use case keeps its own cloud Excel register as its business data source; retrieve its records and use exact RR/OPI identifiers to look up and associate business records. Do not build a global job-to-job relationship graph in the MVP. Do not automatically collapse separate incoming requests into one job just because they share an OPI ID. Exact matching and ambiguous cross-thread follow-up rules are use-case-specific; when the relationship is uncertain, request human clarification rather than silently merging jobs.

For file-driven processes, an inbound file submission is the equivalent work item. A correction or resubmission should update the existing job only when it can be reliably identified as belonging to the same request/reporting cycle; otherwise treat it as a new submission and preserve the source reference.

## Business-facing job overview

The main list should show information the team understands without requiring knowledge of Power Automate:
- Business-friendly job title.
- Use-case or process type.
- Business reference.
- Overall status.
- Current business-readable stage or progress.
- Created/started/finished timestamps.
- Responsible owner or team, where appropriate.
- Short outcome or error summary.

## Technical execution details

When a user opens a job, they must be able to inspect the meaningful processing stages that occurred underneath it.

The related `JOB_EVENTS` rows should capture, for each meaningful L1/L2 flow execution or business-process milestone:
- JobId.
- RequestId and CorrelationId.
- Layer and flow code.
- Flow name.
- Power Automate environment ID.
- Flow ID.
- Exact flow run ID.
- Start and finish timestamps.
- Execution status.
- Error summary or sanitized diagnostic detail.
- A clickable direct URL to the exact Power Automate run history, where available.

Record meaningful flow executions and milestones, not every individual action inside a flow. This keeps the timeline useful rather than noisy.

## User experience

The main `JOB_QUEUE` view is business-oriented. Opening a job exposes its related events filtered by JobId, with each event linking to the exact Power Automate run.

For a lightweight first implementation, the job item can link to a filtered `JOB_EVENTS` view. An inline timeline can be added later with a customized SharePoint or Power Apps form.

A run link does not grant access. Team members must already have the appropriate Power Automate environment, flow and run-history permissions. Test links using the intended team roles.

## Implementation notes

- Capture actual environment, flow and run identifiers from the flow execution context or other reliable metadata.
- Verify the direct run-history URL format in the target environment; do not hardcode an untested URL template.
- Keep diagnostic details sanitized. Do not copy sensitive email bodies, document contents, credentials or tokens into the event list.
- Preserve the two-list design: `JOB_QUEUE` for current business process state and `JOB_EVENTS` for the technical timeline.
- The Job Manager remains tracking-only. It does not dispatch or execute the business work.

## References

- [Monitor flow runs](https://learn.microsoft.com/en-us/power-automate/monitor-manage-processes) — Review cloud flow run history and execution details.
- [Create child flows](https://learn.microsoft.com/en-us/power-automate/create-child-flows) — Reusable flow invocation and returned outputs.
- [Share a cloud flow](https://learn.microsoft.com/en-us/power-automate/create-team-flows) — Flow sharing and access permissions.
- [SharePoint connector](https://learn.microsoft.com/en-us/connectors/sharepoint/) — Store job and event records.
