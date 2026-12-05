# Decision 002 - Common request/response contract

- Status: Accepted
- Date: 2026-12-04
- Scope: Reusable flow communication in the M365 Automations framework

## Decision

Use a common request/response JSON envelope for communication between reusable flows.

### Request

```json
{
  "requestId": "unique-id",
  "correlationId": "process-id",
  "source": "L1.02",
  "payload": {}
}
```

### Response

```json
{
  "requestId": "unique-id",
  "status": "success",
  "data": {},
  "error": null
}
```

## Meaning

- `requestId` uniquely identifies an individual invocation and is echoed in the response.
- `correlationId` connects related flow runs belonging to the same end-to-end process.
- `source` identifies the calling flow or process module.
- `payload` contains capability-specific input.
- `status` indicates the operation outcome.
- `data` contains capability-specific output.
- `error` contains error details when applicable and is null when there is no error.

## Application

Use this envelope for framework-to-framework communication through child flows or HTTP endpoints.

External webhook payloads may have provider-specific schemas. Validate and normalize them into the framework envelope before passing them to reusable capabilities where practical.

## Details intentionally left for implementation

The envelope is accepted. Exact ID generation, allowed status values, error object schema, optional metadata and asynchronous completion semantics can be finalized when the first reusable flows are implemented.

See [Reusable flow contracts](../patterns/flow-contracts.md).

## References

- [Create child flows](https://learn.microsoft.com/en-us/power-automate/create-child-flows) — Native invocation inputs and response actions.
- [Data operations in Power Automate](https://learn.microsoft.com/en-us/power-automate/data-operations) — Compose and Parse JSON implementation.
- [OAuth authentication for HTTP request triggers](https://learn.microsoft.com/en-us/power-automate/oauth-authentication) — Authenticated HTTP entry points.

The common JSON envelope is a project-specific design decision, not a Microsoft-defined standard.
