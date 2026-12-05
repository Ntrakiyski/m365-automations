# Decision 010 - Follow-up matching without cross-use-case job links

- Status: Accepted
- Date: 2026-12-05
- Scope: JOB_QUEUE matching and business record association

## Decision

Do not build a global relationship graph between JOB_QUEUE records in the MVP.

Each complete use case maintains its own cloud-hosted Excel register as its business data source. The automation retrieves the relevant records and maps or associates them using the exact business identifiers available for that use case, including Resource Request ID (RR ID) and Opportunity ID (OPI ID).

The SharePoint job tracker remains an operational view of incoming business requests and their automation progress. It does not replace the use-case Excel registers.

## Follow-up matching

Use a lightweight matching order:

1. Same Outlook conversation/thread ID: treat the email as part of the existing request, subject to source and context validation.
2. Exact unique request identifier, such as RR ID: look up the relevant use-case Excel register and associate a cross-thread follow-up with the existing request/job where appropriate.
3. OPI ID: use it to identify and look up the related opportunity. Do not use OPI ID alone to merge separate resource requests or separate incoming requests into one job.
4. If the association remains ambiguous, request human clarification.

Capture Outlook message and conversation identifiers plus extracted business identifiers as references. Use the Excel register for business record lookup; use JOB_QUEUE/JOB_EVENTS for operational progress and execution history.

## No AI fuzzy matching in the MVP

The initial implementation does not require AI-based fuzzy matching or semantic relationship discovery. Exact identifiers and conversation metadata cover the expected straightforward cases. AI assistance can be considered later if real examples demonstrate a need.

## Consequences

- No extra global job-to-job relationship data model is required.
- Each use case remains responsible for its own business record structure.
- A single Opportunity ID can relate to multiple Resource Request IDs and multiple independent JOB_QUEUE items.
- Follow-up matching is lightweight and primarily deterministic.
- Ambiguous cases remain visible and can be resolved by a person.

See [Decision 008](008-business-jobs-and-run-links.md) and [Decision 009](009-business-request-job-grouping.md).
