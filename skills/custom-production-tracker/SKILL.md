---
name: custom-production-tracker
description: Rules and update routine for a database that tracks one-off physical productions (custom signage, installations, printed kits) from planning to install, filled only from evidence in tickets and chat.
---

# Custom production tracker

Standard, catalogue items usually already have a system (an ordering tool, a stock sheet, a warehouse). Custom one-offs do not: once the artwork is done, nobody tracks the production, the supplier, the shipping and the install. This skill covers that gap.

## Two worlds, one rule
- **Standard items** are tracked elsewhere. Never duplicate them here; link to them.
- **Custom productions** live in the **[Production tracker]** database.

## Database structure
- **One row = one order + one supplier.**
- **Stage:** Planning → Design → Production → Installed, plus Blocked and Not needed. (Validate the stages with the person who runs production. Ours changed after their first review.)
- **Waiting on** (fill when Blocked): Supplier, Partner / venue, [Other team], Requester, Own team.
- **Supplier:** a select built from the official supplier list, prefixed by region. Never free text (free text cannot be audited). A new supplier goes into the supplier list first.
- **Source ticket:** optional relation to the request board. Fill it when a ticket exists.
- **Owner now:** whoever has the ball, not whoever started it.
- **Production to install:** a date range. It draws the timeline view.
- Optional: Location, Type (e.g. owned site / hosted site), Quote approved & paid (checkbox), Cost, Install photo, Notes.
- **Views:** Overview (board by stage + timeline + blocked), All productions, Timeline, Blocked.
- **New-row template** with the checklist, the supplier links and the tools, so each production has them at hand.

## Hard rules
- Never change properties of the request board or its form.
- Never create, rename or post anything without asking the owner first.
- **Never invent a stage, date, supplier or owner.** Fill only what a ticket or a chat message says, and write the source in Notes (channel + date). If something is an inference, say so in Notes ("confirm with [production lead]").
- Keep the database as a full-page database (open it and land on the table). Use views, not wrapper pages.
- Keep checkboxes off board cards; they get ticked by accident.
- Before saying something is done, re-check the views.

## Update routine
1. Query the request board for production-type tickets (main type or additional types).
2. Read each ticket's chat thread, then search the production channel for the location name.
3. Update Stage, Waiting on, Supplier, Owner now and dates **only from evidence**, with the source in Notes.
4. Report back in a short table: what changed, and what is still to confirm.

## Optional: capacity clash alert
If one supplier serves both custom productions and regular orders, a daily digest can flag when a regular order's due date falls within N days of a custom production window for the same supplier. Show the alert only when there is a clash.

## How to adapt
Rename stages and "Waiting on" options to your process, point the supplier select at your real list, and start by back-filling a curated set of recent productions (with sources), not the whole history.
