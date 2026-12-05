# Layer 1 - Trigger flows

Layer 1 contains independent event entry points. A trigger flow detects an event, captures the necessary context and starts the relevant processing path.

It should not contain business-specific processing that belongs in reusable capabilities or process modules.

## Trigger inventory

| ID | Trigger flow | Event or purpose |
|---|---|---|
| L1.01 | Personal Outlook forwarding | Detect relevant email in an employee's personal mailbox and forward it to an approved central mailbox. |
| L1.02 | Shared mailbox email intake | Start processing when an email arrives in `jarvis.agent` or another configured shared mailbox. |
| L1.03 | SharePoint file arrival | Detect a file entering a designated SharePoint intake location. |
| L1.04 | OneDrive file arrival | Detect a file entering a designated OneDrive for Business intake location. |
| L1.05 | Scheduled trigger | Start processing at a configured interval or calendar schedule. |
| L1.06 | Manual trigger | Allow an authorized user or process to start a flow explicitly. |
| L1.07 | SharePoint list event | React to creation or modification of a SharePoint list item. |
| L1.08 | HTTP request trigger | Receive an HTTP request with a defined JSON payload and start a flow. |
| L1.09 | External webhook subscription | Receive events from an external service that supports webhook subscriptions, using an appropriate connector or integration. |
| L1.10 | Shared mailbox change reconciliation | Proposed conditional UC03 requirement: observe later mailbox changes where supported; may reuse scheduled/manual entry points rather than require a new physical flow. |

See the [individual Layer 1 business requirements](../flows/L1/index.md) for scope, status, limits and acceptance criteria. The catalogue does not mandate ten physical flows.

## File arrival: created versus moved

The business requirement is usually that a file has **appeared in an intake folder**, not merely that a new file was created somewhere.

Possible ways a file can appear:
- A user uploads a new file.
- A user creates a file directly in the folder.
- A file is copied into the folder.
- An existing file is moved into the folder.

A connector trigger named "When a file is created" should not automatically be assumed to detect every move into a folder. Trigger behaviour varies by connector and by the way the file is moved.

Before selecting the trigger:
1. Test upload into the target folder.
2. Test create directly in the target folder.
3. Test copy into the target folder.
4. Test move from another folder in the same drive or library.
5. Test move from another library or drive.
6. Confirm whether updates to an existing file cause additional runs.

For reliable intake, consider a combination of:
- Event-driven trigger where its behaviour is proven.
- Scheduled reconciliation of the intake folder.
- A processing registry that records source item identifiers and processing status.
- A controlled submission process that requires files to be uploaded directly into the intake folder.

Graph change notifications or delta queries may be evaluated if standard connectors cannot expose the required events and the permissions are approved.

## Shared mailbox intake

The initial central mailbox is `jarvis.agent`.

It is intended to:
- Receive approved emails routed for processing.
- Act as the central entry point for email-based workflows.
- Allow content-based routing into different process modules.
- Send outbound communication from a controlled mailbox.

The mailbox has been requested; its availability and connector configuration must be confirmed.

## HTTP and webhook entry points

Power Automate can expose a flow through the **When an HTTP request is received** trigger. Another flow or an external service can call that endpoint and pass a JSON payload.

This provides a connection point between independent flows and services. See [Flow communication](../patterns/flow-communication.md) for when to use HTTP versus child flows.

## Trigger design requirements

Every trigger flow should define:
- Event source and scope.
- Connection identity.
- Filters and configuration.
- Event payload or source identifiers passed downstream.
- Duplicate-event handling.
- Correlation ID or another way to trace the event.
- Expected response or acknowledgement.
- Error and retry behaviour.

A trigger should pass enough context for downstream processing without unnecessarily duplicating the full business logic.
