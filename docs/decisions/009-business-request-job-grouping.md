# Decision 009 - Business request job creation and grouping

- Status: Accepted
- Date: 2026-12-05
- Scope: JOB_QUEUE business-level record creation

## Decision

Every new incoming business request/email creates a new top-level `JOB_QUEUE` row. For file-driven processes, each new inbound file submission is treated as the equivalent work item.

Subsequent emails that belong to the same request update the existing job and append new `JOB_EVENTS`; they do not create another top-level job.

A genuinely new independent request creates a new row, even if it relates to the same Opportunity ID, customer, employee or broader business entity.

## Matching and grouping

- Capture the source conversation/thread identifier and individual message identifiers where available.
- Capture business identifiers such as Resource Request ID and Opportunity ID as searchable/displayable references.
- Do not use a broad identifier such as Opportunity ID alone to merge separate incoming requests into one job.
- For file submissions, capture source file identifiers and the relevant reporting period or request reference.
- Treat a correction/resubmission as an update to an existing job only when it can be reliably associated with the same original request or reporting cycle.
- Define exact matching rules per use case. Cross-thread follow-ups may require business identifiers and context, not only conversation ID.
- If a new message or file cannot be confidently associated with an existing request, create a new job or request human clarification according to the use-case rules. Do not silently merge unrelated requests.

## Application to initial use cases

- UC01 Attendance: a new attendance export/submission creates a job for that reporting request/cycle. A correction updates the existing job only when the reporting cycle and original request can be reliably identified.
- UC02 Resource Requests: a new incoming resource request email/request creates a job. Follow-up emails for that same request update it. Resource Request ID and Opportunity ID are business references; one Opportunity ID can have multiple independent jobs/resource requests.
- UC03 Opportunity Management: a new incoming work request/email conversation creates a job. Follow-up messages for that same request update it. Opportunity ID is a related business reference and can appear on multiple independent job rows.

## Consequences

The main list remains understandable to business users: one row per incoming request/work item. The event list captures how that request progresses through Layer 1 and Layer 2 flows, including direct Power Automate run links.

See [Decision 008 - Business-facing jobs and Power Automate run links](008-business-jobs-and-run-links.md).
