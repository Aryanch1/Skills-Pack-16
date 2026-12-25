---
name: Van Stock Replenishment Planner
description: "Plans van stock for field crews: minimum levels per part, restock triggers, and a Friday count that takes ten minutes. Trigger with /van-stock-replenishment-planner, or in plain words such as use Van Stock Replenishment Planner for this. Help trigger: /van-stock-replenishment-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Van Stock Replenishment Planner

Author: Aryanmouli Cherupalli

Theme: Local First AI and SMB Micro SaaS

Plans van stock for field crews: minimum levels per part, restock triggers, and a Friday count that takes ten minutes.

## How to trigger this skill

**Command style**

- `/van-stock-replenishment-planner`
- `/van-stock-replenishment-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Van Stock Replenishment Planner for this"
- "Plans van stock for field crews: minimum levels per part, restock triggers, and a Friday count that takes ten minutes."
- "Run /van-stock-replenishment-planner on my details"

**Help style** - hear what this skill does without running it:

- `/van-stock-replenishment-planner help`
- "What does /van-stock-replenishment-planner do?"
- "What does this skill do?"
- "Explain the Van Stock Replenishment Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. parts used weekly
2. van storage limits
3. supplier lead times

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set minimum level per part from weekly usage.
2. Trigger restock when a job uses the last spare.
3. Count only fast moving parts weekly; slow parts monthly.
4. Keep one emergency kit sealed and checked monthly.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VAN STOCK REPLENISHMENT PLANNER RESULT
Minimum levels: <...>
Restock triggers: <...>
Count routine: <...>
Emergency kit: <...>
```

## Honesty rules

- Stock levels from memory fail; base minimums on actual job usage records.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Plumbing van: valves, connectors, and sealant used daily; heaters ordered per job.

Output:

```
VAN STOCK REPLENISHMENT PLANNER RESULT
Minimum levels: Minimums set for 14 fast parts from last month usage.
Restock triggers: Using the last spare adds it to the restock list immediately.
Count routine: Friday ten minute count of fast parts only.
Emergency kit: Emergency leak kit sealed, checked first Monday monthly.
```
