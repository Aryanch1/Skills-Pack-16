---
name: Machine Readable Pricing Page Planner
description: "Makes a pricing page readable by buying agents: structured tiers, limits, and terms a machine can parse without guessing. Trigger with /machine-readable-pricing-page-planner, or in plain words such as use Machine Readable Pricing Page Planner for this. Help trigger: /machine-readable-pricing-page-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Machine Readable Pricing Page Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure: Search, Context, Permissions and Cost

Makes a pricing page readable by buying agents: structured tiers, limits, and terms a machine can parse without guessing.

## How to trigger this skill

**Command style**

- `/machine-readable-pricing-page-planner`
- `/machine-readable-pricing-page-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Machine Readable Pricing Page Planner for this"
- "Makes a pricing page readable by buying agents: structured tiers, limits, and terms a machine can parse without guessing."
- "Run /machine-readable-pricing-page-planner on my details"

**Help style** - hear what this skill does without running it:

- `/machine-readable-pricing-page-planner help`
- "What does /machine-readable-pricing-page-planner do?"
- "What does this skill do?"
- "Explain the Machine Readable Pricing Page Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current pricing tiers
2. limits and overage rules
3. trial and refund terms

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Express each tier as name, price, unit, and included limits.
2. State overages, seats, and billing period in plain fields.
3. Publish trial, cancellation, and refund terms as structured lines.
4. Remove marketing adjectives that hide a number.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MACHINE READABLE PRICING PAGE PLANNER RESULT
Structured tiers: <...>
Limits and overages: <...>
Terms fields: <...>
Removed vagueness: <...>
```

## Honesty rules

- Never publish a machine readable price that differs from what humans are charged.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: SaaS: starter 20 dollars monthly for 3 seats, growth 49 for 10, overage 8 per extra seat.

Output:

```
MACHINE READABLE PRICING PAGE PLANNER RESULT
Structured tiers: Two tiers expressed with price, period, and seat counts.
Limits and overages: Extra seat overage stated as a fixed unit price.
Terms fields: 14 day trial, cancel anytime, refunds within 30 days as fields.
Removed vagueness: Contact us for pricing removed from the growth tier.
```
