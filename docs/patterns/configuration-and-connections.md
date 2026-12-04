# Configuration and connections

## Three-level configuration standard

| Level | Location | Responsibility |
|---|---|---|
| Global configuration | Power Platform Solution environment variables | Shared, environment-specific settings such as the central mailbox address, an approved LiteLLM endpoint or a shared SharePoint location. |
| Flow configuration | `Configuration EDIT HERE` JSON near the beginning of each reusable flow | Flow-specific behaviour, defaults, filters and validation settings. |
| Runtime parameters | `payload` in the common request envelope | Inputs supplied by the caller for an individual execution, such as a workbook identifier and the worksheets to read. |

Runtime parameters are not persistent configuration and do not modify the flow definition. Each invocation has its own inputs. The same Excel reader can receive different workbook identifiers from multiple callers concurrently.

Illustrative example:
- Global: shared SharePoint site URL.
- Flow: `includeHeaders` and `skipEmptyRows` defaults.
- Runtime: the authorized workbook identifier and worksheet names for the current request.

Keep shared environment values centralized. Keep flow defaults local to the reusable flow. Keep per-request inputs in the runtime payload. Validate all runtime parameters against the capability's allowed resource scope and schema. Runtime parameters must not bypass access restrictions, secure connections or fixed safety controls. Credentials remain in approved secure mechanisms, not these JSON values.

The exact variable names, environment values and permitted runtime overrides will be defined for each capability during implementation. Do not invent production endpoints or credentials.

## Configuration JSON at the beginning of each reusable flow

Every reusable flow should have a clearly identifiable configuration section near the beginning, following the pattern established by Flow 1.

The configuration should make common changes easy without requiring the maintainer to edit multiple actions throughout the flow.

Example only:

```json
{
  "enabled": true,
  "processingMode": "extract",
  "inputType": "document",
  "outputFormat": "json",
  "options": {
    "includeMetadata": true,
    "preserveSource": true
  }
}
```

This is illustrative, not a finalized shared schema. Each flow should define only the properties it actually needs.

## What belongs in configuration

Depending on the flow:
- Enabled/disabled state.
- Matching filters.
- Source mailbox, folder or location.
- Destination mailbox, folder or register.
- Processing mode.
- Input and output formats.
- Required fields.
- Business rules and options.
- AI backend selection and task parameters.
- Retry or notification behaviour.

Configuration should be explicit, validated and documented. Invalid or empty configurations should fail visibly rather than silently broadening the workflow.

## What does not belong in configuration

Do not store:
- Passwords.
- OAuth access or refresh tokens.
- Client secrets.
- API keys.
- User authentication credentials.

Authentication and authorization belong in Power Automate connections, connection references, approved service identities, secured environment configuration or endpoint authentication.

## Connections

A flow's JSON describes what it should do. The Power Automate actions and their configured connections determine how it authenticates to Microsoft 365 and external services.

Examples:
- Outlook connection for a shared mailbox.
- SharePoint connection for a site or document library.
- OneDrive for Business connection for a user's drive.
- Excel Online (Business) connection for workbook operations.
- HTTP authentication for LiteLLM or a VM-hosted agent.

The framework maintainer's employee account is the default authentication identity for centrally maintained flows. Use its authorized connections and connection references rather than creating per-employee copies. Employee-specific authentication is reserved for exceptional cases: share the flow with the relevant employee as co-owner where appropriate and configure and test the required connection identity explicitly. Adding a co-owner alone does not change the connection identity or make an automated trigger run under that employee's identity. If distinct personal mailbox triggers are required, separate stable template instances such as Flow 1 may still be necessary.

A BOT account and the `jarvis.agent` shared mailbox have been requested. Their provisioning, permissions, licensing and specific responsibilities remain to be evaluated. Do not assume the shared mailbox is itself a sign-in identity. Do not migrate existing connections automatically. The maintainer's employee account creates an availability and continuity dependency; document ownership, connection references and a recovery plan without granting unnecessary access.

See [Decision 004](../decisions/004-connection-ownership.md).

## Configuration contract

Each flow should document:
- Configuration property.
- Data type.
- Required or optional status.
- Default value.
- Allowed values.
- Validation rules.
- Example configuration.
- Whether changing the value requires a flow restart or other action.

## Standard action naming

Use a consistent, obvious name for the configuration action, for example:

`Configuration EDIT HERE`

Keep the configuration close to the start of the flow so a maintainer can find it quickly.
