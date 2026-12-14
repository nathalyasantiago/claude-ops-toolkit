# Agent: Job Alert Triage

A scheduled Claude agent that turns a noisy inbox of job alerts into a short list of applications worth sending.

## Schedule
Every hour during working hours (local time).

## Inputs
- Job alert emails (Gmail), from saved searches on the freelance platform
- The [job-fit-screener](../skills/job-fit-screener/SKILL.md) skill for scoring
- A Notion database of past applications, to avoid duplicates

## Steps
1. Read alerts received since the last run.
2. Skip anything already in the applications database.
3. Score each post with job-fit-screener: Good match / Partial fit / Not for you.
4. Drop "Not for you". For the rest, draft a cover letter.
5. Deliver one short message: the good jobs, why they fit, and the drafts.

## Rules
- Never apply automatically. A human sends every application.
- Prefer small, operating companies over side projects.
- Flag budget or location requirements that rule a job out.

## Why it works
Getting to a good post in the first hour matters more than writing the perfect letter on day three.
