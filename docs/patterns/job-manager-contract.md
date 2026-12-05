# Job Manager - MVP contract

## Purpose

The Job Manager is a centrally maintained Layer 2 child flow that provides one interface for the `JOB_QUEUE` and `JOB_EVENTS` SharePoint Lists.

It tracks end-to-end business requests and the meaningful flow executions underneath them. It does not execute or dispatch business work.

## Responsibilities

- Create one business-facing job for a new incoming request/work item.
- Find an existing job using exact source/request identifiers when processing a follow-up.
- Update the business-facing job state and current stage.
- Append meaningful business and technical events.
- Retrieve a job and its recent details when required.

All operations use the common request/response envelope from [Reusable flow contracts](flow-contracts.md).

## Operations

The MVP exposes a single child flow with an `operation` in the request payload.

| Operation | Purpose |
|---|---|
| `create` | Create a new JOB_QUEUE row and append a JobCreated event. |
| `find` | Find a job using exact UseCaseCode plus source conversation ID or exact request reference. Return not-found or ambiguous explicitly. |
| `update` | Update allowed business-facing fields such as status, current stage, owner and summary; append a corresponding event. |
| `addEvent` | Append a business milestone or L1/L2 execution event to JOB_EVENTS. |
| `get` | Retrieve one job by JobId. |
| `complete` | Set status to Completed, set FinishedAt and outcome summary, and append JobCompleted. |
| `fail` | Set status to Failed, set FinishedAt and sanitized error summary, and append JobFailed. |
| `retry` | Optional explicit parent-initiated retry of a Failed job. Set status to Running, increment AttemptCount and append RetryStarted. This is not automatic scheduling. |

No `dispatch`, `schedule`, `claim` or `lease` operation exists in the MVP. A parent flow may explicitly initiate a new attempt and record it; there is no automatic retry scheduler and the Job Manager does not run the work.

## Common request envelope

```json
{
  "requestId": "unique-invocation-id",
  "correlationId": "process-correlation-id",
  "source": "L3.01",
  "payload": {
    "operation": "create",
    "job": {
      "title": "Resource request RR-123",
      "useCaseCode": "UC02",
      "sourceType": "Email",
      "sourceItemId": "outlook-message-id",
      "sourceConversationId": "outlook-conversation-id",
      "primaryReferenceType": "RR",
      "primaryReferenceValue": "RR-123",
      "relatedReferenceType": "OPI",
      "relatedReferenceValue": "OPI-456",
      "currentStage": "Email received",
      "owner": null
    }
  }
}
```

For `create`, the Job Manager generates a unique `jobId` and returns it. The caller uses that JobId in `payload.jobId` for subsequent operations. The caller supplies and keeps the end-to-end `correlationId` stable across the business process; do not replace it with a new value for each child-flow call. The JobId identifies the business-facing queue row; the CorrelationId connects all related flow runs for that process. If `create` is retried with the same UseCaseCode + SourceItemId idempotency key, return the existing job rather than creating a duplicate.

For subsequent operations, the common request envelope remains the same. Capability-specific fields belong inside `payload`.

## Operation payloads

### create

Required:
- `job.title`
- `job.useCaseCode`
- `job.sourceType`

Optional:
- `job.sourceItemId`
- `job.sourceConversationId`
- `job.sourceUrl`
- `job.primaryReferenceType`
- `job.primaryReferenceValue`
- `job.relatedReferenceType`
- `job.relatedReferenceValue`
- `job.owner`
- `job.currentStage`
- `job.summary`

Initial status is `Pending`. CreatedAt should use the SharePoint system-created timestamp unless the business process needs a distinct source-received timestamp. Use `UseCaseCode + SourceItemId` as the create idempotency key when SourceItemId is available, so duplicate trigger deliveries return the existing job rather than creating duplicate rows. For a follow-up message with a different SourceItemId, call `find` by conversation ID or exact request reference before creating a job.

### find

Required:
- `useCaseCode`
- At least one exact lookup key: `sourceConversationId` or a typed business reference.

Rules:
- Exact match only.
- Scope by use case.
- If exactly one result exists, return its JobId and the stored CorrelationId. The caller must use those returned identifiers for subsequent updates and events.
- If no result exists, return `matchStatus: "not_found"`.
- If multiple results exist, return `matchStatus: "ambiguous"` with safe identifiers for clarification.
- Never use OPI alone to merge separate incoming requests into one job. OPI is a related business reference, not a request-level identity.

### update

Required:
- `jobId`
- At least one permitted field to update.

Permitted fields:
- `status`: Pending, Running, WaitingForInput.
- `currentStage`
- `owner`
- `summary`
- `primaryReferenceType/value`
- `relatedReferenceType/value`

Every update appends a corresponding JOB_EVENTS item. Do not allow this operation to overwrite terminal statuses; use complete/fail for terminal transitions.

### addEvent

Required:
- `jobId`
- `eventType`
- `summary`

