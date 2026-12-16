# Daily team digest (with blocked-request nudge)

**Type:** scheduled Claude task (pre-approved, runs unattended)

## Problem
Nobody had a shared morning view of what came in, what was late and why, and what got unblocked. Leads asked in chat; designers answered in chat; the board was not the source of truth.

## Trigger
Weekdays at 9:00 local time. Monday covers the weekend ("since Friday").

## Input
- [Request board] (read only).
- Request channel threads (read), for the "Unblocked" section.
- Optional: [Production tracker] (read), for the capacity clash section.

## Logic: sections
Requests = tickets without a Project. Project tasks = tickets with a Project.

| # | Section | Rule | Shown |
|---|---|---|---|
| 0 | ✅ Good news | Done within the window (requests and project tasks) | Only if ≥ 1 |
| 1 | 🆕 New | Requests created in the window. Flag "due date before request date, to confirm" | Always |
| 2b | ⏳ Due today | Requests due today, with owner or "no owner yet" | Always |
| 2 | ⏰ Overdue | Requests past due, not Done/Canceled/Backlog, **and not waiting on someone outside the team**. Each line ends with the reason: _(no owner)_, _(not started)_, _(in progress)_, _(in review)_, _(blocked)_ | Always |
| 2c | 🧱 Capacity clash | A supplier's regular order due within N days of one of its custom production windows | Only if ≥ 1 |
| 3 | 🔓 Unblocked | Blocked requests where someone **outside the team** replied in the thread within the window | Always |
| 4a | 🧩 Projects this week | Monday only: project tasks late or due in the next 7 days, grouped by project | Monday |
| 4b | 👥 Load per person | Monday only: active requests + project tasks due within 7 days, per owner | Monday |

Rules that came from team feedback:
- No names in the Overdue section, and never @mentions anywhere. The digest informs; it does not call people out.
- "Overdue but working on it" must not read as failure, so every overdue line shows its reason.
- A due date earlier than the creation date is treated as "to confirm", never as "N days late".
- Correct singular and plural ("1 day late").

## Output (thread format, to keep the channel quiet)
- **Channel message (3 lines):** a greeting that changes daily, the digest title, and a snapshot line: `📊 Snapshot: **X** new · **T** due today · **W** overdue · **U** unblocked`.
- **One thread reply:** all sections. If everything is zero, a single "All quiet" line.

## Part B: blocked-request nudge
Merged into the digest run to save usage.
- Candidates: requests Blocked for 8+ days, waiting on the requester, a supplier or another team, with a chat thread.
- Skip if anyone (a person, not a bot) wrote in the thread in the last 8 days, if a nudge was sent less than 8 days ago, or if the requester is on the team.
- Reply once in the ticket's thread, mentioning the requester, with three options: share an update / move to Backlog for now / close it. Never move or close the ticket automatically.

## Guardrails
- Only writes: the digest (message + one reply) and nudge replies.
- If the board query fails technically, post nothing.
- Logs, per ticket, what was posted or skipped and why (in the run output, not in chat).
