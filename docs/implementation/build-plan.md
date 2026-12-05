# Implementation plan

This plan is intentionally incremental. It is a build order, not permission to create tenant resources without checking the target environment and access.

## Phase 0 - Assess the existing CLI and skills

The initial task is a tooling capability assessment, not an inventory of Microsoft 365 data or tenant-wide access. Follow the [CLI assessment skill](../../.github/skills/power-automate-cli-assessment/SKILL.md) for the candidate tools, exclusions, delegated-authentication constraints and end-to-end autonomy checklist. Use a local Copilot desktop app or CLI session; do not assume Entra app registration or administrator assistance is available.

1. Identify the CLI, installed version, existing skills, commands and supported Power Automate operations. Read their help, documentation and existing Flow 1 implementation where available.
2. Establish what the existing tooling can do for solution-aware flows, independent event-triggered flows, child flows and their invocation, connector actions, connection references, environment variables, configuration JSON, HTTP triggers/actions, flow enable/disable, execution/testing and run-history links.
3. Distinguish operations supported directly by the CLI, operations requiring a workaround or another approved tool, operations requiring manual intervention, and operations that remain unverified. Separate CLI limitations from permissions, licensing or connector limitations. Do not equate extensive tenant access with full CLI capability.
4. Use non-mutating checks and existing documentation first. Do not enumerate unrelated SharePoint sites, OneDrive files, mailboxes, tenant resources or employee access. Ask before creating a disposable test resource or modifying an existing flow to prove an uncertain capability.
5. Produce a concise capability matrix with the relevant commands, evidence, limitations and recommended implementation approach. Include the engineering loop from implementation and test execution through run/action inspection, independent output verification, repair and retest. Distinguish proven, documented and unverified capabilities. Do not claim a capability is proven when it has only been documented or inferred.
6. Assess Dataverse as the preferred future data foundation using the existing employee identity. Verify license entitlement, environment and security roles, custom table/record capabilities, connector rights, CLI/plugin support and implications for team-facing Excel access. Follow [Decision 011](../decisions/011-dataverse-data-layer.md).
7. Deliver the capability assessment and storage recommendation. Stop before provisioning or building new flows. Obtain owner approval for the selected storage path before Phase 1.

## Owner-provided SharePoint workspace

The framework maintainer intends to create a dedicated SharePoint site and provide its location when ready. Use that site as the initial workspace rather than discovering or selecting unrelated sites. The proposed structure is:

```text
Dedicated SharePoint site
|-- Documents (document library)
|   |-- UC01-Attendance
|   |-- UC02-Resource-Requests
|   |-- UC03-Opportunity-Tracking
|-- JOB_QUEUE (site list)
|-- JOB_EVENTS (site list)
```

The two lists shown are the accepted SharePoint baseline, not a provisioning instruction before the storage gate. If Dataverse is approved, revise the job storage plan first. SharePoint remains the document workspace.

Folder names are illustrative. Add intake/processed subfolders, workbooks and other resources only where a use case needs them. Preserve existing business registers and their approved locations; do not move or duplicate them automatically. SharePoint lists are site-level resources, separate from document-library folders.

The maintainer will define the intended access boundaries. Sharing the site must not expose sensitive attendance, mailbox, workbook or audit data to unauthorized users. Keep tenant-specific URLs, credentials and actual business records out of the public GitHub repository.

Before Phase 1, obtain the designated site and target Power Platform Solution from the maintainer, and verify only the specific operations and connections needed to implement the approved scope. The requested shared mailbox and BOT account remain separate pending dependencies; do not block unrelated work on them.

## Phase 1 - Job tracking foundation

**Storage gate:** Complete the Dataverse feasibility assessment and obtain the owner's storage decision before provisioning. The steps below describe the current SharePoint fallback/baseline. If Dataverse is approved, update the relevant decision, Job Manager contract and implementation steps before building.

1. Create or confirm the two SharePoint Lists according to [Decision 006](../decisions/006-job-queue-and-audit.md).
2. Implement the reusable Layer 2 Job Manager as a child flow in the Solution.
3. Follow [Job Manager contract](../patterns/job-manager-contract.md).
4. Test create, find, update, addEvent, get, complete and fail.
5. Verify idempotency, partial failures and SharePoint list permissions.
6. Verify capture of exact Power Automate flow run IDs and direct run-history links.
7. Provide a simple business-facing JOB_QUEUE view and a way to inspect related JOB_EVENTS. Do not build a custom dashboard or Power Apps interface unless the basic SharePoint experience proves insufficient.

## Phase 2 - Reusable building blocks

Read the [flow requirements library](../flows/index.md) and the individual requirement for the target flow before implementing. The L1 catalogue has ten requirement entries, not ten mandatory builds. L2/L3 individual requirements will be defined with the owner. The implementer determines the technical approach within those boundaries.

While the shared mailbox and BOT account are pending, continue with approved SharePoint/file/manual paths using the current authorized connections. Do not invent a production mailbox or activate forwarding to a mailbox that is not provisioned.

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
