# Flow communication - Child flows, HTTP and webhooks

Independent flows need a defined way to communicate. The framework should support both direct flow calls and event-driven HTTP communication. Reusable flow calls should use the common request/response envelope in [Reusable flow contracts](flow-contracts.md).

## 1. Child flows

Use a Power Automate child flow when:
- A parent needs to call a reusable operation directly.
- The parent expects a result or completion response.
- The flows belong in a suitable Power Platform Solution.
- The connection, permission and licensing requirements are satisfied.

Typical examples:
- Parent calls a reusable document extraction flow and receives extracted content.
- Process module calls a record-validation flow and receives pass/fail plus validation details.
- Parent calls a record-upsert flow and receives the created or updated record result.

Child flows are a direct composition mechanism. They are not required for every reusable capability.

## 2. HTTP request trigger

Power Automate can expose a flow through the **When an HTTP request is received** trigger.

A caller can send a POST request with a JSON payload to start the receiving flow.

Typical uses:
- One independent flow starts another independent flow.
- A VM-hosted agent calls a Power Automate process.
- An external application sends an event into the framework.
- A process module starts a separate workflow without embedding its implementation.

The receiving flow should validate the request and payload before processing.

## 3. HTTP action

A flow can use an HTTP action to call another flow's HTTP-triggered endpoint or an external API.

Typical pattern:

```text
Flow A
  |
  | HTTP POST + JSON payload
  v
Flow B - When an HTTP request is received
  |
  v
Validate -> Process -> Respond or continue
```

Use the common request envelope where the caller is another framework flow. External webhook providers may require a provider-specific event shape; normalize that event into the framework envelope before passing it to reusable capabilities where practical. Include identifiers needed for correlation, duplicate detection and traceability.

## 4. External webhooks

Some external services support webhook subscriptions. In that case, the service sends an HTTP event to a registered endpoint when an event occurs.

The Power Automate integration may use:
- A suitable connector with a webhook trigger.
- A custom connector that supports webhook registration.
- An HTTP-triggered flow as the callback endpoint, if compatible with the service's subscription and validation requirements.

A webhook is an event notification mechanism; it is not automatically the same as a child flow.

## 5. Choosing the pattern

| Requirement | Preferred pattern |
|---|---|
| Call reusable logic and wait for its result | Child flow |
| Start another independent flow | HTTP request trigger + HTTP action |
| Receive an event from an external webhook provider | Webhook-capable connector/custom connector or compatible HTTP endpoint |
| Integrate a VM-hosted agent | HTTP API endpoint |
| Reuse a small operation inside a Solution | Child flow, where appropriate |

## 6. Concurrent use of reusable flows

The same cloud flow can be invoked by multiple parent flows or external callers at the same time. Power Automate creates separate run instances; each run has its own trigger inputs, action context and variables. A reusable flow does not need to be copied for each caller.

Concurrency is subject to the flow's trigger settings, Power Platform limits, licensing and connector/service throttling.

Microsoft documents these trigger concurrency settings:
- Concurrency control is off by default.
- With concurrency control off, there is no configured per-trigger concurrent-run cap, but platform and connector limits still apply.
- When enabled, the degree of parallelism can be set from 1 to 100; the default is 25.
- Once concurrency control is enabled on a trigger, it cannot be turned off without deleting and re-adding that trigger.

Do not enable a concurrency limit by default without understanding the workload. Use it when processing order or shared-resource protection requires it.

### Shared resources are not isolated

Separate flow runs do not isolate external resources. Concurrent executions can still conflict when they:
- Update the same Excel workbook or table.
- Modify the same business record.
- Create files with the same destination name.
- Consume the same connector, API or model capacity.
- Read and update shared state without coordination.

For Excel specifically, Microsoft advises against concurrent write requests to the same workbook. Serialize writes to a shared workbook or use a controlled writer/queue pattern. Independent extraction or analysis can still run in parallel before the write stage.

### Practical framework recommendation

Proposed default: allow parallel execution when each run has independent inputs and outputs; serialize only the stage that writes to a shared workbook or record. Confirm the concurrency settings against the real workload before enabling them.


- Reuse the same processing flow concurrently when each run has independent input and output.
- Allow parallel processing for independent retrieval, extraction and analysis tasks where connector capacity permits.
- Coordinate or serialize writes when several runs target the same workbook or record.
- Use stable keys, idempotency and correlation identifiers to prevent duplicate or conflicting updates.
- Apply concurrency control to the narrowest flow or trigger that protects the shared resource, rather than unnecessarily slowing unrelated processing.

## 7. Security and reliability

- Prefer Microsoft Entra authentication or another approved authentication mechanism for HTTP endpoints.
- Do not expose unauthenticated endpoints for sensitive business processes.
- Validate payload schema, caller permissions and allowed operations.
- Do not put secrets in request bodies or editable configuration JSON.
- Use correlation IDs to trace related flow runs.
- Use idempotency keys or source identifiers to prevent duplicate processing.
- Define acknowledgement, response, timeout and retry behaviour.
- Avoid assuming that an HTTP 200 response means downstream business processing has completed unless the contract explicitly guarantees it.
- Confirm Power Automate licensing, connector availability and environment policies.

## Current architectural direction

Support both child flows and HTTP/webhook communication.

Use child flows for direct request/response composition. Use HTTP/webhooks when an independent process or external service needs to initiate another flow. Choose per interaction rather than forcing every module into one communication pattern.
