---
name: power-automate-cli-assessment
description: Assess or troubleshoot the existing Power Automate CLI, installed skills, and supported commands before implementation. Use for Phase 0, capability gaps, solution and child-flow support, import/export, configuration, and run-history access. Distinguish tool support from actual permissions and verified behavior.
---

# Power Automate CLI assessment

Read [AGENTS.md](../../../AGENTS.md) and [Phase 0](../../../docs/implementation/build-plan.md). The input is the installed CLI and existing skills, plus the required project capabilities. The output is an evidence-based technical capability matrix, not a tenant-wide access audit.

## Tool candidates and constraints

Assess these tools in the actual **local** GitHub Copilot app or CLI session. Use the existing employee identity; assume no Entra application registration, administrator privileges, admin assistance, or new consent grants. The requested shared mailbox and BOT account remain pending. A tool being installed does not prove that its required operations are authorized or functional.

| Tool | Priority | What to validate |
|---|---|---|
| GitHub Copilot desktop app or CLI | Required (choose one local agent surface) | Repository instructions, project skills, plugin/MCP discovery, terminal access, execution and tool approval settings. |
| Microsoft Power Automate plugin (FlowAgent MCP) | Primary | Flow creation and editing, solution-aware flows, child-flow creation/invocation, connectors and connections, publish/disable, validation, run history, action-level errors, safe retest and repair. |
| Azure CLI (`az`) | Required by Power Automate plugin | Existing work-account sign-in and ability to obtain a Power Automate token without exposing token contents. |
| Node.js | Required by plugin (18+ per current documentation) | Installed compatible runtime; use the supported version for the installed plugin. |
| Power Platform CLI (`pac`) | High | Interactive user authentication, authorized Solution operations, connection references/environment variables where supported, solution export/import/packaging. |
| Microsoft Dataverse plugin | High for feasibility assessment | Solution management and potential business data foundation; verify existing identity, environment, actual license entitlement, security roles, table/record capabilities and connector rights. |
| GitHub CLI (`gh`) and Git | Useful | Local repository operations, commits and review workflow; do not file public diagnostics containing corporate information. |

Official setup commands for reference; inspect existing installation first and obtain approval before installing or changing tools. In the desktop app use Customize > Plugins or the official plugin install link instead of assuming CLI installation is required.

```bash
copilot plugin marketplace add microsoft/power-platform-skills
copilot plugin install power-automate@power-platform-skills
az login --allow-no-subscriptions
az account get-access-token --resource https://service.flow.microsoft.com --query expiresOn --output tsv
pac auth create
```

The token check outputs expiry only. Do not print or persist access tokens. PAC interactive authentication may require user sign-in. Use the intended environment when a target is supplied. For the Power Automate plugin check /setup, /create-flow, /build-flow, /manage-flows, /debug-flow and /diagnose-flow as available in the installed version. Keep assessment non-mutating; do not invoke build, publish, repair or execution operations during Phase 0 without explicit approval.

### Avoid as default dependencies

- CLI for Microsoft 365 (PnP `m365`): requires an Entra application registration; exclude unless an existing approved application and delegated permissions are supplied.
- Custom Microsoft Graph apps, new app registrations, service principals, admin consent and privileged PowerShell/admin commands: outside the current access model. Do not attempt to bypass tenant restrictions.
- Do not use `pac power-automate` as the assumed maker flow-authoring interface; inspect its actual commands and privilege requirements. Prefer the official Power Automate plugin for flow authoring.
- Do not install every Power Platform plugin or introduce extra infrastructure. Use standard Microsoft connectors for runtime Outlook, SharePoint and Excel operations.

### End-to-end autonomy assessment

Evaluate the ability to close the engineering loop: read requirements -> implement -> validate definition -> run approved test -> inspect flow run/action errors -> independently verify expected business output in the approved destination -> repair -> retest -> document evidence. Check each link separately, including solution-aware child flows, run history and direct links, SharePoint list/schema/folder provisioning, and Excel read/write verification. A successful save, publish, or HTTP acknowledgement is not proof of correct business behavior.

Report which steps Copilot can perform autonomously, which require approved test resources or user intervention, and which remain unsupported. Escalate only for genuine blockers, business decisions, necessary permissions, interactive authentication or approval boundaries. Do not promise full autonomy or work around security policy. Use bounded repair/retest cycles during approved implementation, not Phase 0.

## Procedure

1. Identify the actual CLI and version, existing relevant skills, and their available command/help documentation. Inspect only the tooling and approved existing implementation, including [Flow 1](../../../docs/flows/flow-1-email-forwarding.md) where useful. Do not invent a CLI name, syntax or flag.
2. Check support for creating, reading, updating and exporting cloud flows; solution management; parent/child invocation; triggers, actions, expressions and conditions; connections and connection references; environment variables; HTTP entry points; enabling/disabling; run/test operations; run history and exact run links; SharePoint list operations needed for the Job Manager.
3. For each capability, identify the relevant command or existing skill, prerequisites, evidence, and limitations. Distinguish CLI limitations from connector, platform, licensing and permission restrictions.
4. Prefer non-mutating checks and existing documentation. A documented command is not proof of successful execution. Do not enumerate unrelated sites, drives, mailboxes or employee resources. Do not create a test resource, change a live flow or run an action with external side effects without approval.
5. Where a capability is missing, suggest the smallest approved alternative, manual step or focused validation. Do not install new tooling, request broader permissions or redesign the architecture without approval.
6. Stop after the assessment unless the owner has separately authorized an implementation task.

## Dataverse feasibility gate

Follow [Decision 011](../../../docs/decisions/011-dataverse-data-layer.md). Assess whether Dataverse can become the structured data foundation while Excel remains the team interface. Use existing delegated authentication and approved tools. Distinguish authentication, license entitlement, environment authorization, connector rights and technical tool support. Verify only the intended environment and required operations; a successful sign-in or visible table is not proof of production entitlement or write permission. Identify team access and Excel synchronization constraints. Keep checks non-mutating; seek approval for a controlled test if necessary. Report findings, unknowns and a recommendation (Dataverse feasible, SharePoint/Excel baseline, or blocked pending clarification). Do not provision either storage backend in Phase 0. Obtain the owner's approval before changing the storage decision.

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
- [Official Power Automate plugin](https://microsoft.github.io/power-platform-skills/plugins/power-automate/)
- [Plugin setup and limitations](https://learn.microsoft.com/en-us/power-automate/power-automate-plugin-external-tools)
- [PAC authentication](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/auth)
- [PAC solution commands](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/solution)
- [Optional Dataverse plugin](https://microsoft.github.io/power-platform-skills/plugins/dataverse/)
- [PnP CLI authentication requirements](https://pnp.github.io/cli-microsoft365/user-guide/connecting-microsoft-365/)
- [Copilot app customizations](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app)
