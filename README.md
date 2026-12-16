# Claude Ops Toolkit

Skills, automation specs, playbooks and templates for running operations with Claude. Each one started as a real problem in a real workflow.

Most of what's here comes from one system I built and ran in production for an in-house brand and design team: request intake, triage, daily visibility, meeting recaps and self-serve tools. The rest comes from my own freelance workflow. Everything was made generic: company names, people, internal links and internal figures were removed, and placeholders look like `[Team]`, `[Tool]`, `[Request board]`.

## Stack
Claude (skills, scheduled tasks, artifacts, Claude Code) · Slack · Notion · Google Drive · Gmail. The patterns work with any chat tool and any database that has forms and an API.

## How the team system fits together
```
request → chat workflow → form (01) → board
                                  ├─ pre-triage comment + requester question (03)
                                  ├─ thread ↔ comments sync (02)
                                  ├─ morning digest + nudges (04)
                                  └─ end-of-day safety net (05)
weekly sync → recap draft (07 + skill) → human review → team channel
repeat requests → self-serve generator → usage log (06)
```

## Skills (`skills/`)
| Skill | What it does |
|---|---|
| [weekly-sync-recap](skills/weekly-sync-recap/SKILL.md) | Drafts the weekly sync recap from 3 transcripts + the board, with a review list of sources and flags |
| [ops-role-context](skills/ops-role-context/SKILL.md) | Template for a context skill: role, team, plan, systems and house rules |
| [custom-production-tracker](skills/custom-production-tracker/SKILL.md) | Rules and update routine for tracking one-off physical productions from evidence only |
| [job-fit-screener](skills/job-fit-screener/SKILL.md) | Decides whether a job posting is worth applying to before writing a single word, then drafts a proof-based cover letter |
| [brand-identity](skills/brand-identity/SKILL.md) | Applies a brand's palette and typography to every deliverable by default |
| [content-ops-board](skills/content-ops-board/SKILL.md) | Loads a content team's Notion board and voice so Claude can add places, scripts and posts in the right structure |
| [client-context](skills/client-context/SKILL.md) | Briefs Claude on a client (business, quality bar, live project) so every task starts informed |

## Automations and agents (`automations/`, `agents/`)
| # | Spec | Trigger |
|---|---|---|
| 01 | [Request intake system](automations/01-request-intake-system.md) | Chat workflow → conditional form → board |
| 02 | [Chat ↔ board thread sync](automations/02-chat-board-thread-sync.md) | Every 2 h, weekdays |
| 03 | [Ticket pre-triage](automations/03-ticket-pre-triage.md) | Twice a day, weekdays |
| 04 | [Daily team digest + blocked nudge](automations/04-daily-team-digest.md) | 9:00, weekdays |
| 05 | [End-of-day urgency alert](automations/05-end-of-day-urgency-alert.md) | Late afternoon, weekdays |
| 06 | [Self-serve usage log](automations/06-self-serve-usage-log.md) | Weekly |
| 07 | [Meeting recap draft](automations/07-meeting-recap-draft.md) | Weekly, after the sync |
| · | [Job alert triage](agents/job-alert-triage.md) | Hourly, working hours |

## Artifacts and tools (`artifacts/`)
- [Self-serve print asset generator](artifacts/self-serve-print-asset-generator.md): business cards without a design ticket
- [Design-to-print PDF pipeline](artifacts/design-to-print-pdf-pipeline.md)
- [Team AI tool catalog](artifacts/ops-tool-catalog.md)
- [Lightweight request board for another team](artifacts/request-board-for-another-team.md)

## Playbooks (`playbooks/`)
- [Evidence-first AI operations](playbooks/evidence-first-ai-ops.md): the rules every automation here follows
- [Tuning scheduled tasks to a usage limit](playbooks/scheduled-task-usage-tuning.md)

## Templates (`templates/`)
- [CLAUDE.md for ops teams](templates/CLAUDE.md): starting instructions for a team using Claude across Notion, Slack and docs

## Using these
- **Skills:** drop the folder into your Claude skills, replace the placeholders in brackets, and Claude loads it when the task matches its description.
- **Automation specs:** each one lists trigger, input, logic, output and guardrails. Copy it into a scheduled task prompt, replace the placeholders with your IDs, and keep the guardrails section intact.

Built by [Nathalya Santiago](https://github.com/nathalyasantiago) · [nathalya-santiago.vercel.app](https://nathalya-santiago.vercel.app). Case studies in [ops-portfolio](https://github.com/nathalyasantiago/ops-portfolio).
