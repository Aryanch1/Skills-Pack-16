---
name: Skill Pricing Input Worksheet Planner
description: "Collects the inputs an owner needs to price a skill: buyer value, alternatives, costs, and proof, without setting the price. Trigger with /skill-pricing-input-worksheet-planner, or in plain words such as use Skill Pricing Input Worksheet Planner for this. Help trigger: /skill-pricing-input-worksheet-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Skill Pricing Input Worksheet Planner

Author: Aryanmouli Cherupalli

Theme: Skills Distribution and Marketplace Growth

Collects the inputs an owner needs to price a skill: buyer value, alternatives, costs, and proof, without setting the price.

## How to trigger this skill

**Command style**

- `/skill-pricing-input-worksheet-planner`
- `/skill-pricing-input-worksheet-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Skill Pricing Input Worksheet Planner for this"
- "Collects the inputs an owner needs to price a skill: buyer value, alternatives, costs, and proof, without setting the price."
- "Run /skill-pricing-input-worksheet-planner on my details"

**Help style** - hear what this skill does without running it:

- `/skill-pricing-input-worksheet-planner help`
- "What does /skill-pricing-input-worksheet-planner do?"
- "What does this skill do?"
- "Explain the Skill Pricing Input Worksheet Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. skill job and buyer
2. alternatives buyers use today
3. owner costs and proof available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. State the buyer outcome and what it replaces.
2. List alternative costs: tools, freelancers, doing nothing.
3. Record owner costs: build time, support load, fees.
4. Summarize proof strength and hand the decision to the owner.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SKILL PRICING INPUT WORKSHEET PLANNER RESULT
Value statement: <...>
Alternative costs: <...>
Owner costs: <...>
Decision handoff: <...>
```

## Honesty rules

- This worksheet never sets or recommends a final price; pricing is the owner decision alone.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Invoice chasing skill; buyers currently spend two hours weekly chasing payments.

Output:

```
SKILL PRICING INPUT WORKSHEET PLANNER RESULT
Value statement: Outcome: polite chases sent without owner time.
Alternative costs: Alternatives: manual chasing, accounting add on, late payment losses.
Owner costs: Costs: build weekend, support about an hour weekly, marketplace fees.
Decision handoff: Inputs handed to owner; no price set by this worksheet.
```
