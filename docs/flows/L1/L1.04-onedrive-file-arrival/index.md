# L1.04 - OneDrive file arrival

**Status:** Conditional — when a use case uses OneDrive for Business

**Applies to:** Any approved file-driven use case whose existing source is in OneDrive rather than SharePoint.

## Business objective

Offer the same business submission experience for approved OneDrive for Business folders without forcing teams to relocate their existing files.

## When it starts

A file appears in the designated OneDrive for Business intake folder.

## Required context

- Authorized drive/folder reference and submission rules.
- File reference and available source/version information.

## In scope

- Recognize supported arrival modes in the approved folder.
- Pass source identity, filename, location and available submission metadata downstream.
- Make duplicate notifications and corrections distinguishable where possible.
- Provide equivalent downstream context to SharePoint intake without requiring identical connector behavior.

## Expected outcome

- A traceable file-submission event, or visible intake failure.

## Scope limits

- Do not scan a person's entire drive, access personal consumer OneDrive, or transfer files automatically to SharePoint.
- Do not parse, edit, delete or move source files.
- Do not assume OneDrive and SharePoint detect copy/move events identically.
- Do not build merely to reach the catalogue count; the dedicated SharePoint site is the initial preferred workspace.

## Business acceptance criteria

- A file submitted through an agreed arrival mode produces usable context.
- Events from other folders are excluded.
- Copy/move/update behavior and duplicate handling are verified before activation.

## Dependencies and notes

This is a reusable option, not a new storage requirement.

## Implementation boundary

Follow [project rules](../../../../rules.md) and the [Layer 1 architecture catalogue](../../../layers/layer-1-triggers.md). Copilot chooses the technical design, connector actions, expressions, configuration details and tests consistent with these requirements and the accepted decisions. Use approved resources only; preserve source identifiers and traceability for downstream job/event tracking. No independent business job is created for every technical invocation. Report unsupported requirements instead of inventing new behavior.
