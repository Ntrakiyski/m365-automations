# Decision 003 - Flow communication and concurrent execution

- Status: Accepted
- Date: 2026-12-05
- Scope: Reusable flow invocation in the M365 Automations framework

## Decision

Support both Power Automate child flows and HTTP/webhook-triggered independent flows.

Choose the communication pattern based on the interaction:
- Use a child flow when a caller needs to invoke reusable functionality directly and receive its result.
- Use HTTP/webhooks when an independent flow, external service or VM-hosted agent needs to initiate a process through an endpoint or event.

Use the common request/response envelope from Decision 002 for framework-to-framework calls, regardless of whether the invocation uses a child flow or HTTP.

## Concurrent reuse

The same cloud flow can be invoked by multiple parent flows or external callers at the same time. Each invocation creates a separate flow run with its own inputs and action context. Do not create copies merely to support multiple callers.

Concurrent execution is subject to trigger settings, Power Platform limits, licensing and connector/service throttling.

Microsoft documents:
- Trigger concurrency control is off by default.
- With concurrency control off, there is no configured per-trigger concurrent-run cap, although platform and connector limits still apply.
- When enabled, the degree of parallelism can be set from 1 to 100; the documented default is 25.
- Once concurrency control is enabled on a trigger, it cannot be turned off without deleting and re-adding that trigger.

Use parallel execution by default for independent work. Apply concurrency control or serialization only where needed to protect shared resources or preserve required ordering.

## Shared-resource protection

Separate flow runs do not isolate external resources. Concurrent executions can conflict when they update the same workbook, business record or shared state.

For Excel:
- Avoid concurrent write requests to the same workbook.
- Use a serialized writer or queue pattern when multiple process runs need to update the same workbook.
- Independent retrieval, extraction and analysis may run in parallel before the shared write stage, subject to service capacity.

Apply concurrency control or serialization at the narrowest point that protects the shared resource, rather than slowing down unrelated processing.

## Accepted concurrency operating policy

- Parallel execution is the default when runs have independent inputs and outputs.
- Serialize writes to shared Excel workbooks.
- For other shared records or resources, coordinate writes when concurrent updates could conflict.
- Keep serialization as narrow as possible: independent retrieval, extraction and analysis can run in parallel, while only the shared write stage is serialized.
- Configure concurrency based on the actual trigger, connector and workload limits. Do not assume that enabling concurrency control is required for every flow.

## Consequences

- Reusable capabilities can serve multiple parent flows concurrently.
- No per-caller copies are needed for ordinary parallel use.
- Flow contracts must preserve request and correlation identifiers.
- Shared output resources require explicit concurrency and idempotency design.
- Connector and platform limits must be considered when estimating throughput.

## References

- [Create child flows](https://learn.microsoft.com/en-us/power-automate/create-child-flows)
- [Power Automate limits and configuration](https://learn.microsoft.com/en-us/power-automate/limits-and-config)
- [Microsoft Graph workbook best practices](https://learn.microsoft.com/en-us/graph/workbook-best-practice)
- [Excel Online (Business) connector](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/)
- [OAuth authentication for HTTP request triggers](https://learn.microsoft.com/en-us/power-automate/oauth-authentication) — Restrict access to HTTP-triggered flows.
