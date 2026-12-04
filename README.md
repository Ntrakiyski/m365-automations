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

## Documentation

- [Architecture overview](docs/architecture/overview.md)
- [Principles](docs/architecture/principles.md)
- [Layer 1 - Triggers](docs/layers/layer-1-triggers.md)
- [Layer 2 - Reusable capabilities](docs/layers/layer-2-capabilities.md)
- [Layer 3 - Process modules](docs/layers/layer-3-process-modules.md)
- [Layer 4 - Complete use cases](docs/layers/layer-4-use-cases.md)
- [Flow communication: child flows and HTTP](docs/patterns/flow-communication.md)
- [Configuration and connections](docs/patterns/configuration-and-connections.md)
- [Cloud files, SharePoint, OneDrive and Excel](docs/patterns/cloud-files-and-connectors.md)
- [Flow 1 - Personal email forwarding](docs/flows/flow-1-email-forwarding.md)
- [Decision 001 - Power Platform Solutions](docs/decisions/001-power-platform-solutions.md)
- [Open decisions and questions](docs/decisions/open-questions.md)

## Current status

- Flow 1, personal email forwarding, is implemented and working as the first reusable template inside a Power Platform Solution.
- Power Platform Solutions are the standard container for this framework's flows. Flow 1 confirms the existing setup.
- A central shared mailbox named `jarvis.agent` has been requested as the initial email intake and outbound communication point. Its provisioning and final configuration are pending.
- The other layers and modules are architectural candidates, not a claim that those flows have already been implemented.
- AI execution options (Microsoft Copilot/AI capabilities, LiteLLM-hosted models and a VM-hosted agent) depend on licensing, permissions, endpoint design and data-handling approval.

## Scope

- Microsoft cloud services and cloud-hosted processing.
- No local-file-based processing in the intended workflow.
- Source documents are retrieved and processed, not edited in place.
- Destination registers and output files may be created or updated when the use case requires it.
