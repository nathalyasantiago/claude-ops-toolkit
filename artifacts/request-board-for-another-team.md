# Lightweight request board for a second team

**Type:** database + conditional form (docs tool), proof of concept.

## Problem
After the first team's request system worked, a small content team asked for "something similar but simpler" for their content requests.

## What was reused and what was not
- **Reused:** one form with conditional questions by work type; one board; status timestamps; chat thread per request.
- **Changed:** status names in the team's own vocabulary; a separate board in the team's own space (no link to the first team's board); fields like "Who will be featured" and "Who is posting" as person properties.
- **Left out on purpose:** automations. A small team first needs to agree on the form.

## Build order
1. Private draft database, with one example card.
2. Form with conditional branches. When two branches ask the same question, use separate properties named with the branch (`Draft: [Type A]`, `Draft: [Type B]`) so the conditional logic stays clean.
3. Card layout.
4. Share with the requesting team for review of required and conditional fields.
5. Only then: intake channel → thread sync → other automations, sized for a small team.
6. Move to the team's space once approved.

## Rule of thumb
Before automating a request type, check whether it is already self-serve somewhere. Automating intake for work nobody needs to request is waste.
