---
name: Inbox Promise Tracker Planner
description: "Extracts every promise made in an email thread, who owes it, and the date it comes due, so nothing said in mail quietly expires. Trigger with /inbox-promise-tracker-planner, or in plain words such as use Inbox Promise Tracker Planner for this. Help trigger: /inbox-promise-tracker-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Inbox Promise Tracker Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Meetings, Email and Delegation

Extracts every promise made in an email thread, who owes it, and the date it comes due, so nothing said in mail quietly expires.

## How to trigger this skill

**Command style**

- `/inbox-promise-tracker-planner`
- `/inbox-promise-tracker-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Inbox Promise Tracker Planner for this"
- "Extracts every promise made in an email thread, who owes it, and the date it comes due, so nothing said in mail quietly expires."
- "Run /inbox-promise-tracker-planner on my details"

**Help style** - hear what this skill does without running it:

- `/inbox-promise-tracker-planner help`
- "What does /inbox-promise-tracker-planner do?"
- "What does this skill do?"
- "Explain the Inbox Promise Tracker Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. email thread text
2. today date
3. who is tracking

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Find commitment sentences: will send, will check, by Friday.
2. Attach each promise to its maker and due date.
3. Flag promises with no date and propose a check in day.
4. Sort by due date with overdue first.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
INBOX PROMISE TRACKER PLANNER RESULT
Promise list: <...>
Owners and dates: <...>
Undated promises: <...>
Check in order: <...>
```

## Honesty rules

- Only track promises actually written in the thread; never infer commitments from tone.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Thread: Sam will send contract Friday; Lee will check pricing; Ana promised intro next week.

Output:

```
INBOX PROMISE TRACKER PLANNER RESULT
Promise list: Three promises: contract, pricing check, intro.
Owners and dates: Sam Friday; Lee undated; Ana next week.
Undated promises: Lee pricing check needs a date; propose Wednesday check in.
Check in order: Contract first, then intro, then pricing chase.
```
