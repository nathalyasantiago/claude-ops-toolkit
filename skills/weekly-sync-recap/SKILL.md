---
name: weekly-sync-recap
description: Draft the weekly team sync recap from meeting transcripts and the team's task board, for a human to review before it is posted. Cross-checks owners and flags unclear names instead of guessing.
---

# Weekly Sync Recap

Turns a recurring team meeting into a short, next-steps-oriented recap that someone on the team reviews and posts. The skill drafts. A human decides what goes out.

## When to use
- Right after the weekly [Team] sync (or when someone asks for "the sync recap").
- Can be triggered by a scheduled task 20 to 30 minutes after the meeting ends, so the transcripts have landed.

## Hard rules
- **Draft only.** Never post to [Chat tool], never create, edit or remove anything in [Task board]. The reviewer pastes it.
- **Never invent content.** Every line must trace to a source: a transcript, the task board, a chat message, or something the reviewer said.
- **Never assign a task unless the person took it on in their own words** ("I'll", "I can", "assign it to me"). "Maybe I'll..." is not a commitment. Items agreed without a clear owner become topic lines with no name.
- **Attendance comes from the transcript, not the calendar invite.** Invite lists do not prove who was there.

## Sources (read all of them in full, never only the auto-summary)
1. **Notetaker with speaker labels** (best source: knows who said what). Example: an AI meeting notetaker that identifies speakers.
2. **Second transcript** (e.g. the video-call tool's own notes), ideally speaker-labelled.
3. **Third transcript** (e.g. the docs tool's meeting notes). Often no speaker labels; use as a third check only.
4. **[Task board]:** owners, due dates and status, to confirm what was said.
5. **Team chat channel, same day:** drop next steps that were already done during or right after the call.

> All transcripts come from the same audio. When they agree, it lowers the risk of a typo, **not** of a mishearing. Agreement between them is not independent confirmation.

When sources disagree, prefer the speaker-labelled one, then the next best, and list the disagreement for the reviewer.

## Name hygiene
Keep a small **glossary file** of names and terms the transcripts get wrong (people, partners, suppliers, places), with the correct spelling. Check it before flagging anything. For any proper name you cannot verify in a second, independent source (task board, chat, email), describe it generically and flag `⚠️ name unclear, verify`.

## Leave out
- Personal chit-chat and personal information.
- General explainers that came up (definitions, how a tool works). Topics are decisions, status and dates that matter to the team.
- Opinions voiced in the call that did not become a decision.
- Follow-ups with no clear owner (mention them only in the review list).

## Output format
Two paste-ready blocks, plus a review list.

**1. Channel message** (two lines only):
```
**[Recap name]** [emoji]
_Sync DD/MM · [attendees, first names]_
```

**2. Thread reply:**
- One line per topic: emoji + **short bold title:** + one sentence. No paragraphs.
- A blank line, then **Next steps**, grouped by person: first name in bold on its own line, bullets underneath. Shared items under a combined header (`**Alex & Sam**`). The reviewer's own items go last.
- No "unassigned / lower priority" section.

**3. Before you paste** (in the reviewer's language, not posted):
- Which items came from a clear line in the call (short quote + source + timestamp).
- Which came from the board only.
- Which are your inference.
- Disagreements between transcripts.
- Every `⚠️` owner or name flag.

## If something is missing
- **No transcript at all:** say so at the top, list board items that changed in the last 7 days by owner, and ask the reviewer for bullets. Do not write a recap from the board alone.
- **Some sources missing:** go ahead and say which ones were missing.
- **No meeting happened:** say so plainly.

## Adapting this skill
Replace the placeholders, set your sources in order of trust, and start the glossary with the names your team uses most. The format block is the part teams change most: keep it short.
