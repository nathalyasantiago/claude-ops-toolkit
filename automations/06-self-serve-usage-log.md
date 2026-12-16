# Self-serve usage log

**Type:** scheduled Claude task (pre-approved, runs unattended)

## Problem
Once a request type becomes self-serve, it stops appearing on the request board. Without a log, nobody can say whether the self-serve tool is being used, or whether it actually replaced tickets.

## Trigger
Weekly (Monday morning). Started daily; reduced once volume turned out to be low.

## Input
- **A:** the self-serve tool's own download records (a small document store inside the tool: one document per generated file, with `synced` flags).
- **B:** Done tickets of the same type on the [request board] (for the requests that still came in the old way).

## Logic
**Part A: tool downloads.**
1. Read documents where `synced == false`.
2. Skip obvious tests (empty name, the form's example values) and mark them synced.
3. Create one row per download in the [Usage log] database (name, role, department, version, status `Generated`). Link the person only on an exact email match.
4. Mark the document `synced`, storing the new row's URL. Use optimistic versioning so two runs never create duplicates.
5. For downloads later marked `Ordered` (the user typed the vendor order number), update the row: status `Ordered`, order number, date.

**Part B: tickets.** For Done tickets of that type not already in the log (match by page id), create a row with `Source = Ticket`. Never count Canceled tickets.

## Output
One database that answers "how many, through which channel, ordered or not".

## Guardrails
- Write only to the log database and the tool's own records. Never touch tickets or chat.
- If the tool's data store is not reachable, still do Part B and fail the run visibly for Part A. Do not improvise another route.
- Leave any field without evidence empty.

## Lesson
When the self-serve tool moved into a shared internal app, downloads started being logged there instead. Check where usage is actually recorded before trusting a zero.
