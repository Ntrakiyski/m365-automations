# Copilot instructions for M365 Automations

Follow the root [AGENTS.md](../AGENTS.md) for the responsibility split, working method, task-specific skills and handoff requirements. The owner and ChatGPT define business requirements; the developer implements and validates them. Read the relevant skill in `.github/skills/` for CLI assessment, implementation or validation. Do not change business specifications without owner approval.

Before making changes, read:
1. `/rules.md` - mandatory project guardrails.
2. `/README.md` - repository map and current status.
3. Relevant files under `docs/architecture/`, `docs/layers/`, `docs/patterns/` and `docs/decisions/`.
4. `docs/layers/layer-4-use-cases.md` for the business requirements of UC01, UC02 and UC03.
5. `docs/flows/index.md` and the target flow's individual `index.md` for its owner-defined business scope, limits and acceptance criteria.

## Working method

- Treat `rules.md` and accepted decisions as authoritative.
- Do not expand scope or add infrastructure because it might be useful later.
- Treat the individual flow requirements as the business implementation boundary. Choose the technical approach yourself; do not invent additional business behavior, build every catalogue entry, or silently change its acceptance criteria. Report blockers and ask for approval if a requirement must change. Layer 2 and Layer 3 individual specifications will be defined with the owner before implementation.
- Distinguish accepted decisions, proposed designs and unresolved implementation details.
- Start with Phase 0 of `docs/implementation/build-plan.md`: assess the installed CLI and existing skills, their supported Power Automate operations, and their limitations. Report evidenced capabilities and unknowns before building.
- Do not audit or enumerate broad Microsoft 365 access, unrelated SharePoint sites, files, mailboxes or employee resources. Verify specific permissions and connector capabilities only when needed for an approved implementation operation.
- The maintainer will provide a dedicated SharePoint site for the two operational lists and use-case folders. Do not independently discover or select a different site, provision resources, or move existing workbooks during Phase 0.
- Ask before modifying existing flows or creating test resources to validate a CLI capability. Do not store tenant-specific URLs, credentials or business data in the public repository.
- Prefer standard Power Automate/Microsoft 365 connectors. Do not introduce direct Graph calls unless the documented requirement cannot be met with standard connectors and the user approves the permissions.
- Build new framework flows in a Power Platform Solution. Flow 1 is an existing flow outside a Solution; do not misrepresent or migrate it without approval.
- Keep the three-level configuration model: Solution environment variables, per-flow `Configuration EDIT HERE` JSON, and per-run request `payload`.
- Use the common request/response envelope for reusable flow calls.
- Prefer child flows for synchronous reusable operations and HTTP/webhooks for independent event-driven calls.
- Reuse one flow for concurrent callers. Parallelize independent work; serialize writes to shared Excel workbooks.
- Keep source files read-only. Only designated output registers/files may be created or updated.
- Use AI only when deterministic processing is insufficient and the AI capability is approved.
- Do not create per-employee flow copies unless individual authentication is genuinely required and no central connection can satisfy the requirement.
- Keep business Excel registers separate from the operational JOB_QUEUE/JOB_EVENTS lists.
- The MVP Job Manager is tracking-only. Do not build a dispatcher, worker pool, scheduler, leases or automatic retry engine.
- One JOB_QUEUE row represents one incoming business request/work item. Follow-ups update that job; distinct requests remain distinct even if they share an OPI ID.
- Do not build a global job-to-job graph or AI fuzzy matching in the MVP.
- Record meaningful L1/L2 flow executions in JOB_EVENTS, including the exact Power Automate run ID and direct run-history link where the environment exposes them. Verify the run URL format rather than guessing it.
- Do not store sensitive email/document content, credentials or tokens in the job lists.

## Implementation quality

For each flow or list:
- Document purpose, trigger/invocation, inputs, outputs, configuration, connection identity and permissions.
- Validate the request payload and configuration before processing.
- Use stable identifiers and make repeated requests safe.
- Handle failures and partial writes visibly.
- Test the real connector behaviour in the target environment.
- Record any actual limitations and ask the user before changing an accepted architectural decision.

Do not claim that a Power Automate flow, SharePoint list, connection, mailbox or permission has been created until it has been created and verified in the target tenant.
