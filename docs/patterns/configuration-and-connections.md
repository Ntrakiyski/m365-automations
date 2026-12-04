# Configuration and connections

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

A connection authenticated as an employee may require that employee's consent and may create a per-user dependency. Prefer a centrally managed connection or shared/service identity where policy and licensing allow it.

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
