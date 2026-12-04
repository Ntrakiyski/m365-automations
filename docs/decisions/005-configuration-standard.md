# Decision 005 - Three-level configuration

- Status: Accepted
- Date: 2026-12-05
- Scope: New reusable flows in the M365 Automations framework

## Decision

Adopt three separate configuration levels:

1. Global configuration: Power Platform Solution environment variables for shared environment-specific values.
2. Flow configuration: a validated JSON object in an action named `Configuration EDIT HERE` near the beginning of each reusable flow.
3. Runtime parameters: per-execution input supplied by the caller inside the common request envelope's `payload`.

## Example: reusable Excel reader

- Global: shared SharePoint site URL.
- Flow: include headers and skip empty rows defaults.
- Runtime: the workbook identifier and worksheet names supplied for this particular execution.

The same reusable flow can process different runtime parameters concurrently. Runtime parameters do not modify the persistent configuration or the flow definition.

## Boundaries

Keep credentials in secure connections or approved secret-management mechanisms. Validate runtime parameters against the capability's contract and authorized resource scope. Do not allow caller-provided values to bypass fixed safety controls or permissions.

## Implementation details

The exact environment variable names, production values, capability-specific JSON schemas and permitted overrides remain to be defined and tested during implementation.

See [Configuration and connections](../patterns/configuration-and-connections.md) and [Reusable flow contracts](../patterns/flow-contracts.md).
