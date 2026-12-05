---
name: power-automate-flow-validation
description: Review, test, debug and verify an existing or newly built Power Automate flow against its approved business requirements. Use for acceptance tests, run history, failures, retries, duplicate protection, shared workbook concurrency, job tracking, and implementation handoff.
---

# Power Automate flow validation

Read [AGENTS.md](../../../AGENTS.md), [rules.md](../../../rules.md), the target flow's business `index.md`, technical notes (if present), and applicable contracts. Test the agreed requirement, not merely whether Power Automate reports a successful run.

## Validation sequence

1. Identify the exact flow and intended environment, requirement revision, approved test data and destinations. Review the implementation or sanitized export against scope, configuration, connections and request/response contracts.
2. Translate each business acceptance criterion into an observable test. Select applicable cases from the checklist below; do not treat irrelevant cases as mandatory.
3. Start with static/read-only validation. Use synthetic data or owner-approved test resources for execution. Ask before running a test that sends real email, writes business records, changes permissions, triggers downstream production work or modifies existing resources.
4. Inspect the actual run and verify the resulting business effect independently: intended output, correct destination, unchanged source, and correct outcome/status. For job events, record the source execution's actual environment/flow/run identifiers and verified direct run link in the approved operational system, not the public repository.
5. On failure, isolate the failing action or contract mismatch using run history. Fix within the authorized technical scope, then rerun the failing and relevant regression cases. Do not alter the business requirements to turn a failed test into a pass.
6. Report test evidence, untested paths, deployment state, and remaining blockers. A successful import, saved definition or HTTP acknowledgement does not demonstrate end-to-end success.

## Applicable test checklist

| Area | Verify |
|---|---|
| Business scope | Matching inputs accepted; unrelated/invalid inputs rejected without unintended effects |
| Source integrity | Original email/files remain unchanged except explicitly permitted lifecycle moves after success |
| Idempotency | Repeated trigger deliveries and safe retries do not duplicate business outputs or audit events |
| Follow-ups | Confirmed same-request updates reuse the job; independent requests remain separate |
| Shared writes | Concurrent independent work is safe; writes to the same Excel workbook are serialized |
| Failure and partial success | Failed step is visible; no false success; retry does not repeat completed side effects |
| Job tracking | Business-friendly JOB_QUEUE state; meaningful JOB_EVENTS; accurate exact-run links; no recursive logging |
| Connector behavior | Validate actual upload/copy/move or mailbox-change semantics where applicable; no unsupported actor inference |
| Security | Correct connection identity, scoped resources, no credentials/sensitive data in repo or operational summaries |

## Evidence and handoff

| Acceptance criterion | Test or inspection | Expected | Observed | Result |
|---|---|---|---|---|
| Reference to target index.md | Safe test ID or redacted command | Required outcome | Actual evidence | Pass / fail / blocked / not run |

State which environment type and flow revision were tested, with sanitized identifiers. Distinguish documented, statically reviewed, actually executed and production-verified behavior. Keep full run URLs, detailed tenant logs and live data in approved private resources. Record sanitized evidence in `implementation.md` or `validation.md` beside the flow, only if needed. Include rollback or disable instructions appropriate to the change; do not enable or deploy to production as part of validation unless explicitly approved.

## References

- [Job Manager contract](../../../docs/patterns/job-manager-contract.md)
- [Decision 003: concurrency](../../../docs/decisions/003-flow-communication-and-concurrency.md)
- [Decision 008: run links](../../../docs/decisions/008-business-jobs-and-run-links.md)
- [Implementation plan and definition of done](../../../docs/implementation/build-plan.md)
