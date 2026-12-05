# Shared flow principles

These principles guide the design and expansion of the reusable M365 automation framework.

## 1. Independent reusable flows

Keep trigger flows and data-processing flows independent wherever practical.

- Layer 1 detects events and provides entry points.
- Layer 2 performs reusable operations.
- Layer 3 combines these into reusable process modules.
- Layer 4 combines process modules into complete use cases.

Do not create a separate copy of common functionality for every team or employee.

## 2. Use Power Platform Solutions as the standard container

Organize new framework flows inside Power Platform Solutions. Flow 1 currently lives outside a Solution and predates this decision; it is not evidence that the Solution approach has already been implemented. Whether to migrate Flow 1 is a separate decision. Unless a documented technical or administrative constraint requires an exception, new flows should use the Solution approach.

Use solution-aware flows and connection references where appropriate. Consider environment variables for values that differ between environments, such as endpoint URLs, site identifiers or resource locations. Keep secrets and credentials out of ordinary configuration JSON.

A Solution is the packaging and lifecycle foundation; it does not by itself solve connection ownership, permissions, licensing or deployment configuration.

## 3. Use a common request/response contract

Reusable flows should use the agreed common request and response envelope documented in [Reusable flow contracts](../patterns/flow-contracts.md). Keep flow-specific information inside the `payload` on requests and `data` on responses. Preserve the request identifier and correlation identifier so calls can be traced across modules.

## 4. Centralize what changes

Maintain shared business logic centrally so an improvement can benefit every consumer.

Prefer configuration changes and updates to a central reusable flow over updating many independent copies.

## 5. Copy only stable flows

Flow copies are exceptions, not the default distribution model.

Copy a flow only when:
- It genuinely requires an individual's own Microsoft authentication or mailbox context.
- A shared connection or central service cannot reasonably satisfy the requirement.
- The flow's behaviour is highly stable and expected to change rarely.

Flow 1, personal email forwarding, is an example of a suitable template for this pattern. Its copies are independent and are not automatically synchronized.

Avoid employee-specific authenticated flows wherever possible. A pattern that works for one employee must not become a maintenance burden when twenty employees need the same capability.

## 6. Central email control through jarvis.agent

The initial design uses a shared mailbox named `jarvis.agent` as the central email entry and communication point.

Planned responsibilities:
- Receive emails routed to the mailbox.
- Provide one controlled intake point for central processing.
- Allow routing decisions to be made from email content and metadata.
- Send outbound emails from the same mailbox.
- Keep initial processing and maintenance under central control.

The mailbox has been requested; provisioning and configuration are pending.

The architecture may introduce additional shared mailboxes later, for example when separate business domains, teams or access boundaries require them.

## 7. Configuration over duplication

Use three levels: shared environment-specific settings in Solution environment variables, flow-specific defaults in the editable configuration JSON, and per-execution runtime parameters in the request payload. Runtime parameters do not modify persistent configuration or bypass resource permissions. See [Decision 005](../decisions/005-configuration-standard.md).

Every reusable flow should begin with a clearly identifiable configuration section, preferably a JSON object in a Compose action similar to Flow 1.

Use configuration for flow-specific values such as:
- Processing mode.
- Input and output expectations.
- Filters and matching criteria.
- Destination mailbox, folder or register.
- Required fields.
- AI backend and task options.
- Behaviour flags.

Keep the configuration small, explicit and validated. Do not put passwords, tokens, client secrets or user authentication material in the JSON.

## 8. Keep authentication in connections

Authentication belongs in the relevant Power Automate connector connection, connection reference, approved service identity or secured endpoint configuration.

The flow's JSON describes what the flow should do. It does not replace the authentication model.

Do not assume that access to a flow automatically grants access to the mailbox, SharePoint site, OneDrive, workbook or other resource used by that flow.

The framework maintainer authenticates centrally maintained flows with their employee account by default. Employee-specific connections and shared flows with employee co-ownership are exceptional, used only when the central identity cannot appropriately access the required resource. A dedicated BOT account and shared mailbox have been requested; their exact roles and permissions remain to be evaluated after approval. See [Decision 004](../decisions/004-connection-ownership.md).

## 9. Cloud-first processing

All intended workflow inputs, processing and outputs are in Microsoft cloud services or approved cloud-hosted services.

- Retrieve source files from SharePoint or OneDrive.
- Extract and use their content in the workflow.
- Create output files where required.
- Do not depend on a user's local filesystem or local uploads as part of the design.

## 10. Preserve source files

Source documents and source workbooks are read-only inputs. Retrieve, extract and use their content, but do not edit the source file in place.

Output registers and destination workbooks are different: they may be created or updated when that is the explicit purpose of the workflow.

Moving a source file between intake and processed folders is a separate file-lifecycle operation, not an edit to its contents. Confirm whether such moves are permitted for each use case.

## 11. Provider-independent AI capability

AI-dependent capabilities should not be permanently tied to one provider.

For document and image understanding, the same reusable capability may route to:
- An approved Microsoft Copilot or AI Builder capability.
- An HTTP endpoint backed by a vision-capable model through LiteLLM.
- An HTTP endpoint to a VM-hosted agent for more complex reasoning or multi-step work.

The selected backend should return a documented, predictable result to the calling flow. Licensing, permissions, model capability, file transfer and data-handling approval must be confirmed before production use.

## 12. Prefer standard Microsoft connectors

Use available Power Automate and Microsoft 365 connectors where they satisfy the requirement.

Do not make direct Microsoft Graph integration a default dependency. Consider Graph or another integration only when the available connectors cannot expose the required data or events and the required permissions are approved.

## 13. Stable identifiers and safe updates

- Use stable business identifiers to distinguish create from update.
- Use source message or file identifiers to detect repeated submissions.
- Make retries safe and idempotent where possible.
- Do not let an older event overwrite newer business information.
- Coordinate concurrent writes to shared Excel workbooks.
- Keep processing outcomes and failures visible.

## 14. Traceability

Use two central SharePoint Lists: JOB_QUEUE for current job state and JOB_EVENTS for append-only application audit history. Start with a lightweight implementation and expand as needed. A reusable Layer 2 Job Manager is the proposed common interface. See [Decision 006](../decisions/006-job-queue-and-audit.md).

Record enough information to understand:
- What triggered the process.
- Which source items were used.
- Which flow or module processed them.
- When processing started and finished.
- What records were created or changed.
- Whether clarification or retry is required.
- What failed and where.

Actor-level history must come from a source that actually exposes the actor. Do not infer who changed an Outlook category or moved a message if the connector does not provide that information.

## 15. Human clarification instead of guessing

Missing, conflicting or ambiguous business identifiers should produce a visible clarification request.

AI may suggest a likely match, but an uncertain suggestion must not silently become the authoritative business identifier.

## 16. Least privilege

Give people and flows access according to role, business need and data sensitivity.

Do not grant access to every mailbox, folder, workbook or dataset simply because someone can use a workflow.

## 17. Extract genuine shared capabilities

The capability inventory is a catalogue of responsibilities, not a requirement to create a separate flow for every line immediately.

Create a standalone reusable flow when it has a clear contract and genuine reuse. Keep small one-off steps inside a process module when extracting them would add unnecessary complexity.

## 18. Reuse concurrently, coordinate shared writes

A reusable cloud flow can serve multiple callers at the same time. Each invocation runs independently with its own inputs and action context; do not create copies merely to support concurrent use.

Separate runs can still contend for shared resources. Coordinate writes to shared Excel workbooks and records, and respect connector/API throttling. Prefer parallel processing for independent work and serialize only the shared write stage when necessary.
