---
name: Shift Handover Open Loops Planner
description: "Writes a shift handover that lists open loops, risks in the next hours, and exactly what the next person should watch first. Trigger with /shift-handover-open-loops-planner, or in plain words such as use Shift Handover Open Loops Planner for this. Help trigger: /shift-handover-open-loops-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Shift Handover Open Loops Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Meetings, Email and Delegation

Writes a shift handover that lists open loops, risks in the next hours, and exactly what the next person should watch first.

## How to trigger this skill

**Command style**

- `/shift-handover-open-loops-planner`
- `/shift-handover-open-loops-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Shift Handover Open Loops Planner for this"
- "Writes a shift handover that lists open loops, risks in the next hours, and exactly what the next person should watch first."
- "Run /shift-handover-open-loops-planner on my details"

**Help style** - hear what this skill does without running it:

- `/shift-handover-open-loops-planner help`
- "What does /shift-handover-open-loops-planner do?"
- "What does this skill do?"
- "Explain the Shift Handover Open Loops Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. outgoing shift notes
2. open incidents or orders
3. next shift staffing

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List open loops with current state and next action.
2. Flag anything likely to break or spike in the next shift.
3. Name the first three checks for the incoming person.
4. Record what was deliberately left undone and why.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SHIFT HANDOVER OPEN LOOPS PLANNER RESULT
Open loops: <...>
Watch risks: <...>
First checks: <...>
Left undone: <...>
```

## Honesty rules

- Handover must state unknowns as unknowns; never smooth over a gap to look tidy.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Support shift: two escalations open, payment provider degraded, one engineer on next shift.

Output:

```
SHIFT HANDOVER OPEN LOOPS PLANNER RESULT
Open loops: Two escalations with owners and next reply times.
Watch risks: Payment provider degradation may spike ticket volume.
First checks: First checks: provider status, oldest escalation, queue depth.
Left undone: Low priority tags left undone to protect escalation time.
```
