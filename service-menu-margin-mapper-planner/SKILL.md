---
name: Service Menu Margin Mapper Planner
description: "Maps a service menu by margin and demand so the owner promotes profitable work and reprices or drops the rest. Trigger with /service-menu-margin-mapper-planner, or in plain words such as use Service Menu Margin Mapper Planner for this. Help trigger: /service-menu-margin-mapper-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Service Menu Margin Mapper Planner

Author: Aryanmouli Cherupalli

Theme: Local First AI and SMB Micro SaaS

Maps a service menu by margin and demand so the owner promotes profitable work and reprices or drops the rest.

## How to trigger this skill

**Command style**

- `/service-menu-margin-mapper-planner`
- `/service-menu-margin-mapper-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Service Menu Margin Mapper Planner for this"
- "Maps a service menu by margin and demand so the owner promotes profitable work and reprices or drops the rest."
- "Run /service-menu-margin-mapper-planner on my details"

**Help style** - hear what this skill does without running it:

- `/service-menu-margin-mapper-planner help`
- "What does /service-menu-margin-mapper-planner do?"
- "What does this skill do?"
- "Explain the Service Menu Margin Mapper Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. services offered
2. price and time per service
3. demand per service

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compute margin per hour for each service from real times.
2. Plot demand against margin into four groups.
3. Promote high margin, high demand services first.
4. Reprice, bundle, or drop low margin time sinks with owner approval.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SERVICE MENU MARGIN MAPPER PLANNER RESULT
Margin per hour: <...>
Demand map: <...>
Promotion order: <...>
Reprice or drop list: <...>
```

## Honesty rules

- Margin math must use real job times, not the optimistic times on the price list.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Cleaning company: regular cleans, deep cleans, move out cleans, add ons.

Output:

```
SERVICE MENU MARGIN MAPPER PLANNER RESULT
Margin per hour: Regular clean best margin per hour; move out worst despite high price.
Demand map: Deep cleans high demand, mid margin; add ons low demand, high margin.
Promotion order: Promote regular plans and add ons to existing clients.
Reprice or drop list: Move out cleans repriced by owner or limited to weekdays.
```
