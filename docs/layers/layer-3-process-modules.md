# Layer 3 - Reusable process modules

Layer 3 combines Layer 1 triggers and Layer 2 capabilities into coherent process modules.

A process module performs a reusable part of a business process. It is not necessarily a complete business use case.

## Candidate process modules

### L3.01 - Email intake and routing

Possible composition:
- Layer 1 shared mailbox intake.
- Extract email metadata and body.
- Retrieve conversation history and attachments where required.
- Classify the email or identify its business entity.
- Route to the appropriate process module.
- Record the intake and processing outcome.

Potential reuse: resource requests, opportunity correspondence and other email-driven processes.

### L3.02 - Document processing pipeline

Possible composition:
- Layer 1 SharePoint or OneDrive file arrival.
- Retrieve the cloud file.
- Extract document or image content.
- Analyze or classify the content if required.
- Validate and normalize the result.
- Return structured data and source references.

Potential reuse: Workday exports, resource request documents and supporting screenshots.

### L3.03 - Record synchronization

Possible composition:
- Search for an existing business record.
- Identify the stable business key.
- Validate the incoming values.
- Create a new record or update the designated output record.
- Record the processing result.
- Handle duplicate submissions and safe retries.

Potential reuse: attendance registers, resource request registers and opportunity registers.

### L3.04 - Clarification and follow-up

Possible composition:
- Detect missing or ambiguous information.
- Identify the responsible owner or contact.
- Send a clarification email.
- Capture the response.
- Resume the waiting process.
- Record the resolution.

Potential reuse: missing resource request identifiers and uncertain opportunity associations.

### L3.05 - Data preparation and Power BI synchronization

Possible composition:
- Read the relevant output register.
- Map and validate the reporting data.
- Update the designated Power BI source workbook or other approved source.
- Trigger refresh where supported.
- Record refresh outcome.

Updating a source workbook and refreshing Power BI are separate operations.

## Design rules

- Give each module a clear responsibility and input/output contract.
- Reuse existing Layer 1 and Layer 2 flows where they genuinely fit.
- Keep business-specific rules in the appropriate module or Layer 4 use case.
- Use child flows for direct reusable operations when suitable.
- Use HTTP/webhooks when the module should be independently triggered or loosely coupled.
- Do not split every small action into its own flow if that creates unnecessary maintenance overhead.
