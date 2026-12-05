# M365 Automations - Rules

These are the project guardrails. Follow them when designing, building or changing flows. Accepted decisions in `docs/decisions/` provide the detailed rationale and implementation references. If a requirement conflicts with these rules or an accepted decision, stop and ask rather than silently changing the architecture.

## 1. Stay within the business outcomes

The three initial use cases are:
- **UC01 - Attendance:** consolidate Workday attendance/absence exports into the agreed master Excel workbook and update the separate Power BI source workbook.
- **UC02 - Resource requests:** extract information from emails, threads, attachments and screenshots; maintain one Excel record per Resource Request ID, associated with its Opportunity ID.
- **UC03 - Opportunity tracking:** maintain the team's existing opportunity Excel register from shared mailbox activity, including owner, status, latest update and history.

Do not invent additional business requirements, replace the agreed Excel registers, or change the use-case outcomes without approval.

## 2. Reuse common functionality; do not build a flow for every action

- Keep common trigger and processing functionality independent and centrally maintained.
- Combine reusable flows into process modules and complete use cases.
- The four agreed layers are sufficient: Layer 1 Triggers, Layer 2 Reusable Capabilities, Layer 3 Process Modules, Layer 4 Complete Use Cases.
- These layers describe logical responsibilities, not a mandatory call chain.
- A row in a capability inventory does not automatically require a separate flow. Extract a standalone flow only when it has a clear contract and genuine reuse.
- Keep small, one-off steps inside their process module.
- Do not add more architecture layers or infrastructure unless a real requirement demonstrates the need.

## 3. Keep the implementation simple

The initial framework is Power Automate and Microsoft 365 cloud services.

- Prefer standard Microsoft connectors.
- Do not make Microsoft Graph a default dependency. Use it only when standard connectors cannot meet a confirmed requirement and the permissions are approved.
- Do not introduce a separate dispatcher, worker pool, scheduler, lease system, automatic retry engine, global job graph, or custom orchestration platform in the initial MVP.
- Do not introduce AI where deterministic processing is sufficient.
- Do not build speculative features for possible future use cases.

## 4. Cloud-first and source preservation

- Work with files stored in SharePoint or OneDrive for Business and other approved cloud services.
- Do not depend on local file uploads or a user's local filesystem.
- Retrieve and extract source content; do not edit source documents or source workbooks in place.
- Create or update only explicitly designated output files, registers or records.
- Moving an intake file to a Processed folder is a separate file-lifecycle action. Do it only after successful processing and where the use case allows it.

## 5. Business data and operational tracking are separate

Each use case keeps its own cloud Excel register as its business data source:
- UC01: attendance master workbook and separate Power BI source workbook.
- UC02: resource request register.
- UC03: opportunity register.

The SharePoint `JOB_QUEUE` and `JOB_EVENTS` lists are the operational control plane. They do not replace the business Excel registers.

**One JOB_QUEUE row per incoming business request/work item does not mean one Excel row per incoming email.** The business register follows its own entity and key rules. For example, UC02 remains one business record per Resource Request ID, even when several emails contribute information to it.

Use exact RR ID and OPI ID values to look up and associate business records in the relevant use-case register. An OPI ID can relate to multiple RR IDs and multiple independent requests.

## 6. Job tracking rules

- Every new incoming business request/email or equivalent file submission creates a business-facing JOB_QUEUE row.
- A follow-up email belonging to the same request updates the existing job and appends JOB_EVENTS; it does not create another job.
- Separate requests remain separate jobs even when they share an Opportunity ID.
- First use the Outlook conversation/thread ID to recognize same-thread follow-ups.
- For cross-thread matching, use exact request identifiers such as RR ID and the relevant use-case Excel register.
- OPI ID is a related opportunity reference. Do not use OPI ID alone to merge separate requests.
- Do not create a global job-to-job relationship graph in the MVP.
- Do not add AI fuzzy matching in the MVP. If exact matching is inconclusive, ask a human rather than silently merging or inventing a relationship.
- JOB_QUEUE is business-facing: show the use case, business request, current stage, status, owner and outcome in language the team understands.
- JOB_EVENTS is technical: record meaningful L1/L2 flow executions and milestones, including exact Power Automate run IDs and clickable run-history links where available.
- Record meaningful flow executions, not every internal Power Automate action.

## 7. Tracking-only Job Manager MVP

Use two SharePoint Lists:
- `JOB_QUEUE`: one current-state record per business request/work item.
- `JOB_EVENTS`: append-only application-level execution and milestone history.

Use one centrally maintained Layer 2 Job Manager child flow as the interface for creating/updating jobs and appending events. Other flows must not implement their own variations of queue-writing logic.

For the MVP:
- Parent/process flows control execution.
- The Job Manager records and returns job state; it does not dispatch or execute work.
- No separate dispatcher, worker pool, automatic retry scheduler, leases or priority scheduling.
- Keep the two-list design lightweight.
- Append an event for meaningful job state changes and L1/L2 executions.
- Store sanitized diagnostic information and references, not email bodies, document contents, credentials or tokens.
- SharePoint does not provide a transaction across both lists. Handle partial failures and retries explicitly; do not report success if a required audit write failed.

## 8. Configuration and authentication

Use three configuration levels:
1. **Global:** Power Platform Solution environment variables for shared environment-specific values.
2. **Flow:** a small, validated JSON object near the beginning of each reusable flow, named `Configuration EDIT HERE`.
3. **Runtime:** per-execution parameters inside the common request envelope's `payload`.

Credentials, tokens and secrets never belong in ordinary JSON.

New framework flows belong in a Power Platform Solution. Flow 1 currently lives outside a Solution; do not claim it is already solution-aware or migrate it without a separate decision.

The framework maintainer's employee account is the initial authentication identity for centrally maintained flows. Employee-specific authentication is an exception, not the default. The requested BOT account and `jarvis.agent` shared mailbox have not yet been provisioned; do not assume their final roles.

## 9. Flow communication and concurrency

- Use child flows for direct reusable operations when the caller needs a result.
- Use HTTP/webhooks for independent event-driven communication or calls from external services/VM agents.
- Use the common request/response envelope from `docs/patterns/flow-contracts.md`.
- Reuse the same flow for multiple callers; do not create copies to support concurrency.
- Parallel execution is the default for independent work.
- Serialize writes to a shared Excel workbook. Coordinate writes to other shared records when conflicts are possible.
- Apply concurrency control at the narrowest point that protects a shared resource.

## 10. AI is optional and provider-independent

- First determine whether deterministic extraction/validation is sufficient.
- Use AI only where source material or ambiguity requires it, and only when licensing, permissions and data handling are approved.
- Potential backends are approved Microsoft AI capabilities, a LiteLLM endpoint, or a VM-hosted agent.
- Keep the calling flow independent of the chosen AI provider through a defined input/output contract.
- Never let uncertain AI output silently become an authoritative RR ID, OPI ID, owner or business status.

## 11. Build and change discipline

- Read this file, the relevant architecture docs, accepted decisions and the specific use-case requirements before implementing.
- Inspect the actual Power Automate environment, connector capabilities, permissions and existing flows before choosing implementation details.
- Build incrementally. Implement one reusable capability or process module at a time.
- Reuse existing working flows where appropriate; do not rewrite Flow 1 just to fit the new documentation.
- Test normal, duplicate, retry, failure and concurrency paths.
- Update the relevant flow documentation and decision records when implementation reveals a material constraint or a new decision is accepted.
- Do not claim that a flow, list, connection, mailbox or environment resource exists until it has actually been created and verified.
- Ask before making changes that affect existing production flows, permissions, source data or business records.
