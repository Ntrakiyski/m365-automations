# Layer 2 - Reusable capabilities

Layer 2 contains independent flows that perform well-defined operations. They should be reusable across process modules and complete use cases.

The inventory below is a capability catalogue. It does not mean every item must immediately become a separate Power Automate flow.

## Files and documents

| ID | Capability | Responsibility |
|---|---|---|
| L2.01 | Retrieve cloud file | Retrieve a source file from SharePoint or OneDrive using its location or identifier. |
| L2.02 | Extract document content | Extract readable text and relevant content from supported PDF, Word and other document formats. |
| L2.03 | Extract image content | Extract text and information from screenshots and images using OCR or a vision-capable model. |
| L2.04 | Extract email content | Return email body, sender, recipients, metadata and attachment references. |
| L2.05 | Retrieve email conversation | Collect relevant messages and thread history for a conversation. |

## Excel and structured data

| ID | Capability | Responsibility |
|---|---|---|
| L2.06 | Read Excel table | Retrieve rows from a named Excel table. |
| L2.07 | Read multiple Excel tables or sheets | Retrieve data from multiple tables or worksheets. Use tables where possible; use Office Scripts when arbitrary ranges or worksheet-level operations are required. |
| L2.08 | Create Excel record | Insert a new row into a designated output table. |
| L2.09 | Update Excel record | Find an existing row using a defined key and update selected columns in an output register. |
| L2.10 | Search Excel records | Find existing records by identifier or configured criteria. |

Excel operations primarily target structured tables. A worksheet is not automatically an Excel table. Multiple worksheets may require separate table reads or an Office Script when the required data is not exposed as a table.

## AI and data processing

| ID | Capability | Responsibility |
|---|---|---|
| L2.11 | AI content analysis | Analyze extracted email or document content using an approved AI backend. |
| L2.12 | AI structured extraction | Convert unstructured content into a defined JSON structure. |
| L2.13 | AI classification | Classify emails, documents or requests into configured categories. |
| L2.14 | Entity identification | Identify business identifiers such as Employee ID, Resource Request ID or Opportunity ID. |
| L2.15 | Entity matching | Match extracted information against existing business records. |
| L2.16 | Data validation | Check required fields, formats, identifiers and business rules. |
| L2.17 | Data transformation | Normalize, map and prepare extracted information for the destination structure. |

### AI backend options

The document and image intelligence capability should not be tied to a single provider.

Possible backends:
1. **Microsoft Copilot / AI Builder:** Use approved Microsoft AI capabilities where licensing and capacity are available.
2. **LiteLLM endpoint:** Call an HTTP endpoint backed by a model capable of reading the supplied document or image.
3. **VM-hosted agent:** Call an HTTP endpoint to an agent running on a small VM when the task requires more complex analysis, tools or multi-step reasoning than simple extraction.

The calling flow should provide the input, task instructions and expected output contract. The backend should return a predictable response, preferably structured JSON where appropriate.

The selected backend, model, file-transfer mechanism and data-handling requirements must be configurable and approved. Authentication belongs in the relevant connection or secured endpoint configuration, not in the flow's editable JSON.

## Communication and control

| ID | Capability | Responsibility |
|---|---|---|
| L2.18 | Send email | Send an email using a configured mailbox, initially `jarvis.agent`. |
| L2.19 | Request clarification | Ask an owner or agreed contact to resolve missing or ambiguous information. |
| L2.20 | Job management and processing history | Reusable tracking-only Job Manager for JOB_QUEUE state and JOB_EVENTS audit events. Parent flows control execution; no dispatcher in the MVP. See [Job Manager contract](../patterns/job-manager-contract.md) and [Decision 006](../decisions/006-job-queue-and-audit.md). |
| L2.21 | Duplicate detection | Identify repeated events, messages or submissions and prevent duplicate records. |
| L2.22 | Error handling and retry | Handle failures and safely retry incomplete processing. |
| L2.23 | Processing notifications | Notify relevant people about completion, exceptions or required action. |
| L2.24 | Power BI refresh | Trigger a dataset or semantic-model refresh after its source data has been updated, where supported. |

## Additional capabilities to consider

These are candidates to add when a real use case needs them:
- Read SharePoint list records.
- Create or update SharePoint list records.
- Retrieve file metadata and links.
- Generate a document from structured data.
- Create a SharePoint folder or organize output files.
- Reconcile a folder against a processing registry.
- Resolve a person or group from Microsoft 365 directory information.

## Source and destination rule

Source documents and source workbooks are read-only inputs. Retrieve and process their contents; do not edit them in place.

Capabilities that create or update a destination register are allowed when that register is the explicit output of the use case.
