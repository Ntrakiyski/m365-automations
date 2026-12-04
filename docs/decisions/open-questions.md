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
| Configuration | Put an editable, validated JSON configuration near the beginning of each reusable flow. |
| Authentication | Keep authentication in Power Automate connections or secured endpoint configuration, not in the JSON. |
| AI | Keep the processing capability provider-independent: approved Microsoft AI, LiteLLM endpoint or VM-hosted agent. |
| Files | Cloud-first. Retrieve and process source files; do not edit source files in place. |
| Outputs | Create or update designated output files and registers as required. |
| Communication | Support both child flows and HTTP/webhook communication. Use child flows for direct request/response; use HTTP/webhooks for independent event-driven invocation. |
| Concurrent execution | Reusable cloud flows can have multiple independent runs. Coordinate writes to shared resources, especially Excel workbooks. |
| Data integrity | Stable keys, duplicate detection, safe retries, processing history and human clarification. |

## Resolved decisions

- [Decision 001 - Power Platform Solutions as the standard](001-power-platform-solutions.md): accepted for new framework flows. Flow 1 currently lives outside a Solution; migration has not been decided.
- [Decision 002 - Common request/response contract](002-common-flow-contract.md): accepted. Reusable flow calls use the shared request/response envelope.
- [Decision 003 - Flow communication and concurrent execution](003-flow-communication-and-concurrency.md): accepted. Support child flows and HTTP/webhooks; allow concurrent runs where inputs and outputs are independent, and coordinate shared writes.

## Questions to resolve

### Architecture and orchestration

- For each specific capability, should it be a synchronous child flow or an independently triggered HTTP/event flow?
- What identifiers should be included for correlation and idempotency?
- How should a process module report completion, failure or a pending human response?
- Which reusable capabilities genuinely deserve separate flows versus remaining actions inside a module?
- Confirm the concurrency operating policy: parallel execution for independent work, with shared Excel/workbook writes serialized.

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
- What processing registry will prevent repeat processing?

### Excel and storage

- Which workbooks use structured tables?
- How should multiple worksheets and arbitrary ranges be read?
- How will concurrent writes be coordinated?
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

- Which connections can be centrally managed?
- When is employee-delegated authentication genuinely necessary?
- What data classifications and access boundaries apply?
- Who owns each production flow and connection?
- What monitoring, alerting and recovery process is required?

## Use-case-specific open points

See [Layer 4 - Complete use cases](../layers/layer-4-use-cases.md) for the detailed open points for attendance, resource requests and opportunity management.
