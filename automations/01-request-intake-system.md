# Request intake system (Slack + Notion)

**Type:** system design (no-code workflow + database + form)
**Replaces:** requests arriving by DM, scattered chat messages and a legacy issue tracker form.

## Problem
Requests to [Team] came through many doors. Briefs were incomplete, nobody had one view of what was open, and the team spent time chasing context instead of doing the work.

## How it works
1. **Entry point:** a chat workflow in the team's request channel (`/[command]` → "Open form" button).
2. **Form:** one form with **conditional questions by work type** (business cards, signage, social, banners, translation, partner materials, etc.). Each branch asks only what that type needs. A long free-text "Describe what you need" and an optional file upload close every branch.
3. **Board:** each submission becomes a page on the [request board] database.
4. **Notification:** the database's native automation posts "new request" in the request channel. That post becomes the ticket's thread.
5. **Conversation stays in chat:** requesters never edit the ticket after sending; changes go in the thread. A sync job (see `02`) carries the thread into the ticket.

## Board design
- **Statuses:** New → Triaged → To do → In progress → Ready for review → Blocked → Done / Canceled, plus Backlog.
- **Timestamps per status** (Triaged at, In progress at, Blocked at, Done at), set by native automations. Done at is stamped only on Done, never on Canceled. These make triage-time metrics possible.
- **Waiting on** (select): Requester / Supplier-Partner / Other team / Own team. Always visible on the page. It separates "late because of us" from "late because we are waiting".
- **Project** (relation): empty = a request; filled = a project task. One board for both, split by views.
- **Additional work types** (multi-select, filled at triage) for requests that span several types, without touching the type that drives the form.
- **Suggested owner** (formula by work type), as a hint only.
- **Chat thread** (URL) and two hidden sync markers used by the sync job. Never rename or remove those.
- **Views:** Board, Workload (by owner), All tickets (by project), Backlog. Keep views few.

## Access model
- Company: can comment.
- Team: can edit content.
- Leads: full access.
- Requesters do not get edit rights; they talk in the thread.

## Migration (if you are leaving another tracker)
- Migrate only active items. Map statuses explicitly and write the mapping down.
- Keep the real requester in the ticket body when the "created by" field will show whoever ran the migration.
- Pick a cut-over day, switch every automation to the official channel that day, turn off the old intake, pin a short guide and a 2-minute walkthrough video.

## Lessons
- Renaming a select property through the API broke the form's conditional logic. Form and schema changes are done by hand in the UI, after an audit.
- Never reuse an "empty-looking" property for new data: it may belong to one branch.
- The form cannot block past due dates, so the pre-triage job asks when the due date is earlier than the request date.

## Tools
[Chat tool] workflow builder, [Docs/database tool] database + form + native automations, Claude for auditing the schema and writing the guides.
