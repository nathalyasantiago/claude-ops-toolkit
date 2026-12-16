# Two-way thread sync: chat ↔ ticket comments

**Type:** scheduled Claude task (pre-approved, runs unattended)

## Problem
Conversation about a request happened in chat threads; the ticket on the board had none of it. Anyone opening the ticket missed context, and comments left on the ticket never reached the requester.

## Trigger
Weekdays, every 2 hours during working hours (started hourly; reduced to save usage).

## Input
- The request channel (read).
- The request board (read; write only to three control properties and the page icon).

## Logic
**Part 0: link new tickets to their thread.** Read the last 3 days of the channel, find the board's "new request" notifications, and fill the ticket's `Chat thread` URL if empty. Never overwrite.

**Ticket list:** every ticket with `Chat thread` filled and status not Done / Canceled. Skip threads that do not open with the board's own notification (e.g. old threads from a previous tracker).

**Part 1: chat → ticket.** For each new reply (newer than `Last chat sync`), add a comment `💬 [Chat] {author}: {text} ({date})`.
- Convert every link into a clickable markdown link. Mentions become first names.
- Attach real files (up to 3 per comment, size-capped). If a file can't be uploaded, add a link to it in chat instead of failing the run.
- Then save the latest reply timestamp in `Last chat sync`.

**Part 2: ticket → chat.** For each new comment (after `Last board sync`), reply in the thread `📝 [Board] {author}: {text} ({date})`. Comments written by the pre-triage job for the requester are posted without the prefix and with a mention of the requester. Then save the comment id in `Last board sync`.

**Part 3 (optional): self-serve redirect.** For new requests of a type that is now self-serve, reply once in the thread with the self-serve link, the steps and a short video. One message per ticket, never on internal requests, never on tickets older than the launch date.

**Part 4 (optional): status dot.** Set the ticket's page icon to a colored dot by status (e.g. New ⚪, Triaged 🟡, In progress 🔵, Review 🟠, Blocked 🔴, Done 🟢). Only the icon changes.

## Loop protection
- Never sync back anything that starts with the other side's prefix (`💬 [Chat]`, `📝 [Board]`, `🤖`).
- Ignore bot and app messages.
- Control properties are the source of truth for "already synced".

## Output
Comments and thread replies. No other messages, no other channels, no other properties.

## Failure behavior
If one ticket fails, skip it and continue. If nothing is new, do nothing.

## Tools
Claude scheduled task, [Chat tool] connector (read channel, read thread, send message, read file), [Board tool] connector (query, comments, file upload, update page properties).
