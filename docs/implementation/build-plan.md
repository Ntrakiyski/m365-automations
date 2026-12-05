# Implementation plan

This plan is intentionally incremental. It is a build order, not permission to create tenant resources without checking the target environment and access.

## Phase 0 - Inspect the environment

1. Inspect the available Power Platform environment and existing Solutions.
2. Confirm the target Solution for new framework flows. Do not assume its name.
3. Confirm the SharePoint site that can host JOB_QUEUE and JOB_EVENTS.
4. Inspect the maintainer's existing connections and connector availability.
5. Confirm the current status of the requested `jarvis.agent` shared mailbox and BOT account. Do not block unrelated development while requests are pending.
6. Report missing permissions, licensing or connector capabilities before designing around them.

## Phase 1 - Job tracking foundation

1. Create or confirm the two SharePoint Lists according to [Decision 006](../decisions/006-job-queue-and-audit.md).
2. Implement the reusable Layer 2 Job Manager as a child flow in the Solution.
3. Follow [Job Manager contract](../patterns/job-manager-contract.md).
4. Test create, find, update, addEvent, get, complete and fail.
5. Verify idempotency, partial failures and SharePoint list permissions.
6. Verify capture of exact Power Automate flow run IDs and direct run-history links.
7. Provide a simple business-facing JOB_QUEUE view and a way to inspect related JOB_EVENTS. Do not build a custom dashboard or Power Apps interface unless the basic SharePoint experience proves insufficient.

## Phase 2 - Reusable building blocks

Build only the common capabilities required by the first real process:
- Layer 1 shared mailbox intake when `jarvis.agent` is available.
- Layer 1 SharePoint/OneDrive file intake, testing upload, copy and move behaviour in the target environment.
- Layer 2 cloud file retrieval and metadata.
- Layer 2 email content and conversation retrieval.
- Layer 2 Excel table read and designated output-record create/update.
- Layer 2 content extraction/AI only where the actual samples require it.
- Layer 2 validation, duplicate handling and notifications as needed.

Do not create all catalogued capabilities in advance. Promote a repeated responsibility into a reusable flow when there is real reuse.

## Phase 3 - First business use case

Use the samples and access that become available to select the first use case. Prefer a deterministic path that can be validated end to end.

For each use case:
1. Confirm business inputs, identifiers, destination workbook/table and permissions.
2. Create one business JOB_QUEUE row for each new request/work item.
3. Record meaningful L1/L2 executions in JOB_EVENTS with exact run links where available.
4. Use the existing business Excel register as the business source of truth.
5. Test new request, follow-up, duplicate, correction, missing identifier, failure and retry cases.
6. Confirm the business outcome with its owners.

## Phase 4 - Reuse and expand

After the first path works:
- Extract common functionality used by the next use case.
- Keep use-case-specific mappings and business rules in the appropriate process module.
- Add the next use case using the existing building blocks.
- Revisit architecture only when a real implementation limitation or repeated requirement justifies it.

## Definition of done for each flow

- Purpose and layer documented.
- Trigger/invocation and connections documented.
- Configuration JSON documented and validated.
- Request/response contract followed where the flow is reusable.
- Normal and failure paths tested.
- Duplicate/retry behaviour tested where relevant.
- Concurrency behaviour tested for shared resources.
- Source data remains unchanged unless the file-lifecycle step is explicitly allowed.
- Job tracking is updated at meaningful stages.
- Actual limitations and deviations are documented.
