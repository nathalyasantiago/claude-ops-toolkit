# Self-serve print asset generator (business cards)

**Type:** Claude artifact (single-page web app), later folded into a shared internal template app.

## Problem
Business cards were one of the most repetitive request types: same template, different name. Each one waited in the design queue for days for a few minutes of work.

## What it does
An employee fills in their details, checks a preview, downloads a print-ready PDF and orders from the print vendor themselves. The design team is notified for volume tracking, not for approval.

## Flow
1. **Form:** name, title, phone (with an optional "this is also my messaging number" box), email, department, card colour, card version (global or other languages).
2. **Self-check:** a short checklist before download (spelling, phone format, title).
3. **Preview:** front and back, rendered from the same code as the print file, so what you see is what prints.
4. **Download:** print-ready PDF with bleed, plus screen-only PNGs.
5. **Order guide:** opens the vendor's exact product page, shows a spec table (size, finish, corners, sides) and warns about the two settings people usually get wrong.
6. **Log:** each download is saved in the app's own data store; a weekly job copies it to a log database (see `automations/06`). An optional field takes the vendor order number to mark the card as ordered.
7. **How-to video:** a short screen walkthrough of the whole flow, linked from the app and from the automatic reply on new business card tickets.

## Decisions made with the team
- **Locked template, no approval step.** If the tool leaves no room for off-brand output, an approval gate adds delay without adding safety. The notification is a log, not a gate.
- **Each employee uses their own vendor account** (avoids wrong saved addresses and cards; keeps reorder history per person).
- **No QR code on the card** (low scan rates seen before).
- **Colour choice** inside the brand palette.

## How it was built
- Iterated with Claude as a single HTML file: form, live SVG preview, PDF generation in the browser, artifact data store for the log.
- Specs checked against the vendor's templates and the brand's master file.
- Later moved into a shared internal app that hosts all brand templates; the artifact stayed as the prototype.

## What to watch
- Fonts: a script-specific font (e.g. for Japanese) may not cover other scripts. Check before advertising "other languages".
- Artwork drawn in code is fine for small runs; use the official master export for large orders.

## Early results
- Before: every card was a ticket done by a designer.
- After launch, the first requester from Sales generated and ordered her own cards. Team feedback: the tool was "super easy" to use; the only friction was the vendor's ordering page, which led to the how-to video.
- The next request, which needed a non-Latin script, was sent to the self-serve tool instead of the design queue.

## Reusable pattern
Any request with **fixed layout + variable text** (badges, name tags, partner flyers with a coupon field, countertop cards) fits this model: locked template, self-check, exact preview, print-ready file, vendor guide, usage log.
