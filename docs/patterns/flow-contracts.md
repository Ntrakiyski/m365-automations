# Reusable flow contracts

## Purpose

All reusable flows should communicate through a consistent request/response envelope. This applies whether the flow is invoked as a Power Automate child flow or through an HTTP endpoint.

The envelope stays consistent while the contents of `payload` and `data` vary by capability.

## Request

Agreed baseline:

```json
{
  "requestId": "unique-id",
  "correlationId": "process-id",
  "source": "L1.02",
  "payload": {}
}
```

| Field | Purpose |
|---|---|
| `requestId` | Unique identifier for this individual invocation. |
| `correlationId` | Identifier shared by related flow runs in the same end-to-end process. |
| `source` | Identifier of the calling flow or process module. |
| `payload` | Capability-specific input data. |

## Response

Agreed baseline:

```json
{
  "requestId": "unique-id",
  "status": "success",
  "data": {},
  "error": null
}
```

| Field | Purpose |
|---|---|
| `requestId` | Echoes the request identifier so the caller can match the response to its invocation. |
| `status` | Outcome of the operation. |
| `data` | Capability-specific result. |
| `error` | Error details when the operation fails; null when there is no error. |

## Contract rules

- Preserve the request envelope across reusable flow boundaries.
- Return the same `requestId` that was received.
- Pass the same `correlationId` through related operations so the end-to-end process can be traced.
- Keep capability-specific input and per-execution runtime parameters under `payload`. Runtime parameters do not change persistent flow configuration or override access restrictions; validate them for each invocation. See [Decision 005](../decisions/005-configuration-standard.md).
- Keep capability-specific output under `data`.
- Do not put credentials, tokens, API keys or secrets in the request or response.
- Validate required fields and payload shape before processing.
- Define error details consistently when the error schema is finalized.
- Do not treat an HTTP acknowledgement as proof that asynchronous downstream work has completed.

## Concurrent execution

A reusable cloud flow can be invoked by multiple callers at the same time. Each invocation creates a separate flow run with its own inputs and action context. The same flow definition can therefore serve multiple parent flows; do not copy it just to support multiple callers.

Concurrency is subject to trigger settings, platform limits, licensing and connector/service throttling. Separate runs do not isolate shared resources. In particular, avoid concurrent write operations against the same Excel workbook; use a serialized writer or queue pattern when several processes must update one workbook.

## Child flows and HTTP

Use this envelope for framework-to-framework calls whether the caller uses a Power Automate child flow or an HTTP endpoint.

An external webhook provider may send a provider-specific event payload. Validate and normalize that payload into the framework request envelope before passing it to reusable capabilities where practical.

## Still to standardize

The envelope shape is accepted. These details can be finalized as implementation begins:
- Exact format and generation method for `requestId` and `correlationId`.
- Allowed `status` values.
- Standard structure and fields inside `error`.
- Whether common metadata such as timestamps, version and environment are needed.
- How asynchronous work reports accepted, running and completed states.
