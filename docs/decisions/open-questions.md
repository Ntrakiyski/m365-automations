# Decisions and open questions

This file separates current design direction from items that still require confirmation.

## Current direction

| Topic | Current direction |
|---|---|
| Platform | Microsoft 365 and Power Automate, with approved AI and HTTP integrations where needed. |
| Flow organization | Power Platform Solutions are the standard for new framework flows. Flow 1 currently lives outside a Solution and predates this decision. |
| Flow communication contract | Common request/response envelope is accepted; see Decision 002. |
| Architecture | Four logical layers: triggers, reusable capabilities, process modules and complete use cases. |
| Email intake | Centralize initial email intake through the requested `jarvis.agent` shared mailbox. |
| Outbound email | Use `jarvis.agent` as the initial central sending mailbox. |
| Future mailboxes | Add additional shared mailboxes when business domains or access boundaries require them. |
| Flow copies | Avoid employee-specific copies; use copies only where individual authentication is unavoidable and behaviour is highly stable. |
| Configuration | Three levels: Solution environment variables, editable flow configuration JSON, and per-execution runtime parameters in the request payload. |
| Authentication | The framework maintainer authenticates central flows with their employee account by default. Employee-specific connections are exceptional. Keep authentication in connections, not JSON. BOT account and shared mailbox roles remain pending. |
| AI | Keep the processing capability provider-independent: approved Microsoft AI, LiteLLM endpoint or VM-hosted agent. |
| Files | Cloud-first. Retrieve and process source files; do not edit source files in place. |
| Outputs | Create or update designated output files and registers as required. |
| Structured data foundation | Dataverse preferred conditionally; assess licensing, permissions and tooling first. Excel remains team-facing; current SharePoint/Excel baseline remains in force until owner approval. |
| Communication | Support both child flows and HTTP/webhook communication. Use child flows for direct request/response; use HTTP/webhooks for independent event-driven invocation. |
| Concurrent execution | Reusable cloud flows can have multiple independent runs. Coordinate writes to shared resources, especially Excel workbooks. |
| Data integrity | Stable keys, duplicate detection, safe retries, processing history and human clarification. |

## Resolved decisions

- [Decision 001 - Power Platform Solutions as the standard](001-power-platform-solutions.md): accepted for new framework flows. Flow 1 currently lives outside a Solution; migration has not been decided.
- [Decision 002 - Common request/response contract](002-common-flow-contract.md): accepted. Reusable flow calls use the shared request/response envelope.
- [Decision 003 - Flow communication and concurrent execution](003-flow-communication-and-concurrency.md): accepted. Support child flows and HTTP/webhooks; parallel execution is the default for independent work, and writes to shared Excel workbooks are serialized.

- [Decision 004 - Connection ownership and authentication](004-connection-ownership.md): accepted. Central authentication by the framework maintainer; exceptional employee-owned/co-owned flows with explicit employee connections; future BOT account role pending.

- [Decision 005 - Three-level configuration](005-configuration-standard.md): accepted. Global environment variables, flow configuration JSON and runtime parameters.

- [Decision 006 - SharePoint job queue and audit](006-job-queue-and-audit.md): two-list architecture accepted; tracking-only MVP selected. Parent flows control execution; no dispatcher or automatic retry engine initially.
- [Decision 007 - Tracking-only job queue MVP](007-tracking-only-job-queue-mvp.md): accepted.
- [Decision 008 - Business-facing jobs and Power Automate run links](008-business-jobs-and-run-links.md): accepted. Main rows are business-facing; related events expose L1/L2 executions and direct run links.
- [Decision 009 - Business request job creation and grouping](009-business-request-job-grouping.md): accepted. Each new inbound business request/work item creates a row; follow-ups for the same request update that row.
- [Decision 010 - Follow-up matching without cross-use-case job links](010-follow-up-matching.md): accepted. Use each use case's own Excel register and exact RR/OPI identifiers; no global job-to-job links in the MVP.

## Questions to resolve

### Architecture and orchestration

- For each specific capability, should it be a synchronous child flow or an independently triggered HTTP/event flow?
- What identifiers should be included for correlation and idempotency?
- How should a process module report completion, failure or a pending human response?
- Which reusable capabilities genuinely deserve separate flows versus remaining actions inside a module?

### Central mailbox

- When will `jarvis.agent` be provisioned?
- What account or connection identity will own the Outlook connection?
- What send-as and mailbox permissions are required?
- What are the initial routing rules?
- How should original sender, recipient and conversation information be preserved?
- When should additional shared mailboxes be introduced?

### File intake

- Which SharePoint and OneDrive triggers are available in the target environment?
- Do the chosen triggers detect moves into a watched folder?
- Is scheduled reconciliation required?
- Is moving a source file from Non-Processed to Processed permitted as a lifecycle action?
- Validate the Job Manager operation schemas and lifecycle against the target SharePoint connector and tenant.
- Define detailed matching rules for any use-case-specific exceptions, especially cross-thread follow-ups and ambiguous file resubmissions.
- Verify how to construct and store direct Power Automate run-history links, and confirm team permissions to open them.

### Excel and storage

- [Decision 011](011-dataverse-data-layer.md): verify Dataverse entitlement, environment privileges, connector and CLI capabilities, capacity constraints and team access. Obtain the owner's storage decision before Phase 1.
- If Dataverse is approved, define authoritative records and Excel synchronization direction, keys, edit ownership and conflicts before implementation.

- Which workbooks use structured tables?
- How should multiple worksheets and arbitrary ranges be read?
- What specific writer/queue mechanism will be used when multiple processes need to update the same workbook?
- When should a SharePoint list be considered instead of Excel?
- Which output workbooks are explicitly allowed to be updated?

### AI and external endpoints

- Which Microsoft Copilot / AI Builder capabilities and credits are available?
- Is a LiteLLM endpoint approved for business content?
- How will files or extracted content be passed to LiteLLM?
- What authentication and network access will the VM-hosted agent require?
- What output schema will each AI backend return?
- Which content is permitted to be processed by each backend?

### Permissions and operations

- Which specific resources require an exception to central authentication?
- What data classifications and access boundaries apply?
- What permissions, licensing and identity capabilities will the requested BOT account have, and which flows should use it?
- What backup ownership and connection recovery arrangements are required?
- What monitoring, alerting and recovery process is required?

## Use-case-specific open points

See [Layer 4 - Complete use cases](../layers/layer-4-use-cases.md) for the detailed open points for attendance, resource requests and opportunity management.
