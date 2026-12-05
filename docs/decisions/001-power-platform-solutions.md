# Decision 001 - Power Platform Solutions as the standard

- Status: Accepted
- Date: 2026-12-04
- Scope: M365 Automations framework

## Decision

Use Power Platform Solutions as the standard container for new framework flows.

Flow 1 - Personal email forwarding - currently lives outside a Solution and predates this decision. It is not evidence that the Solution approach has already been implemented. Whether to migrate Flow 1 is a separate decision. New framework flows should use a Solution unless a documented technical or administrative constraint requires an exception.

## Rationale

The framework is intended to contain independently maintained reusable trigger flows, processing capabilities and process modules. A Solution provides the appropriate organization and supports solution-aware child flows, connection references and environment-specific configuration.

## Implementation guidance

- Create new framework flows inside the appropriate Solution.
- Use connection references for connector connections where appropriate.
- Consider environment variables for values that differ between environments, such as endpoint URLs, site identifiers or resource identifiers.
- Keep passwords, tokens, API keys and client secrets out of ordinary JSON configuration.
- Plan connection ownership, permissions, licensing and deployment separately; a Solution does not automatically solve these concerns.
- Keep Flow 1 as the existing working example of personal mailbox forwarding, while recognizing that it currently lives outside a Solution.
- Do not assume Flow 1 will be migrated; decide separately if that becomes useful.

## Consequences

- A Power Platform Solution becomes the standard place for new framework flows.
- Reusable child-flow patterns can be developed within the Solution where Power Automate requirements are met.
- Future deployment between environments should use solution-aware practices.
- Exceptions must be documented rather than introduced informally.

## References

- [Solution-aware flows overview](https://learn.microsoft.com/en-us/power-automate/overview-solution-flows) — Solution prerequisites and lifecycle.
- [Create or add a cloud flow in a solution](https://learn.microsoft.com/en-us/power-automate/create-flow-solution) — Create new flows and evaluate adding existing Flow 1.
- [Connection references](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/create-connection-reference) — Solution connection management.
- [Create child flows](https://learn.microsoft.com/en-us/power-automate/create-child-flows) — Parent/child requirements.
