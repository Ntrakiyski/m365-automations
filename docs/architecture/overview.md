# Architecture overview

## Goal

Build a library of small, independently maintained Power Automate flows that can be combined into larger business processes.

Common triggers and data-processing capabilities should be reusable across teams. Business-specific logic should live in process modules and complete use-case orchestration, not be copied into every employee's flow.

## Four-layer model

### Layer 1 - Triggers

Independent flows that detect an event or receive an instruction.

Examples:
- Email arrives in a shared mailbox.
- A file appears in a SharePoint or OneDrive folder.
- A scheduled time is reached.
- A user starts a manual process.
- An HTTP request or webhook event is received.

A trigger flow should identify the event, collect the required event context and start the appropriate processing path. It should not absorb unrelated business logic.

### Layer 2 - Reusable capabilities

Independent flows that perform a well-defined operation.

Examples:
- Retrieve a cloud file.
- Extract content from an email, document or image.
- Analyze content with an approved AI backend.
- Validate and transform data.
- Search, create or update a business record.
- Send a notification or request clarification.
- Record processing history.

A reusable capability should have a clear input contract, output contract, configuration and failure behaviour.

### Layer 3 - Process modules

Reusable combinations of Layer 1 and Layer 2 flows that perform a coherent part of a business process.

Examples:
- Email intake and routing.
- Document processing pipeline.
- Record synchronization.
- Clarification and follow-up.
- Data preparation and Power BI synchronization.

A process module may contain one or more triggers and processing capabilities. It should be reusable where the same process pattern appears in multiple use cases.

### Layer 4 - Complete use cases

Complete business solutions composed from Layer 3 process modules.

Initial examples:
- Employee attendance management.
- Resource request management.
- Opportunity management.

The complete use case defines the business outcome, process sequence, business rules, ownership and reporting requirements. It should reuse existing process modules instead of rebuilding their functionality.

## Composition

```text
Layer 1: independent event entry points
             |
             v
Layer 2: independent reusable operations
             |
             v
Layer 3: reusable process modules
             |
             v
Layer 4: complete business use cases
```

The diagram represents logical composition, not a mandatory call chain. A process module may be triggered directly by an event, another flow or an HTTP endpoint. Some capabilities may be called synchronously as child flows; others may run independently.

## Independence and contracts

"Independent" means a flow can be maintained and reused without copying its implementation into every consumer. It does not mean that every flow must run without dependencies.

Each reusable flow should document:
- Purpose and responsibility.
- Trigger or invocation method.
- Required inputs and their types.
- Output and completion behaviour.
- Configuration JSON.
- Required connections and permissions.
- Retry, duplicate and error behaviour.
- Logging and correlation information.

Reusable flows should follow the common request/response contract documented in [Reusable flow contracts](../patterns/flow-contracts.md), adapting the payload to the capability while preserving the shared envelope.

## Power Platform Solution foundation

Power Platform Solutions are the standard container for new framework flows. Flow 1 currently lives outside a Solution and predates this decision; it is not evidence that the Solution approach has already been implemented. Whether to migrate Flow 1 is a separate decision.

Use solution-aware flows and connection references where appropriate. Use environment variables for environment-specific configuration such as endpoint URLs or resource identifiers when that is suitable. Keep credentials and secrets in approved secure connection or secret-management mechanisms, not ordinary configuration JSON.

Solutions provide the organizational foundation for reusable child flows and future movement between environments. They do not remove the need to plan connection ownership, permissions, licensing and deployment configuration.

## Parent and child flows

A parent flow coordinates a business process or process module. A child flow performs a reusable operation and returns a result when direct request/response behaviour is needed.

Not every flow needs to be a child flow. Event-driven flows can remain independent and communicate through HTTP/webhooks or other supported triggers.

See [Flow communication](../patterns/flow-communication.md).
