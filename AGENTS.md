# AGENTS.md — M365 Automations

## Mission and responsibility

Build a reusable Microsoft 365 / Power Automate library without expanding the agreed business scope. The project owner, assisted by ChatGPT, owns the business requirements, priorities, architecture, acceptance criteria and approvals. GitHub Copilot (or another coding agent) is the developer: research technical options, design the implementation, build, test, debug, and document the result.

Do not act as the business owner. Propose improvements or report inconsistencies, but do not unilaterally change business behavior, business acceptance criteria, accepted architecture, or priorities. Resolve routine implementation choices independently within the approved scope.

## Read before working

1. [rules.md](rules.md) — mandatory project guardrails.
2. [README.md](README.md) — repository map and current state.
3. [Build plan](docs/implementation/build-plan.md) — current phase and dependencies.
4. [Flow library](docs/flows/index.md) and the target flow's individual `index.md` — owner-defined business scope, limits and acceptance criteria.
5. Relevant [decisions](docs/decisions/) and [patterns](docs/patterns/); read the [Job Manager contract](docs/patterns/job-manager-contract.md) for L2.20 and the [use-case requirements](docs/layers/layer-4-use-cases.md) as applicable.

The rules, accepted decisions and owner-approved specifications govern requirements. A catalogue entry is not authorization to build a flow. If documents conflict, a specification is missing, or a proposed solution changes scope, flag the issue and obtain the owner's decision. Do not silently choose a new business rule. Follow the repository-specific [Copilot instructions](.github/copilot-instructions.md) as well.

## Task-specific skills

Load the relevant skill when working on these tasks. If automatic discovery is unavailable, read its SKILL.md explicitly.

| Task | Skill |
|---|---|
| Assess the installed CLI, skills or a tooling gap | [power-automate-cli-assessment](.github/skills/power-automate-cli-assessment/SKILL.md) |
| Implement or modify an authorized flow | [power-automate-flow-implementation](.github/skills/power-automate-flow-implementation/SKILL.md) |
| Test, review, debug or hand off a flow | [power-automate-flow-validation](.github/skills/power-automate-flow-validation/SKILL.md) |

Use existing Power Automate-specific tools and skills together with these project procedures. These instructions do not grant new tool access or override permission controls.

## Working method

- Start with the requested flow ID or phase. Read its approved scope and check actual CLI/connector support. Phase 0 is a non-mutating tooling assessment, not broad Microsoft 365 discovery. No universal build/test command is established yet; discover and document actual commands rather than guessing.
- Plan the smallest change that satisfies the acceptance criteria. Reuse existing flows, connectors and contracts. Keep unrelated work out of the change.
- New framework flows use Power Platform Solutions. Existing Flow 1 is outside a Solution and remains unchanged unless migration or modification is explicitly approved. Pending mailbox/BOT provisioning is not a prerequisite for unrelated work.
- Preserve the three-level configuration standard and common request/response envelope. Keep authentication in approved connections. Parallelize independent operations; serialize shared Excel writes.
- Keep the two-list Job Manager tracking-only and business Excel registers separate. One business job is not one technical run or one Excel row per email. Record meaningful execution history and exact run links where verified.
- Ask before expanding access, introducing new services, provisioning resources outside the authorized task, modifying production flows, activating workflows, or making external side effects outside the approved test/implementation scope.
- Use synthetic or approved test data. Never commit tenant-specific URLs, live business records, credentials, tokens, connection secrets, full run-history URLs or sensitive logs to this public repository.

## Repository conventions

`docs/flows/L1/`, `L2/`, and `L3/` contain the business specifications. Leave each owner-authored `index.md` unchanged unless the owner approves a requirements change. Keep technical implementation notes beside the relevant flow in `implementation.md`; add `validation.md` only if evidence requires a separate file. Document exported definitions or source paths where appropriate and safe; do not commit unsanitized tenant exports. Use descriptive flow IDs and names. Keep commits scoped to the requested work and avoid unrelated formatting changes.

## Definition of done and reporting

Use the flow-validation skill. Check the acceptance criteria, input validation, normal/failure paths, duplicate handling, safe retries, relevant concurrency and source preservation. Verify operational tracking when applicable. Distinguish drafted, created, tested and deployed; never report success solely because a definition was saved or imported. Report:

- Scope and files/resources changed.
- Technical approach and reasons for material choices.
- Tests performed, actual results and tests not run.
- Known limitations, blockers and assumptions requiring owner approval.
- Deployment/activation state and any safe rollback instructions.

Only record a new architectural decision or revise business requirements after owner approval. Do not conceal failures or invent test results.

## Standards references

- [AGENTS.md format](https://agents.md/)
- [GitHub Copilot CLI agent skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
