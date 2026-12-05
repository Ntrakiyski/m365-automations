# Layer 4 - Complete use cases

Layer 4 represents complete business solutions composed from Layer 3 process modules.

The use cases below reflect the meeting requirements and current understanding. Unknowns and dependencies remain explicit; they should be confirmed with the business owners before implementation.

## Job tracking and business-record matching

Each new inbound business request or work item creates a new top-level JOB_QUEUE row. For email-driven processes, subsequent emails belonging to the same request update that row and append technical/business events rather than creating duplicate top-level jobs. For file-driven processes, a new submission creates a job; a correction updates the existing job only when its relationship to the original request/reporting cycle can be reliably established. Separate requests remain separate jobs even when they share an Opportunity ID.

Each use case keeps its own cloud Excel register as its business data source. The automation retrieves records and maps them using exact business identifiers such as Resource Request ID (RR ID) and Opportunity ID (OPI ID). The MVP does not link JOB_QUEUE rows to each other or create a global job relationship graph. For email follow-ups, use the Outlook conversation/thread ID first, then exact request identifiers such as RR ID for cross-thread matching. OPI ID identifies the related opportunity but does not by itself prove that two incoming resource requests are the same job. Ambiguous matches require human clarification. AI fuzzy matching is not required for the initial implementation.

## UC01 - Employee attendance and absence management

### Business objective

Consolidate monthly employee working-day and absence information into a master Excel workbook and synchronize the data used by an existing Power BI report.

### Intake

Preferred path:
- Obtain Workday API access if available and approved.

Fallback path:
- Managers export the required Workday data to Excel.
- Managers upload exports to a shared SharePoint intake location.
- One export per manager versus one consolidated export remains to be confirmed.

### Proposed SharePoint structure

```text
Employee Attendance
|-- Non-Processed
|-- Processed
|-- Master_Attendance.xlsx
|-- Instructions.docx
```

The folder and workbook permissions must protect employee attendance and absence information. A common SharePoint location must not automatically expose every manager's employee data to all other managers.

### Processing

1. Detect a new or newly submitted export in the intake location.
2. Retrieve and validate its structure, reporting period and required values.
3. Map employees and dates to the master attendance structure.
4. Create or update the relevant records without duplicating an already processed submission.
5. Update the separate workbook used as the Power BI data source once its structure and mapping are known.
6. Confirm the Power BI refresh mechanism separately.
7. Record successful and failed processing. Any move from Non-Processed to Processed is a file-lifecycle action and should occur only after the required processing succeeds.

### Dependencies and open points

- Workday API access decision.
- Representative Excel exports and column definitions.
- One export per manager or consolidated export.
- Employee identifiers and reporting-period rules.
- Required working-day and absence categories.
- Master workbook structure and correction/resubmission rules.
- Manager access boundaries for sensitive employee data.
- Power BI source workbook, permissions and refresh mechanism.
- Expected concurrent submissions and workbook ownership.

## UC02 - Resource request management

### Business objective

Extract resource request information from Outlook emails, conversation threads, attachments and screenshots, then create or update a centralized Microsoft Excel register.

### Intake

- Relevant emails arrive from a specified sender.
- The subject must contain both RR (Resource Request) and OPI (Opportunity ID) markers.
- Where messages arrive in a personal mailbox, Flow 1 can forward matching emails to the central shared mailbox.
- The central process must use original sender information where needed, not only the forwarding user's address.

Flow 1's current subject array semantics are OR: listing RR and OPI in the same array does not require both. Its matching is substring-based. Until the intake template is extended, use a sufficiently broad filter and validate both markers in central processing.

### Content to process

- Email body and metadata.
- Relevant conversation thread history.
- File attachments.
- Screenshots and images containing additional resource request details.

AI/OCR is required for interpreting screenshots and unstructured content. The backend may be an approved Microsoft AI capability, a LiteLLM vision model or a VM-hosted agent, subject to licensing and data-handling approval.

### Business records

- Resource Request ID is the primary business entity.
- Each resource request belongs to one Opportunity ID.
- One Opportunity ID can have multiple resource requests.
- The first two proposed Excel columns are Resource Request ID and Opportunity ID.
- Remaining columns will be agreed with the business team after reviewing real examples.

