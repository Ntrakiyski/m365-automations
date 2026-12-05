# L1 - Trigger flow requirements

Layer 1 detects or receives an event, captures sufficient source context and initiates the configured processing path. Business-specific extraction, entity matching and register updates belong downstream. The [L1 architecture catalogue](../../layers/layer-1-triggers.md) describes the layer; the individual folders below define the business boundaries.

| ID | Requirements | Initial status |
|---|---|---|
| L1.01 | [Personal Outlook forwarding](L1.01-personal-outlook-forwarding/index.md) | Implemented baseline — preserve existing Flow 1 |
| L1.02 | [Shared mailbox email intake](L1.02-shared-mailbox-email-intake/index.md) | Planned — production mailbox pending |
| L1.03 | [SharePoint file arrival](L1.03-sharepoint-file-arrival/index.md) | Initial priority — requires designated site/folder |
| L1.04 | [OneDrive file arrival](L1.04-onedrive-file-arrival/index.md) | Conditional — when a use case uses OneDrive for Business |
| L1.05 | [Scheduled trigger](L1.05-scheduled-trigger/index.md) | Initial priority when an agreed scheduled task exists |
| L1.06 | [Manual trigger](L1.06-manual-trigger/index.md) | Initial priority — useful before mailbox provisioning |
| L1.07 | [SharePoint list event](L1.07-sharepoint-list-event/index.md) | Conditional — build only for an agreed list-driven process |
| L1.08 | [HTTP request trigger](L1.08-http-request-trigger/index.md) | Conditional — depends on an approved caller and available tooling/licensing |
| L1.09 | [External webhook intake](L1.09-external-webhook-intake/index.md) | Deferred — no confirmed external webhook source |
| L1.10 | [Shared mailbox change reconciliation](L1.10-shared-mailbox-change-reconciliation/index.md) | Proposed conditional requirement — UC03 |

## Build sequencing

Flow 1 already works. The first new entry points should be selected from manual, SharePoint file arrival and scheduled triggers as the approved use case requires. Shared mailbox intake can be specified and prepared but production activation waits for mailbox provisioning. OneDrive, SharePoint list events, HTTP and external webhooks are conditional. L1.10 captures the known UC03 change-tracking gap and may be fulfilled using the existing schedule/manual entry points rather than a new physical flow.

The BOT account is not a prerequisite for unrelated work. Use the existing authorized connection model and maintainer-approved resources. The designated SharePoint site is pending.

These ten entries are a requirements catalogue, not an instruction to build ten flows immediately.
