# Team AI tool catalog

**Type:** database (in the team's docs tool), one row per tool or automation.

## Problem
As automations and AI tools multiplied, nobody could say what existed, who owned it, whether it was live, or where to find it. People rebuilt things that already existed, or kept asking the builder.

## What it is
A single list of every AI tool and automation the team uses or is building, embedded directly in the team's AI page (no extra click to see it).

| Property | Values |
|---|---|
| Name | |
| What it does | one sentence, written for the user |
| For who | everyone / team / a function |
| Status | ✅ Live · 🧪 Testing · 🛠 Building · 💡 Idea |
| Owner | person |
| Link | the tool itself (the catalog only holds the link) |
| Notes | schedule, caveats, "to confirm" |

## How it was built
1. Collected candidates from the team's AI page, chat channels and the list of scheduled tasks.
2. Wrote every "What it does" in plain language.
3. Marked anything found only by search as "to confirm" for the owner to validate.
4. Added new rows whenever a tool launched (including tools built by other teams that the team uses).

## How to adapt
Start with what is live, not the wish list. Keep one sentence per tool. Review statuses monthly; a catalog with stale "Testing" rows loses trust fast.

## How to announce a new tool (pattern we liked)
New tool name in bold → "This has two goals" with two short bullets → how to use it in one sentence (command in code + "or just ask Claude") → a 10-second video → ask for feedback and tag the right group.
