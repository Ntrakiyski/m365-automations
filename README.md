# M365 Automations

A reusable, cloud-first Microsoft 365 automation framework built with Power Automate.

The goal is to build business automations from independently maintained triggers, reusable capabilities and process modules, rather than duplicating complete flows for every team or use case.

## Current architecture

```text
LAYER 1 - TRIGGERS
  Email | SharePoint | OneDrive | Schedule | Manual | HTTP/Webhook
                         |
                         v
LAYER 2 - REUSABLE CAPABILITIES
  Retrieve | Extract | Analyze | Validate | Transform
  Read/Write records | Notify | Log | Retry
                         |
                         v
LAYER 3 - PROCESS MODULES
  Email intake and routing
  Document processing pipeline
  Record synchronization
  Clarification and follow-up
                         |
                         v
LAYER 4 - COMPLETE USE CASES
  Employee attendance management
  Resource request management
  Opportunity management
```

This is the current working architecture. It can evolve as implementation constraints are discovered.

## Start here

- [Project rules](rules.md)
- [Coding agent guide](AGENTS.md)
- [Project agent skills](.github/skills/)
- [Copilot repository instructions](.github/copilot-instructions.md)
- [Implementation build plan](docs/implementation/build-plan.md)
- [Business flow requirements library](docs/flows/index.md)
- [Planning session handoff and first Copilot task](docs/implementation/session-handoff.md)

## Documentation

- [Architecture overview](docs/architecture/overview.md)
- [Principles](docs/architecture/principles.md)
- [Layer 1 - Triggers](docs/layers/layer-1-triggers.md)
- [Layer 2 - Reusable capabilities](docs/layers/layer-2-capabilities.md)
- [Layer 3 - Process modules](docs/layers/layer-3-process-modules.md)
- [Layer 4 - Complete use cases](docs/layers/layer-4-use-cases.md)
- [Flow communication: child flows and HTTP](docs/patterns/flow-communication.md)
- [Reusable flow contracts](docs/patterns/flow-contracts.md)
- [Job Manager contract](docs/patterns/job-manager-contract.md)
- [Configuration and connections](docs/patterns/configuration-and-connections.md)
- [Cloud files, SharePoint, OneDrive and Excel](docs/patterns/cloud-files-and-connectors.md)
- [L1 individual flow requirements](docs/flows/L1/index.md)
- [Flow 1 - existing implementation reference](docs/flows/flow-1-email-forwarding.md)
- [Decision 001 - Power Platform Solutions](docs/decisions/001-power-platform-solutions.md)
- [Decision 002 - Common request/response contract](docs/decisions/002-common-flow-contract.md)
- [Decision 003 - Flow communication and concurrent execution](docs/decisions/003-flow-communication-and-concurrency.md)
- [Decision 004 - Connection ownership and authentication](docs/decisions/004-connection-ownership.md)
- [Decision 005 - Three-level configuration](docs/decisions/005-configuration-standard.md)
- [Decision 006 - SharePoint job queue and audit](docs/decisions/006-job-queue-and-audit.md)
- [Decision 007 - Tracking-only job queue MVP](docs/decisions/007-tracking-only-job-queue-mvp.md)
- [Decision 008 - Business-facing jobs and Power Automate run links](docs/decisions/008-business-jobs-and-run-links.md)
- [Decision 009 - Business request job creation and grouping](docs/decisions/009-business-request-job-grouping.md)
- [Decision 010 - Follow-up matching without cross-use-case job links](docs/decisions/010-follow-up-matching.md)
- [Decision 011 - Dataverse data foundation (conditional)](docs/decisions/011-dataverse-data-layer.md)
- [Implementation build plan](docs/implementation/build-plan.md)
- [Open decisions and questions](docs/decisions/open-questions.md)

## Current status

- Flow 1, personal email forwarding, is implemented and working as the first reusable template. It currently lives outside a Power Platform Solution.
- Power Platform Solutions are the chosen standard for new framework flows. Flow 1 predates this decision; whether to migrate it has not been decided.
- Reusable flows support concurrent runs: parallel by default for independent work, with writes to shared Excel workbooks serialized.
- The initial SharePoint job queue is tracking-only: parent flows control execution; no separate dispatcher or automatic retry engine in the MVP.
- Each new inbound business request/work item creates a business-facing job row. Follow-up emails belonging to that same request update the existing row; meaningful L1/L2 executions are visible as linked JOB_EVENTS.
- Dataverse is the preferred future structured data foundation, conditional on Phase 0 licensing, permissions and technical assessment; Excel remains the team-facing interface. SharePoint/Excel remain the accepted baseline until a revised storage decision is approved. See [Decision 011](docs/decisions/011-dataverse-data-layer.md).
- No global job-to-job relationship system in the MVP. Each use case keeps its own cloud Excel register; RR and OPI identifiers are used to look up and associate business records.
- A central shared mailbox named `jarvis.agent` has been requested as the initial email intake and outbound communication point. Its provisioning and final configuration are pending.
- The framework maintainer's employee account is the initial authentication identity for centrally maintained flows. A BOT account has also been requested; its production role is not yet decided.
- The other layers and modules are architectural candidates, not a claim that those flows have already been implemented.
- AI execution options (Microsoft Copilot/AI capabilities, LiteLLM-hosted models and a VM-hosted agent) depend on licensing, permissions, endpoint design and data-handling approval.

## Scope

- Microsoft cloud services and cloud-hosted processing.
- No local-file-based processing in the intended workflow.
- Source documents are retrieved and processed, not edited in place.
- Destination registers and output files may be created or updated when the use case requires it.
