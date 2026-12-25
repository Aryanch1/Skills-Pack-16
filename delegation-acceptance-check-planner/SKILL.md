---
name: Delegation Acceptance Check Planner
description: "Checks a delegated task was actually accepted: owner confirmed, first step named, deadline agreed, and check in set. Trigger with /delegation-acceptance-check-planner, or in plain words such as use Delegation Acceptance Check Planner for this. Help trigger: /delegation-acceptance-check-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Delegation Acceptance Check Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Meetings, Email and Delegation

Checks a delegated task was actually accepted: owner confirmed, first step named, deadline agreed, and check in set.

## How to trigger this skill

**Command style**

- `/delegation-acceptance-check-planner`
- `/delegation-acceptance-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Delegation Acceptance Check Planner for this"
- "Checks a delegated task was actually accepted: owner confirmed, first step named, deadline agreed, and check in set."
- "Run /delegation-acceptance-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/delegation-acceptance-check-planner help`
- "What does /delegation-acceptance-check-planner do?"
- "What does this skill do?"
- "Explain the Delegation Acceptance Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. task handed over
2. owner reply if any
3. deadline

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Confirm the owner said yes in words, not just received it.
2. Ask for their first step and when it happens.
3. Agree the check in point before the deadline.
4. Escalate politely if acceptance stays silent 24 hours.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DELEGATION ACCEPTANCE CHECK PLANNER RESULT
Acceptance status: <...>
First step: <...>
Check in point: <...>
Silence plan: <...>
```

## Honesty rules

- Sent is not accepted; never report delegation done without the owner yes.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Report delegated to Tom Monday; no reply by Tuesday; due Friday.

Output:

```
DELEGATION ACCEPTANCE CHECK PLANNER RESULT
Acceptance status: Acceptance not confirmed; only delivery receipt exists.
First step: Ask Tom to name first step today.
Check in point: Check in Wednesday noon, halfway to Friday deadline.
Silence plan: If silent by Wednesday, reassign or do the first slice personally.
```
