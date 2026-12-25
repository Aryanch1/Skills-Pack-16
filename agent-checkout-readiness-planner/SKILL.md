---
name: Agent Checkout Readiness Planner
description: "Checks whether an agent can complete checkout on a store: structured cart, clear totals, guest path, and confirmation data. Trigger with /agent-checkout-readiness-planner, or in plain words such as use Agent Checkout Readiness Planner for this. Help trigger: /agent-checkout-readiness-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Checkout Readiness Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure: Search, Context, Permissions and Cost

Checks whether an agent can complete checkout on a store: structured cart, clear totals, guest path, and confirmation data.

## How to trigger this skill

**Command style**

- `/agent-checkout-readiness-planner`
- `/agent-checkout-readiness-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Checkout Readiness Planner for this"
- "Checks whether an agent can complete checkout on a store: structured cart, clear totals, guest path, and confirmation data."
- "Run /agent-checkout-readiness-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-checkout-readiness-planner help`
- "What does /agent-checkout-readiness-planner do?"
- "What does this skill do?"
- "Explain the Agent Checkout Readiness Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. store checkout flow
2. payment methods
3. confirmation format

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Walk the checkout as a machine: cart, totals, taxes, shipping.
2. Confirm totals appear before payment details are asked.
3. Check a guest or account light path exists for agent buyers.
4. Verify confirmation returns order id, total, and delivery estimate.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT CHECKOUT READINESS PLANNER RESULT
Checkout walk: <...>
Total transparency: <...>
Agent buyer path: <...>
Confirmation data: <...>
```

## Honesty rules

- Readiness checks must use test orders; never place real charges to verify.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Shop checkout hides shipping until card entry; confirmation email has no order id in subject.

Output:

```
AGENT CHECKOUT READINESS PLANNER RESULT
Checkout walk: Cart and taxes structured; shipping appears too late.
Total transparency: Move shipping estimate before payment step.
Agent buyer path: Guest checkout exists; account creation optional after purchase.
Confirmation data: Add order id and delivery estimate to confirmation data.
```
