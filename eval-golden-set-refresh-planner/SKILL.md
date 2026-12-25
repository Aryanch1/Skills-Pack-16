---
name: Eval Golden Set Refresh Planner
description: "Refreshes an eval golden set so it tracks real current tasks instead of last quarter easy cases. Trigger with /eval-golden-set-refresh-planner, or in plain words such as use Eval Golden Set Refresh Planner for this. Help trigger: /eval-golden-set-refresh-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Eval Golden Set Refresh Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure: Search, Context, Permissions and Cost

Refreshes an eval golden set so it tracks real current tasks instead of last quarter easy cases.

## How to trigger this skill

**Command style**

- `/eval-golden-set-refresh-planner`
- `/eval-golden-set-refresh-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Eval Golden Set Refresh Planner for this"
- "Refreshes an eval golden set so it tracks real current tasks instead of last quarter easy cases."
- "Run /eval-golden-set-refresh-planner on my details"

**Help style** - hear what this skill does without running it:

- `/eval-golden-set-refresh-planner help`
- "What does /eval-golden-set-refresh-planner do?"
- "What does this skill do?"
- "Explain the Eval Golden Set Refresh Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current golden set
2. recent real tasks and failures
3. tasks retired or changed

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Retire cases for features or policies that no longer exist.
2. Add recent failures as new cases with expected behavior.
3. Keep a frozen core subset for trend comparison.
4. Version the set and record why each case changed.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
EVAL GOLDEN SET REFRESH PLANNER RESULT
Retired cases: <...>
New failure cases: <...>
Frozen core: <...>
Version notes: <...>
```

## Honesty rules

- Never tune the golden set to make scores look better; failures belong in it.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Golden set of 100 cases; 15 cover a retired feature; 12 recent failures unrepresented.

Output:

```
EVAL GOLDEN SET REFRESH PLANNER RESULT
Retired cases: 15 retired feature cases removed with reasons logged.
New failure cases: 12 recent failures added with expected answers reviewed by support lead.
Frozen core: 40 case frozen core kept for quarter over quarter comparison.
Version notes: Set versioned as v7 with change notes per case.
```
