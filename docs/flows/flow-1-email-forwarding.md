# Flow 1 - Personal email forwarding

## Purpose

Flow 1 forwards matching emails from a person's personal Outlook Inbox to a configured central mailbox, including attachments.

It is the first implemented reusable template and is intended for cases where email initially arrives in an employee's personal mailbox and the central process needs a copy. Flow 1 currently lives outside a Power Platform Solution. New framework flows will use Solutions as the standard; whether this existing flow should be migrated is undecided.

## Architecture

```text
Employee personal Outlook mailbox
        |
        v
Personal forwarding flow copy
        |
        | Matching rules from configuration JSON
        v
Configured central mailbox
        |
        v
Centrally maintained processing flow
```

Each employee copy uses that employee's Outlook connection. The central processing logic is maintained separately.

## Configuration

The first action after the email trigger is named **Configuration EDIT HERE**. It contains an editable JSON object.

Example:

```json
{
  "forwardTo": "shared-mailbox@example.com",
  "matchMode": "all",
  "from": null,
  "to": null,
  "subject": null,
  "body": null,
  "senderDomain": null
}
```

At least one filter must contain a value. The destination must be one email address.

| Attribute | Meaning |
|---|---|
| `forwardTo` | One destination mailbox address. |
| `matchMode` | `all` requires all populated filters; `any` requires at least one populated filter. |
| `from` | Exact sender email address(es), not display names. |
| `to` | Exact address(es) in the To field; does not search CC or BCC. |
| `subject` | Substrings, words or phrases in the subject. |
| `body` | Substrings, words or phrases in the complete body. |
| `senderDomain` | Exact sender domain(s), without @. Subdomains must be listed separately. |

Each filter accepts a string or an array of strings. Matching ignores case and trims surrounding whitespace. Blank values disable a filter. Values inside an array are OR conditions; `matchMode` combines the populated filters.

Keywords use substring matching, not whole-word matching. Body matching includes HTML markup, which can interrupt a phrase.

## Important current behaviour

- The flow monitors Inbox; filters are evaluated after the email trigger fires. Nonmatching emails can still create flow runs.
- Inbox rules that move messages elsewhere may affect what the trigger sees.
- Matching emails are forwarded using Outlook **Forward an email (V2)**.
- The original message and its attachments are forwarded without loading attachment content into the trigger.
- The forwarding comment adds `[SharedFlowForwarder:v1]`.
- Messages containing this marker are skipped to reduce forwarding loops.
- The marker is loop prevention, not authentication or deduplication. Separate deliveries of the same original can still produce multiple submissions.
- Automatic retries are disabled on the forwarding action to reduce duplicate sends after ambiguous failures.
- Processing a forwarded copy does not move, mark as read or otherwise modify the original email in the person's mailbox.

## Onboarding

1. Use **Send a copy** to distribute the approved template.
2. The colleague creates their copy.
3. The colleague authorizes their own Outlook connection.
4. Configure the filters and destination in **Configuration EDIT HERE**.
5. Test matching and nonmatching emails, including representative attachments.
6. Enable the flow.

Use Send a copy, not Share / add owner. Adding an owner does not make the flow monitor that person's mailbox.

## Maintenance principle

Copies are independent and are not synchronized. Changes to forwarding criteria, destination or intake behaviour must be applied to each copy.

This pattern is accepted because personal mailbox authentication is genuinely required and the forwarding behaviour is expected to remain highly stable. Avoid using this pattern for business logic that is likely to change.

## Guardrails

- Forward only relevant emails approved for central processing.
- Check that the shared mailbox access and data handling are appropriate.
- Prevent forwarding loops and account for duplicate submissions.
- Preserve original sender information needed by the central process.
- Confirm attachment handling for representative file types and protected messages.
- Confirm Power Automate licensing, connector policies and mailbox permissions.
- Give trusted backup maintainers access to the central processing flow and maintain a plan for its connections.

## References

- [Share a cloud flow](https://learn.microsoft.com/en-us/power-automate/create-team-flows)
- [Trigger a cloud flow based on email properties](https://learn.microsoft.com/en-us/power-automate/email-triggers)
