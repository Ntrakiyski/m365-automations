# Decision 011 - Dataverse as the future data foundation

- Status: Preferred direction agreed; adoption pending feasibility assessment and owner approval
- Date: 2026-12-05

## Business intent

Use Microsoft Dataverse as the structured, scalable foundation for operational and business data if the existing employee identity, environment and licensing support it. Keep Excel as the familiar team-facing working and reporting interface. SharePoint remains the preferred document workspace.

Potential structured data includes jobs, job events, resource requests, opportunities and attendance records. These are candidate entities, not approved table schemas or instructions to migrate existing data.

## Why consider Dataverse now

Dataverse provides relational tables, relationships, security roles, APIs and integration with the Power Platform. Assessing it before provisioning the initial job lists may avoid unnecessary storage migration later. Using Dataverse for Solution infrastructure does not establish entitlement to use it as a general business database.

## Phase 0 feasibility gate

Assess the existing signed-in employee account, PAC CLI and official Dataverse plugin in the designated Power Platform environment. Separate:

- Authentication: use supported interactive employee sign-in; do not assume custom Entra app registration, service principals, admin consent or administrator assistance.
- Entitlement: confirm actual license and service-plan rights for production Dataverse business data, premium Power Automate connector usage, relevant flow licensing and team access. Seeing a table or connecting successfully is not licensing evidence. Identify applicable capacity or service constraints; mark unknowns as unknown.
- Authorization: confirm the environment has Dataverse and whether existing security roles allow required Solution, custom table/column, relationship, record and connector operations. No role changes or broad resource discovery.
- Tool capability: distinguish documented support from demonstrated access and operations. Identify how Copilot can implement, test, read back and troubleshoot through approved tools.
- Team access: determine how Excel can expose approved business records to the relevant team; check access and licensing implications. Do not assume Excel removes licensing requirements.

Keep the assessment non-mutating. Request explicit approval for any disposable test table, test record or test flow. Do not create production tables or lists during Phase 0.

## Adoption decision

Before Phase 1, report the findings and a recommendation to the owner.

- If feasible, obtain approval for a revised storage decision and define the minimum Dataverse schema, security boundaries, ownership, keys, audit behavior and Excel synchronization rules before implementing.
- If unavailable, unlicensed, unauthorized or unresolved, retain the accepted SharePoint JOB_QUEUE/JOB_EVENTS and use-case Excel register baseline (Decisions 006-010). Obtain the owner's direction before provisioning either path.
- If Excel remains editable, explicitly agree authoritative fields, update direction, stable keys, conflict handling and reconciliation before implementing any synchronization. Do not assume bidirectional synchronization is required or safe.
- Do not introduce dual writes, migrations, a new orchestration layer or an additional database simply to prepare for possible adoption.

The four-layer architecture, business outcomes, tracking-only Job Manager, job grouping and flow contracts remain unchanged. No Dataverse adoption, schema, licensing or permissions have been verified as part of this decision.

## References

- [What is Microsoft Dataverse?](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-intro)
- [Microsoft Dataverse connector](https://learn.microsoft.com/en-us/connectors/commondataserviceforapps/)
- [Dataverse security roles and privileges](https://learn.microsoft.com/en-us/power-platform/admin/security-roles-privileges)
- [Power Platform licensing FAQ](https://learn.microsoft.com/en-us/power-platform/admin/powerapps-flow-licensing-faq)
- [PAC authentication](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/auth)
- [Dataverse plugin](https://microsoft.github.io/power-platform-skills/plugins/dataverse/)
