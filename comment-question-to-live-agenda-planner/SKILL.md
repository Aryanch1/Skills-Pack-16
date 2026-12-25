---
name: Comment Question To Live Agenda Planner
description: "Turns repeated comment questions into a live session agenda ordered by demand, with answers prepared for the top five. Trigger with /comment-question-to-live-agenda-planner, or in plain words such as use Comment Question To Live Agenda Planner for this. Help trigger: /comment-question-to-live-agenda-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Comment Question To Live Agenda Planner

Author: Aryanmouli Cherupalli

Theme: Creator Delivery and Publishing

Turns repeated comment questions into a live session agenda ordered by demand, with answers prepared for the top five.

## How to trigger this skill

**Command style**

- `/comment-question-to-live-agenda-planner`
- `/comment-question-to-live-agenda-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Comment Question To Live Agenda Planner for this"
- "Turns repeated comment questions into a live session agenda ordered by demand, with answers prepared for the top five."
- "Run /comment-question-to-live-agenda-planner on my details"

**Help style** - hear what this skill does without running it:

- `/comment-question-to-live-agenda-planner help`
- "What does /comment-question-to-live-agenda-planner do?"
- "What does this skill do?"
- "Explain the Comment Question To Live Agenda Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recent comments
2. live session length
3. topics off limits

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Cluster comments into repeated questions with counts.
2. Order the agenda by count and newcomer value.
3. Prepare short answers and demos for the top five.
4. Park off topic questions with a polite redirect line.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
COMMENT QUESTION TO LIVE AGENDA PLANNER RESULT
Question clusters: <...>
Agenda order: <...>
Prepared answers: <...>
Redirect lines: <...>
```

## Honesty rules

- Never fake comment counts to justify a topic the creator wanted anyway.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 120 comments; pricing asked 34 times, setup 27, roadmap 15.

Output:

```
COMMENT QUESTION TO LIVE AGENDA PLANNER RESULT
Question clusters: Three main clusters plus a long tail.
Agenda order: Pricing first, setup second, roadmap third.
Prepared answers: Top answers prepared with screen demos ready.
Redirect lines: Personal account questions redirected to support.
```
