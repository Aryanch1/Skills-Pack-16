---
name: Notes To Calendar Holds Planner
description: "Turns scattered notes into tentative calendar holds for deadlines, follow ups, and prep time before the week fills up. Trigger with /notes-to-calendar-holds-planner, or in plain words such as use Notes To Calendar Holds Planner for this. Help trigger: /notes-to-calendar-holds-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Notes To Calendar Holds Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Meetings, Email and Delegation

Turns scattered notes into tentative calendar holds for deadlines, follow ups, and prep time before the week fills up.

## How to trigger this skill

**Command style**

- `/notes-to-calendar-holds-planner`
- `/notes-to-calendar-holds-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Notes To Calendar Holds Planner for this"
- "Turns scattered notes into tentative calendar holds for deadlines, follow ups, and prep time before the week fills up."
- "Run /notes-to-calendar-holds-planner on my details"

**Help style** - hear what this skill does without running it:

- `/notes-to-calendar-holds-planner help`
- "What does /notes-to-calendar-holds-planner do?"
- "What does this skill do?"
- "Explain the Notes To Calendar Holds Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. notes with dates and tasks
2. calendar working hours
3. prep time rules

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract every date bound item from the notes.
2. Create holds for the work itself, not just the deadline.
3. Add prep holds before meetings that need material.
4. Mark holds tentative where the date is unconfirmed.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
NOTES TO CALENDAR HOLDS PLANNER RESULT
Date items found: <...>
Work holds: <...>
Prep holds: <...>
Tentative marks: <...>
```

## Honesty rules

- Never place a firm hold on a date the notes only guessed at.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Notes: proposal due 12th, board call 15th needs deck, renew domain sometime in June.

Output:

```
NOTES TO CALENDAR HOLDS PLANNER RESULT
Date items found: Three items: proposal, board call, domain renewal.
Work holds: Proposal work hold on 10th and 11th mornings.
Prep holds: Deck prep hold day before board call.
Tentative marks: Domain renewal tentative in early June, confirm exact date.
```