Confirm whether Resource Request ID is globally unique or whether the record key must combine Resource Request ID and Opportunity ID.

### Processing

1. Receive the relevant email in the central mailbox.
2. Validate sender, subject markers and identifiers.
3. Retrieve relevant thread content, attachments and screenshots.
4. Extract and structure the required information.
5. Associate it with the correct resource request and opportunity.
6. Create or update the corresponding output register record.
7. Request clarification if identifiers are missing, ambiguous or conflicting. Never invent a business identifier.
8. Preserve source references and processing history.

### Dependencies and open points

- Sender address and representative emails.
- Exact RR and OPI formats and matching rules.
- Representative threads, screenshots and attachment types.
- Required output columns and overwrite rules.
- Resource Request ID uniqueness.
- Destination workbook and permissions.
- Approved OCR/AI capability and licensing.
- Clarification recipient.

## UC03 - Shared mailbox opportunity management

### Business objective

Maintain an up-to-date opportunity register from the team's Outlook-based work so that colleagues can understand the latest status and take over work without reconstructing the full history.

### Current working practice

- Approximately five people work from a shared mailbox.
- They assign emails using categories, tags or flags.
- They move emails into person-specific folders.
- They clear the main Inbox when incoming work has been assigned.
- An empty Inbox means work has been assigned; it does not mean that the work is complete.
- Work on an email or opportunity may continue over several days.
- The team currently updates a cloud-hosted Excel tracker manually.

### Job tracking interpretation

Each new incoming work request/email conversation creates a separate JOB_QUEUE row. Follow-up emails belonging to that same request update the existing row. Opportunity ID is stored as a business reference, not necessarily as the unique JOB_QUEUE key; multiple independent requests may relate to the same Opportunity ID.

### Proposed opportunity information

- Opportunity ID.
- Responsible owner.
- Start date based on the first relevant email received, not the processing date.
- Current status.
- Completion date when the agreed completion status is reached.
- Latest meaningful update date.
- Latest meaningful update comment.
- Links to source messages and supporting files.
- History of who changed what and when, where the source exposes that information.

Keep the current summary separate from the activity history so new updates do not erase previous context.

### Processing

1. Capture new relevant messages from the shared mailbox.
2. Identify the opportunity and associate the message with an existing record, or create a record when appropriate.
3. Interpret agreed folders, categories or explicit updates as ownership and status signals.
4. Update the output register and retain supporting history.
5. If the Opportunity ID is missing or uncertain, request clarification from the assigned owner or an agreed mailbox contact.
6. Optionally send reminders when an opportunity has no meaningful update for an agreed period. Two days is an initial suggestion, not a confirmed business rule.

### Outlook monitoring constraint

A new-email trigger alone does not capture later category changes, moves, assignment changes or completion signals.

Before promising near-real-time synchronization:
- Verify what the available Outlook connector can detect in the shared mailbox.
- Test messages moved into person-specific folders.
- Test category and assignment changes.
- Identify an acceptable reconciliation schedule or explicit update mechanism.
- Consider Graph only if standard connectors cannot expose the required events and the necessary permissions are approved.

Actor-level history requires a source that actually exposes the actor. A current owner does not prove who performed an Outlook change.

### Dependencies and open points

- Shared mailbox and workbook access.
- Current workbook columns and representative examples.
- Whether the record represents an opportunity, a task or both.
- Folder/category meanings and authoritative assignment mechanism.
- Status values and completion/reopening rules.
- Opportunity ID identification and clarification recipient.
- Available connector event and actor information.
- Acceptable synchronization delay.
- Reminder timing, working-day rules and completed-record exclusions.

## Common implementation considerations

- Use stable business keys and source identifiers.
- Make retries safe and prevent duplicate records.
- Do not let older events overwrite newer information.
- Coordinate concurrent writes to shared Excel workbooks.
- Consider a SharePoint list if concurrent updates or history become difficult to manage in Excel.
- Respect permissions for mailboxes, SharePoint locations, workbooks and flows independently.
- Request human clarification when information is uncertain.
