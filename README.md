# Claude Ops Toolkit

Claude skills, agent specs and templates I use to run operations work. Each one started as a real problem in a real workflow.

## Skills

| Skill | What it does |
|---|---|
| [job-fit-screener](skills/job-fit-screener/SKILL.md) | Decides whether a job posting is worth applying to before writing a single word, then drafts a proof-based cover letter |
| [brand-identity](skills/brand-identity/SKILL.md) | Applies a brand's palette and typography to every deliverable by default |
| [content-ops-board](skills/content-ops-board/SKILL.md) | Loads a content team's Notion board and voice so Claude can add places, scripts and posts in the right structure |
| [client-context](skills/client-context/SKILL.md) | Briefs Claude on a client (business, quality bar, live project) so every task starts informed |

## Agents

| Agent | What it does |
|---|---|
| [job-alert-triage](agents/job-alert-triage.md) | Scheduled agent that screens job alerts from email every hour and delivers only the good ones, with drafts |

## Templates

| Template | What it's for |
|---|---|
| [CLAUDE.md for ops teams](templates/CLAUDE.md) | Starting instructions for a team using Claude across Notion, Slack and docs |

## How to use

Drop a skill folder into your Claude skills, adjust the placeholders in brackets, and Claude will load it when the task matches its description.

Built by [Nathalya Santiago](https://github.com/nnathalyasantiago-cmd). Case studies in [ops-portfolio](https://github.com/nnathalyasantiago-cmd/ops-portfolio).
