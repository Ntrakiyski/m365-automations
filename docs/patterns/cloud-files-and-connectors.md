# Cloud files, SharePoint, OneDrive and Excel

## Cloud-only operating model

The intended framework operates on cloud-hosted information.

- Source files are stored in SharePoint or OneDrive for Business.
- Flows retrieve the files and extract or use their content.
- Processing may call an approved cloud AI endpoint or a VM-hosted agent endpoint.
- Output files and registers are created or updated in cloud storage.
- The workflow does not depend on a user's local filesystem or local file uploads.

## Source files versus output files

**Source files**
- Retrieve and read.
- Extract content and metadata.
- Use as evidence for processing.
- Do not edit the source file in place.

**Output files and registers**
- Create new output files when required.
- Update designated output workbooks or records when required.
- Keep the source and output responsibilities clearly separated.

Moving a source file between intake and processed folders is a file-lifecycle operation rather than editing its contents. Confirm whether the business process permits it.

## SharePoint and OneDrive are different locations and connectors

SharePoint document libraries and OneDrive for Business are both Microsoft cloud storage, but Power Automate exposes them through different connector actions and trigger configurations.

Typical distinction:
- Use the SharePoint connector for SharePoint sites, document libraries and folders.
- Use the OneDrive for Business connector for a user's OneDrive for Business drive and folders.

For file/folder event triggers and retrieval, choose the connector that matches the actual storage location. Do not assume one trigger node can monitor both storage types.

## Excel Online (Business)

The Excel Online (Business) connector can work with Excel workbooks stored in supported SharePoint and OneDrive for Business locations.

The action's Location and file selection determine where the workbook lives. This means the Excel operations can often use the same connector even though the file/folder trigger and retrieval connectors differ.

Important:
- Excel connector actions generally work with structured Excel tables.
- A worksheet is not automatically a table.
- For multiple sheets, create/read a table on each sheet where practical.
- For arbitrary worksheet ranges or operations not supported by the connector, consider Office Scripts.
- Confirm workbook structure, table names and permissions before designing the reusable capability.

## Read and write capability boundaries

The capability library should distinguish:
- Retrieve file.
- Read Excel table.
- Read multiple tables.
- Create a row.
- Update a row in a designated output register.
- Search records.

Do not let a generic "update Excel" operation accidentally target source workbooks. Pass an explicit destination workbook and table as part of the validated configuration.

## File arrival and move behaviour

A "file created" trigger does not necessarily mean "any file moved into this folder."

Test the actual connector behaviour for:
- New upload.
- File created directly in the folder.
- Copy into the folder.
- Move within the same drive or library.
- Move between libraries or drives.
- Existing file modified.

For robust intake, consider an event trigger plus scheduled reconciliation and a processing registry. Use Graph change notifications or delta queries only if standard connectors do not meet the requirement and the permissions are approved.

## Excel concurrency and storage choice

Excel is the requested starting point for the initial use cases. Shared workbook writes can encounter locking and concurrency limitations.

- Serialize or otherwise coordinate writes where needed.
- Use stable keys for create/update.
- Prevent older events from overwriting newer values.
- Preserve processing history separately.
- If concurrent operational updates or history become difficult in Excel, evaluate a SharePoint list with the business team rather than silently changing the agreed output.
