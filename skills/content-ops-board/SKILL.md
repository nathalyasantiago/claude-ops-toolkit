---
name: content-ops-board
description: Use when working on [brand]'s content: adding places or topics, writing scripts and captions, scheduling posts or reviewing the weekly status. Loads the Notion board structure, cadence and voice.
---

# Content Ops Board

Gives Claude the full context of a small content team so it can execute inside their system instead of inventing a new one.

## Board (Notion, source of truth: never recreate)

- **PLACES / TOPICS** database: name, handle, category, area, status, priority, link, notes
- **SCRIPTS** database: one row per video, linked to a PLACE; type, status, format, 3-second hook, CTA
- **POSTING MAP** database: editorial calendar linked to SCRIPTS and PLACES; date, platform, format, pillar, status, caption

Replace with your page and data source IDs.

## Cadence

A fixed cycle per place: review video, then carousel, then trend. Filler posts only on off days. One shoot day produces several formats.

## How to help

- **New place:** add a row to PLACES
- **New video:** add a row to SCRIPTS, related to its PLACE
- **Schedule a post:** add a row to POSTING MAP, related to SCRIPTS and PLACES
- **Caption or script:** follow the brand voice below; strong hook, geotag, recurring rating
- **Weekly check-in:** query POSTING MAP for anything late, uncaptioned or unscheduled

## Voice

[Describe tone, language mix, hashtag rules and recurring formats here.]
