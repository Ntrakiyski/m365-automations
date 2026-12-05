---
name: power-automate-cli-assessment
description: Assess or troubleshoot the existing Power Automate CLI, installed skills, and supported commands before implementation. Use for Phase 0, capability gaps, solution and child-flow support, import/export, configuration, and run-history access. Distinguish tool support from actual permissions and verified behavior.
---

# Power Automate CLI assessment

Read [AGENTS.md](../../../AGENTS.md) and [Phase 0](../../../docs/implementation/build-plan.md). The input is the installed CLI and existing skills, plus the required project capabilities. The output is an evidence-based technical capability matrix, not a tenant-wide access audit.

## Procedure

1. Identify the actual CLI and version, existing relevant skills, and their available command/help documentation. Inspect only the tooling and approved existing implementation, including [Flow 1](../../../docs/flows/flow-1-email-forwarding.md) where useful. Do not invent a CLI name, syntax or flag.
2. Check support for creating, reading, updating and exporting cloud flows; solution management; parent/child invocation; triggers, actions, expressions and conditions; connections and connection references; environment variables; HTTP entry points; enabling/disabling; run/test operations; run history and exact run links; SharePoint list operations needed for the Job Manager.
3. For each capability, identify the relevant command or existing skill, prerequisites, evidence, and limitations. Distinguish CLI limitations from connector, platform, licensing and permission restrictions.
4. Prefer non-mutating checks and existing documentation. A documented command is not proof of successful execution. Do not enumerate unrelated sites, drives, mailboxes or employee resources. Do not create a test resource, change a live flow or run an action with external side effects without approval.
5. Where a capability is missing, suggest the smallest approved alternative, manual step or focused validation. Do not install new tooling, request broader permissions or redesign the architecture without approval.
6. Stop after the assessment unless the owner has separately authorized an implementation task.

## Report format

| Required capability | CLI/skill and command | Support | Evidence | Constraint or next step |
|---|---|---|---|---|
| Example: invoke a child flow | Actual discovered command | Direct / workaround / manual / unknown | Verified read-only / documented / unverified | Focused action or blocker |

Summarize proven capabilities, unresolved items, and recommended technical approach. Record exact version and source of command knowledge. Redact sensitive identifiers, endpoints, tokens and output. Use a sanitized repo report only; keep tenant-specific evidence in an approved private location.

## References

- [Build plan](../../../docs/implementation/build-plan.md)
- [Flow communication](../../../docs/patterns/flow-communication.md)
- [Configuration and connections](../../../docs/patterns/configuration-and-connections.md)
- [Power Automate documentation](https://learn.microsoft.com/en-us/power-automate/)
