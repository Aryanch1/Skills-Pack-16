---
name: Per Seat Agent Usage Cap Planner
description: "Sets per seat agent usage caps for a team so heavy users get coaching or bigger plans before one seat eats the budget. Trigger with /per-seat-agent-usage-cap-planner, or in plain words such as use Per Seat Agent Usage Cap Planner for this. Help trigger: /per-seat-agent-usage-cap-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Per Seat Agent Usage Cap Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure: Search, Context, Permissions and Cost

Sets per seat agent usage caps for a team so heavy users get coaching or bigger plans before one seat eats the budget.

## How to trigger this skill

**Command style**

- `/per-seat-agent-usage-cap-planner`
- `/per-seat-agent-usage-cap-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Per Seat Agent Usage Cap Planner for this"
- "Sets per seat agent usage caps for a team so heavy users get coaching or bigger plans before one seat eats the budget."
- "Run /per-seat-agent-usage-cap-planner on my details"

**Help style** - hear what this skill does without running it:

- `/per-seat-agent-usage-cap-planner help`
- "What does /per-seat-agent-usage-cap-planner do?"
- "What does this skill do?"
- "Explain the Per Seat Agent Usage Cap Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. team seats and roles
2. monthly agent budget owner set
3. usage by seat last month

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set a soft cap that warns and a hard cap that pauses.
2. Give power roles a higher cap with a stated reason.
3. Review top seats monthly for workflow fixes, not blame.
4. Let unused cap roll to a shared pool if owner agrees.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PER SEAT AGENT USAGE CAP PLANNER RESULT
Soft and hard caps: <...>
Role exceptions: <...>
Monthly review: <...>
Shared pool rule: <...>
```

## Honesty rules

- Caps must be visible to the seat holder before they hit them, never a surprise cutoff.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Team of 12, monthly budget set by owner, two seats used 60 percent last month.

Output:

```
PER SEAT AGENT USAGE CAP PLANNER RESULT
Soft and hard caps: Soft cap at 70 percent of fair share, hard cap at 150 percent.
Role exceptions: Support lead seat gets double cap for ticket volume.
Monthly review: Top seats reviewed for prompt and workflow improvements.
Shared pool rule: Unused cap pools for month end spikes.
```