Optional technical metadata:
- `layer`: L1, L2 or L3.
- `flowCode`
- `flowName`
- `environmentId`
- `flowId`
- `flowRunId`
- `flowRunUrl`
- `startedAt`
- `finishedAt`
- `status`
- `errorSummary`
- `details` (sanitized, non-sensitive)

Record one event per meaningful flow execution or business milestone, not every internal Power Automate action.

### get

Required:
- `jobId`

Returns the current JOB_QUEUE record. The related events can be retrieved by JobId in a separate list query or view.

### complete

Required:
- `jobId`

Optional:
- `summary`
- `finishedAt`

Sets status to Completed and appends JobCompleted.

### fail

Required:
- `jobId`
- `errorSummary`

Optional:
- `finishedAt`

Sets status to Failed and appends JobFailed. Do not store full email bodies, document content, credentials or tokens in error details.

### retry

Required:
- `jobId`
- `reason`

Only a parent flow may explicitly call this operation when it is initiating a new attempt. It sets status to Running, increments AttemptCount and appends RetryStarted. It does not schedule or execute a retry. Preserve the previous failure in JOB_EVENTS.

## Response

All operations return the common response envelope.

Example successful create response:

```json
{
  "requestId": "unique-invocation-id",
  "status": "success",
  "data": {
    "jobId": "generated-job-id",
    "jobStatus": "Pending"
  },
  "error": null
}
```

For `find`, a successful operation can return `data.matchStatus` as `found`, `not_found` or `ambiguous`. These are lookup outcomes, not flow failures.

For a failed operation, return `status: "error"` and a sanitized error object. The exact shared error schema may be finalized during implementation.

## JOB_QUEUE - initial fields

| Field | Type / intent |
|---|---|
| Title | Business-readable job title |
| JobId | Unique text identifier; indexed and enforce unique values if supported |
| CorrelationId | End-to-end process correlation identifier, stable across related flow runs |
| UseCaseCode | UC01, UC02 or UC03 |
| SourceType | Email, File, Manual or other approved source |
| SourceItemId | Original email message ID or file item ID |
| SourceConversationId | Outlook conversation/thread ID when applicable |
| SourceUrl | Link to original cloud source where permitted |
| PrimaryReferenceType / Value | e.g. RR / RR-123 |
| RelatedReferenceType / Value | e.g. OPI / OPI-456 |
| Status | Pending, Running, WaitingForInput, Completed, Failed |
| CurrentStage | Business-readable progress |
| Owner | SharePoint person field, optional |
| Summary | Short business-facing result/progress |
| ErrorSummary | Sanitized short error |
| AttemptCount | Number of explicit processing attempts; initialize to 0 and increment only on an explicit retry |
| StartedAt / FinishedAt | Process timestamps |

Use SharePoint's built-in Created/Modified fields where suitable instead of duplicating them without a requirement.

## JOB_EVENTS - initial fields

| Field | Type / intent |
|---|---|
| Title | Short readable event title |
| EventId | Unique event identifier |
| JobId | Indexed text linking event to JOB_QUEUE |
| RequestId | Individual flow invocation identifier |
| CorrelationId | End-to-end job identifier |
| EventType | JobCreated, StageUpdated, FlowCompleted, FlowFailed, JobCompleted, etc. |
| EventTime | Timestamp |
| Layer | L1, L2 or L3 |
| FlowCode / FlowName | Flow identity |
| EnvironmentId / FlowId | Power Platform flow identity |
| FlowRunId | Exact run identifier |
| FlowRunUrl | Clickable Power Automate run-history link where verified |
| StartedAt / FinishedAt | Execution timestamps |
| Status | Event/execution result |
| Summary | Human-readable event summary |
| ErrorSummary | Sanitized error information |
| Details | Sanitized diagnostic metadata only |

## State model

Initial job states:
- Pending
- Running
- WaitingForInput
- Completed
- Failed

Typical lifecycle:

```text
Create -> Pending
           |
           v
         Running <----> WaitingForInput
           |
       +---+---+
       v       v
  Completed  Failed
```

A failed job can be explicitly restarted by its parent process when appropriate. No automatic retry engine is included.

## Reliability and safety

- Use a stable idempotency key for create and event operations so retried calls do not create duplicates.
- The Job Manager must validate JobId and operation-specific required fields.
- Append a JOB_EVENTS record for each meaningful job state change.
- SharePoint does not provide an atomic transaction across JOB_QUEUE and JOB_EVENTS. Handle partial failures and reconcile rather than silently reporting success.
- Protect updates against stale writes where practical; verify ETag/If-Match support in the target environment before relying on it.
- Restrict list permissions. Append-only is an application convention, not tamper-proof storage.
- Do not store email bodies, document content, credentials, access tokens or secrets in either list.
- Verify how the actual Power Automate run ID and direct run-history URL are captured in the target environment. Do not invent a URL template.
- Do not create a recursive logging loop for the Job Manager's own internal SharePoint actions.

## Implementation status

This is the agreed MVP contract for Copilot to validate and implement. Verify SharePoint column types, unique/index settings, child-flow output handling, idempotency and run-history links in the actual tenant. If a limitation requires a change, report it before changing the contract.
