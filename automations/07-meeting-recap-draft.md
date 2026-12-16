# Weekly meeting recap draft

**Type:** scheduled Claude task that uses the `weekly-sync-recap` skill.

## Trigger
Every week, about 50 minutes after the sync starts (20 minutes after it ends), so all transcripts have landed.

## Input
- Notetaker transcript with speaker labels (via the meetings connector, or the notes email as fallback).
- Second transcript (video-call tool's notes, from the drive or email).
- Third transcript (docs tool meeting notes).
- [Request board] (read only) to confirm owners and dates.
- Team channel, same day (read only).

## Logic
Follow the skill. The scheduled prompt is allowed to be **newer** than the skill (format changes land there first) and wins when they differ.

## Output
A draft in the run output, never posted:
1. Channel message (two lines).
2. Thread reply (topics + next steps by person).
3. "Before you paste" review list in the reviewer's language: quotes with source and timestamp, board-only items, inferences, transcript disagreements, owner and name flags.

## Guardrails
- Draft only. No writes anywhere.
- No transcript at all → say so and ask for bullets. Never write the recap from the board alone.
- A known-misheard-names list lives in the prompt and grows every week.

## Why a human stays in the loop
The auto-summaries of every transcript tool attributed action items to people who were not in the room, more than once. The reviewer was in the call; her corrections beat any inference.
