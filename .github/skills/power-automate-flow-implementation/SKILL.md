---
name: power-automate-flow-implementation
description: Implement or modify an approved Microsoft Power Automate flow or process module from its business specification. Use when building L1 triggers, L2 reusable capabilities, L3 process modules, the tracking-only Job Manager, or integrating an approved use case. Preserve the owner-defined scope, contracts and acceptance criteria.
---

# Power Automate flow implementation

Read [AGENTS.md](../../../AGENTS.md), [rules.md](../../../rules.md), the target flow's `index.md` in [the flow library](../../../docs/flows/index.md), and relevant accepted decisions. For the Job Manager, use its existing contract. If a business specification is missing or conditional, do not implement it until the owner confirms the scope and dependencies. Technical design is the developer's responsibility; business design is not.

## Before building

1. Identify the requested flow ID, business outcome, permitted inputs/outputs, scope limits, acceptance criteria and deployment target. Check for an existing implementation to reuse or update. Do not rebuild working Flow 1 or create all catalogue entries by default.
2. Review the CLI capability assessment and installed skills. Verify actual commands and connector support. If an implementation-critical capability is unknown, apply the CLI assessment skill.
3. Select the simplest approach satisfying the requirement. Explain the chosen approach and any material trade-off. Resolve routine technical details independently; request owner approval for scope changes, permissions expansion, new services, production activation or modifications outside the authorized task.

## Implement

- Use standard Microsoft connectors first; new framework flows are solution-aware. Prefer child flows for direct reusable request/response, independent events or approved HTTP where appropriate.
- Preserve the [common request/response envelope](../../../docs/patterns/flow-contracts.md). Use one stable correlation context per process and unique invocation IDs; normalize external events where applicable.
- Apply the three configuration levels: environment variables, `Configuration EDIT HERE`, runtime payload. Validate configuration and input; never embed credentials or allow runtime parameters to bypass resource scope.
- Keep triggers focused on intake/handoff, reusable capabilities focused on their agreed operations, and business mappings in the applicable process. Do not force a physical flow per catalogue entry.
- Use stable source/business identifiers; handle duplicate deliveries, stale updates and partial failures. Parallelize independent operations and serialize writes to the same workbook.
- Use the existing authorized connection model and designated workspace. The shared mailbox and BOT account remain pending unless verified otherwise. Do not activate email intake against an unprovisioned mailbox.
- Keep the source documents unchanged. Write only to approved destinations. AI and direct Graph are not default dependencies.
- For job tracking, call L2.20 rather than writing independent queue logic. Preserve one job per incoming business request, associate reliable follow-ups with that job, and keep business Excel records separate. Do not add a dispatcher or global relationship graph.

## Deliver

Use the validation skill before claiming completion. Save technical notes alongside the approved flow's business `index.md` as `implementation.md` when needed. Record the chosen technical approach, dependencies, configuration keys, sanitized commands, deployment status, and test evidence. Do not overwrite the business requirements or change acceptance criteria to fit the implementation.

If implementation is blocked, report the exact requirement, verified limitation, attempted approach and minimum options. Do not silently substitute another business outcome.

## References

- [Architecture overview](../../../docs/architecture/overview.md)
- [Configuration and connections](../../../docs/patterns/configuration-and-connections.md)
- [Flow communication](../../../docs/patterns/flow-communication.md)
- [Cloud files and connectors](../../../docs/patterns/cloud-files-and-connectors.md)
- [Job Manager contract](../../../docs/patterns/job-manager-contract.md)
