---
name: Context Freshness Sla Planner
description: "Defines how fresh each context source for an agent must be, and what the agent does when a source goes stale. Trigger with /context-freshness-sla-planner, or in plain words such as use Context Freshness Sla Planner for this. Help trigger: /context-freshness-sla-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Context Freshness Sla Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure: Search, Context, Permissions and Cost

Defines how fresh each context source for an agent must be, and what the agent does when a source goes stale.

## How to trigger this skill

**Command style**

- `/context-freshness-sla-planner`
- `/context-freshness-sla-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Context Freshness Sla Planner for this"
- "Defines how fresh each context source for an agent must be, and what the agent does when a source goes stale."
- "Run /context-freshness-sla-planner on my details"

**Help style** - hear what this skill does without running it:

- `/context-freshness-sla-planner help`
- "What does /context-freshness-sla-planner do?"
- "What does this skill do?"
- "Explain the Context Freshness Sla Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. context sources the agent reads
2. how fast each changes
3. cost of acting on stale data

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Classify sources by change speed: minutes, days, months.
2. Set a freshness limit per class with an owner.
3. Define stale behavior: warn, ask, or refuse to act.
4. Log stale source incidents weekly.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CONTEXT FRESHNESS SLA PLANNER RESULT
Source classes: <...>
Freshness limits: <...>
Stale behavior: <...>
Incident log: <...>
```

## Honesty rules

- An agent acting on stale prices or stock must say so, never present them as current.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sources: price list weekly, stock hourly, policy docs quarterly.

Output:

```
CONTEXT FRESHNESS SLA PLANNER RESULT
Source classes: Stock minutes class; prices days; policies months.
Freshness limits: Stock limit one hour; prices seven days; policies ninety days.
Stale behavior: Stale stock blocks quoting; stale policy warns and links source date.
Incident log: Weekly log reviews blocked quotes.
```
