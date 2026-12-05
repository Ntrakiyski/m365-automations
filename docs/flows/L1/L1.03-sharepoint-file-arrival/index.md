# L1.03 - SharePoint file arrival

**Status:** Initial priority — requires designated site/folder

**Applies to:** UC01 Workday exports and supporting files for UC02/UC03 where required.

## Business objective

Recognize a new submission in a designated SharePoint intake folder and make it available for processing.

## When it starts

A file appears in an approved intake location, through upload, creation, copy or move, as supported by the agreed intake method.

## Required context

- Designated SharePoint site, library and intake folder.
- Accepted file types or other submission rules.
- File reference and available source/version information.

## In scope

- Detect or reliably discover new submissions in the approved folder.
- Pass file identity, location, filename and available submission metadata to the processing module.
- Distinguish a newly submitted item from a duplicate notification or a separately submitted correction where the source provides enough evidence.
- Make unsupported arrival modes explicit; use a controlled submission method or reconciliation only when required.

## Expected outcome

- A traceable submission event suitable for downstream file retrieval and validation.
- Visible indication when an arrival mode is unsupported or an item cannot be handed off.

## Scope limits

- Do not open, extract, validate or update the workbook's business content.
- Do not move the source file to Processed; the parent process does that only after successful processing.
- Do not scan the whole site or assume file-created events detect moves and copies.
- Do not require direct Graph access.

## Business acceptance criteria

- Approved uploads and direct creation in the intake folder are recognized.
- Copy/move/update behavior is tested; limitations are documented rather than hidden.
- Files outside the scope are ignored.
- Repeated notification does not cause duplicate business processing.

## Dependencies and notes

The maintainer will provide the SharePoint site; use only the assigned location. No source file is modified by this trigger.

## Implementation boundary

Follow [project rules](../../../../rules.md) and the [Layer 1 architecture catalogue](../../../layers/layer-1-triggers.md). Copilot chooses the technical design, connector actions, expressions, configuration details and tests consistent with these requirements and the accepted decisions. Use approved resources only; preserve source identifiers and traceability for downstream job/event tracking. No independent business job is created for every technical invocation. Report unsupported requirements instead of inventing new behavior.
