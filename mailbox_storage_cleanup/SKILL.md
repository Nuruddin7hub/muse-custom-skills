# Mailbox Storage Cleanup

## Decide when the user delegates the judgment

- Treat wording such as delete what you think is best as the decision itself, within the scope the user named, and do not bounce a detailed keep or delete choice back to them.

- Explain the plan in one or two plain sentences before you start, naming what will go, what stays protected, and that a record is saved first.

- Ask only when a candidate falls outside the delegated scope, such as personal, financial, academic, or sent mail the user did not include.

## Audit and save the record before deleting

- Measure the quota, the used space, and the folder sizes first, then find the bulk senders and large messages that actually account for the usage.

- Save an inventory of everything slated for deletion before the first delete, with sender, count, date range, and subject themes, and state plainly when the record is a summary rather than a verbatim copy.

- Protect every keep category the user named or the audit shows is real mail, such as work, school, finance, personal, and sent mail, and verify a sample of each protected category is still present after each batch.

- Restrict each batch to the intended folder as well as the sender, because a sender search across folders can catch archived or otherwise protected copies.

- Show the saved record in the same message that says it is ready, as an attachment or a working link, and never claim an artifact or file is ready without showing it there.

## Delete, verify, and disclose

- Delete in batches by sender or category, then recheck the folder counts and the used space before deciding whether another batch is needed.

- Empty the deleted items only when freeing quota requires it and the inventory is already saved, and name in the opening plan that this step is what makes the deletion permanent.

- Stop when the remaining mail is mostly real mail the user may need, even when more space could be freed by widening the scope.

- Report the before and after usage, what was deleted, what was kept, and anything caught by a batch that was not meant to go, in the same report.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for searching, counting, and trashing mail in a connected Gmail mailbox.

- [Outlook Mail](/opt/hatch/connectors/outlook_mail/CONNECTOR.md) for searching and managing mail in a connected Outlook mailbox.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Outlook on the web](https://outlook.office.com/) for folder sizes, storage quota, and bulk deletion when the connector cannot do them. Carry the mailbox, the protected categories, and the exact senders into `browser.browse`, and verify folder counts and quota there after each batch.

## Alternatives for better results

- Unsubscribe from repeat bulk senders after the cleanup, so the same mass mail does not refill the mailbox.

- Archive a category instead of deleting it when quota is not the problem and the user may need the messages again.
