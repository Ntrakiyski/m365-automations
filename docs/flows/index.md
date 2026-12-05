# Flow requirements library

This directory contains owner-defined business requirements for individual flows and process modules. Read [project rules](../../rules.md) and the [architecture](../architecture/overview.md) first.

- [L1 - Trigger requirements](L1/index.md)
- [L2 - Reusable capability requirements](L2/index.md)
- [L3 - Process module requirements](L3/index.md)

Each named flow folder contains an `index.md` defining the business purpose, trigger or invocation, inputs, scope, expected outcome, limits and acceptance criteria. These requirements describe **what** the flow must achieve, not the implementation. Copilot is responsible for determining **how** using its available CLI, skills and approved platform capabilities. Keep technical implementation notes separate when needed.

A folder does not mean a flow exists, is approved for deployment, or must be implemented as a standalone flow. Respect status, dependencies, and the incremental [build plan](../implementation/build-plan.md). The existing [Flow 1 implementation reference](flow-1-email-forwarding.md) remains intact.

Do not expand the business requirements or introduce extra infrastructure without owner approval. If technical limitations prevent a requirement, explain the limitation and propose alternatives instead of silently changing the outcome.
