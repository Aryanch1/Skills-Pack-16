---
name: Weekly Commitment Renegotiation Planner
description: "Reviews a week of commitments against real capacity and renegotiates the overflow early instead of missing silently. Trigger with /weekly-commitment-renegotiation-planner, or in plain words such as use Weekly Commitment Renegotiation Planner for this. Help trigger: /weekly-commitment-renegotiation-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Weekly Commitment Renegotiation Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Meetings, Email and Delegation

Reviews a week of commitments against real capacity and renegotiates the overflow early instead of missing silently.

## How to trigger this skill

**Command style**

- `/weekly-commitment-renegotiation-planner`
- `/weekly-commitment-renegotiation-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Weekly Commitment Renegotiation Planner for this"
- "Reviews a week of commitments against real capacity and renegotiates the overflow early instead of missing silently."
- "Run /weekly-commitment-renegotiation-planner on my details"

**Help style** - hear what this skill does without running it:

- `/weekly-commitment-renegotiation-planner help`
- "What does /weekly-commitment-renegotiation-planner do?"
- "What does this skill do?"
- "Explain the Weekly Commitment Renegotiation Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. commitments with deadlines
2. real available hours
3. which items can move

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Total committed hours honestly, including meetings.
2. Mark items that cannot fit and rank by consequence.
3. Draft renegotiation messages before deadlines pass.
4. Protect one buffer block for surprises.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WEEKLY COMMITMENT RENEGOTIATION PLANNER RESULT
Capacity total: <...>
Overflow items: <...>
Renegotiation drafts: <...>
Buffer block: <...>
```

## Honesty rules

- Never solve overflow by assuming unpaid overtime as the default plan.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Five deliverables estimated 30 hours; available focus time is 18 hours after meetings.

Output:

```
WEEKLY COMMITMENT RENEGOTIATION PLANNER RESULT
Capacity total: Committed 30 hours against 18 available; overflow 12 hours.
Overflow items: Two low consequence items move to next week.
Renegotiation drafts: Drafts sent Monday, not Friday, with new dates proposed.
Buffer block: Friday afternoon kept as buffer.
```
