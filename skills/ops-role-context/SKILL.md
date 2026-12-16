---
name: ops-role-context
description: Loads the working context of an operations role (team, scope, quarter plan, systems and house rules) so any task for that role starts with context instead of from zero. Template to fill in for your own role.
---

# [Role] context loader

A "context skill" is not a workflow. It is the briefing a new teammate would need before touching anything. Load it whenever a task involves [Team], its request queue, its systems or its people.

## The role
- **Owns:** [e.g. request intake and prioritization, cross-team deadline coordination, team capacity visibility, building AI tools that remove repetitive operational work].
- **Does not own:** [e.g. creative decisions, people management, priority calls that belong to the designers].
- **Success looks like:** [e.g. time to triage, response time on recurring requests, designer time recovered from status-chasing, adoption of the tools built, zero missed cross-team deadlines].

## The team
| Who (role) | Works on | Notes |
|---|---|---|
| [Head of Team] | | Manager |
| [Lead] | | |
| [Specialist] | | |
| [Part-time contributor] | | Has full tool access |

Rituals: [weekly sync, async weekly update, jam sessions].

## Plan for the period
Write the priorities in the order the team agreed, each with its "done when":
1. **[P1]:** [e.g. make the request desk real: taxonomy, daily triage, WIP limit, response-time commitment]. Done when: [...]
2. **[P2]:** [e.g. requests and capacity in one view: daily digest]. Done when: [...]
3. **[P3]:** [e.g. self-serve for the recurring request types]. Done when: [...]
4. **[P4]:** [e.g. supplier coordination without a single point of failure]. Done when: [...]

## Systems map
- **Intake:** [Chat tool] workflow → [form] → [request board].
- **Board:** statuses [New → Triaged → In progress → Ready for review → Blocked → Done / Canceled, plus Backlog]; key properties [Work type, Owner, Due date, Waiting on, Project, Chat thread].
- **Automations:** list each one with its schedule and what it may write. (See `automations/` in this repo.)
- **Where files live:** [shared drive / asset library].

## House rules (the ones learned the hard way)
- Never create, rename or remove a property, form question or select option without asking first. A rename once broke the form's conditional logic.
- Never reuse an existing property for new data, even if it looks empty: it may belong to one branch of the form.
- "Redundant" means a comment that only repeats a visible property. Never remove information that has no other place to live.
- Never claim a tool "can't" do something without checking its docs first.
- Before stating something as fact to the team, confirm it in a primary source and be ready to quote it.

## Open questions (do not assume, confirm)
- [e.g. Is there a written priority framework?]
- [e.g. Is the WIP limit a mandate or does it need team buy-in?]

## Principle for this phase
First drafts do not need to be perfect. Do not lock decisions the team has not aligned on just to make the design look complete.

## How to adapt
Fill every bracket, keep it under two screens, and update it when a decision changes. Out-of-date context is worse than none.
