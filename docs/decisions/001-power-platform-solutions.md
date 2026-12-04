# Decision 001 - Power Platform Solutions as the standard

- Status: Accepted
- Date: 2026-12-04
- Scope: M365 Automations framework

## Decision

Use Power Platform Solutions as the standard container for framework flows.

Flow 1 - Personal email forwarding - is already inside a Power Platform Solution. New framework flows should follow this organization unless a documented technical or administrative constraint requires an exception.

## Rationale

The framework is intended to contain independently maintained reusable trigger flows, processing capabilities and process modules. A Solution provides the appropriate organization and supports solution-aware child flows, connection references and environment-specific configuration.

## Implementation guidance

- Create new framework flows inside the appropriate Solution.
- Use connection references for connector connections where appropriate.
- Consider environment variables for values that differ between environments, such as endpoint URLs, site identifiers or resource identifiers.
- Keep passwords, tokens, API keys and client secrets out of ordinary JSON configuration.
- Plan connection ownership, permissions, licensing and deployment separately; a Solution does not automatically solve these concerns.
- Keep Flow 1 as the existing working example.

## Consequences

- The Solution becomes the standard place for framework flows.
- Reusable child-flow patterns can be developed within the Solution where Power Automate requirements are met.
- Future deployment between environments should use solution-aware practices.
- Exceptions must be documented rather than introduced informally.
