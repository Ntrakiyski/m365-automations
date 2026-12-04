# Decision 004 - Connection ownership and authentication

- Status: Accepted
- Date: 2026-12-05
- Scope: Centrally maintained M365 automation flows

## Decision

The framework maintainer will authenticate the centrally maintained flows using their employee account. This is the initial default for development and operation, subject to existing permissions and organizational policies.

Avoid creating employee-specific flows and connections for ordinary use cases.

## Exceptional cases

When a required Microsoft 365 resource cannot appropriately be accessed through the central identity, a flow may be shared with the relevant employee as co-owner and configured with their authorized connection where supported.

Co-ownership does not automatically change the execution identity. Explicitly configure and test connector connections, trigger identity and permissions. If a separate personal mailbox trigger is necessary, prefer a stable template such as Flow 1 rather than duplicating changing business logic.

## Pending account requests

The framework maintainer has submitted requests for a dedicated BOT account and the central shared mailbox `jarvis.agent`.

- The shared mailbox is intended for central email intake and outbound communication.
- The BOT account's exact role, permissions, licensing and suitability for authenticating flows remain undecided.
- The shared mailbox is not assumed to be a separate sign-in identity.
- Do not require the BOT account for development that can already proceed with approved employee connections.
- Reevaluate connection ownership after the requests are approved and the available capabilities are confirmed. No automatic migration is assumed.

## Implementation guidance

- Keep credentials in Power Automate connections, connection references or approved secure mechanisms, not editable configuration JSON.
- Use only authorized resources and least-privilege connections.
- Document connection identity and ownership for every reusable flow.
- Test exceptional employee-authenticated flows before enabling them.
- Recognize the continuity risk of relying on the maintainer's employee account. Establish a backup ownership and connection recovery plan before relying on flows for critical operations.

## Remaining decisions

The precise BOT account and mailbox configuration, future production identity, backup ownership and resource-specific exceptions are not yet finalized.
