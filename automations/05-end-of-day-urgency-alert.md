# End-of-day urgency alert

**Type:** scheduled Claude task (pre-approved, runs unattended)

## Problem
A request due tomorrow could arrive at 11:00 and still have no owner at 18:00. The morning digest would only surface it the next day, too late.

## Trigger
Weekdays, late afternoon (shortly before the end of the working day).

## Input
[Request board] (read only), team channel (read the last 14 days), ticket comments (read).

## Logic
1. Candidates: status `New`, no Project, no Owner, due **today, the next working day, or already past**, submitted by someone outside the team.
2. Skip if an alert for the same ticket ID was already posted (one alert per ticket, ever).
3. Check whether the pre-triage job already asked the requester about urgency, and pick one of two sentences accordingly.
4. Post one message per ticket in the internal team channel:

```
🤖 Heads-up: <link|[ID]> _[title]_ (from [first name], [department]) is due tomorrow
and hasn't been picked up yet. [We've asked the requester to confirm the urgency. |
The requester hasn't been asked about the urgency yet.] Can someone take a look?
```

## Guardrails
- No @mentions, no signatures, no other channels, no thread replies, no board changes.
- Nothing to report → post nothing.
- Technical failure → post nothing and end with a clear error in the run output.
- Run on a smaller, cheaper model: the logic is simple filtering and a fixed template.

## Design choice
It is a **safety net**, not a second digest: it only fires for the narrow case "urgent, external, untouched at the end of the day". The intake form also asks requesters for a realistic date and points real emergencies to the team channel.
