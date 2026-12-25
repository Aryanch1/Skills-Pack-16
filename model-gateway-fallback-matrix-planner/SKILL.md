---
name: Model Gateway Fallback Matrix Planner
description: "Builds a fallback matrix for a model gateway: which model takes over per task when the primary fails, slows, or spikes in price. Trigger with /model-gateway-fallback-matrix-planner, or in plain words such as use Model Gateway Fallback Matrix Planner for this. Help trigger: /model-gateway-fallback-matrix-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Model Gateway Fallback Matrix Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure: Search, Context, Permissions and Cost

Builds a fallback matrix for a model gateway: which model takes over per task when the primary fails, slows, or spikes in price.

## How to trigger this skill

**Command style**

- `/model-gateway-fallback-matrix-planner`
- `/model-gateway-fallback-matrix-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Model Gateway Fallback Matrix Planner for this"
- "Builds a fallback matrix for a model gateway: which model takes over per task when the primary fails, slows, or spikes in price."
- "Run /model-gateway-fallback-matrix-planner on my details"

**Help style** - hear what this skill does without running it:

- `/model-gateway-fallback-matrix-planner help`
- "What does /model-gateway-fallback-matrix-planner do?"
- "What does this skill do?"
- "Explain the Model Gateway Fallback Matrix Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tasks routed through the gateway
2. models available
3. failure and price triggers

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map each task to primary, fallback, and last resort models.
2. Set triggers: error rate, latency, or price change.
3. Check fallback quality on real task samples before trusting it.
4. Alert when fallback traffic exceeds a set share.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MODEL GATEWAY FALLBACK MATRIX PLANNER RESULT
Task matrix: <...>
Switch triggers: <...>
Fallback quality check: <...>
Traffic alert: <...>
```

## Honesty rules

- A cheaper fallback that fails the task is an outage with better branding; test it first.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Gateway routes support drafts, summaries, and code help across three models.

Output:

```
MODEL GATEWAY FALLBACK MATRIX PLANNER RESULT
Task matrix: Support drafts primary mid model, fallback small; code help primary large, fallback mid.
Switch triggers: Switch on 5 percent errors or latency doubling for ten minutes.
Fallback quality check: Fallbacks tested on 20 real tasks each before enabling.
Traffic alert: Alert if fallback carries over 25 percent of traffic for a day.
```
