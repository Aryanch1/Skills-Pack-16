---
name: Niche Service Booking Rules Planner
description: "Writes booking rules for a niche service: durations, buffers, deposits, and cancellation terms clients actually understand. Trigger with /niche-service-booking-rules-planner, or in plain words such as use Niche Service Booking Rules Planner for this. Help trigger: /niche-service-booking-rules-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Niche Service Booking Rules Planner

Author: Aryanmouli Cherupalli

Theme: Local First AI and SMB Micro SaaS

Writes booking rules for a niche service: durations, buffers, deposits, and cancellation terms clients actually understand.

## How to trigger this skill

**Command style**

- `/niche-service-booking-rules-planner`
- `/niche-service-booking-rules-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Niche Service Booking Rules Planner for this"
- "Writes booking rules for a niche service: durations, buffers, deposits, and cancellation terms clients actually understand."
- "Run /niche-service-booking-rules-planner on my details"

**Help style** - hear what this skill does without running it:

- `/niche-service-booking-rules-planner help`
- "What does /niche-service-booking-rules-planner do?"
- "What does this skill do?"
- "Explain the Niche Service Booking Rules Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. service types and durations
2. travel or setup time
3. owner deposit and cancellation policy

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set duration plus buffer per service, not one size fits all.
2. State deposit amount and when it is charged, owner set.
3. Write cancellation terms in plain sentences with examples.
4. Block bookings that violate rest or travel rules.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
NICHE SERVICE BOOKING RULES PLANNER RESULT
Durations and buffers: <...>
Deposit rule: <...>
Cancellation wording: <...>
Blocked bookings: <...>
```

## Honesty rules

- Booking rules must match what the business enforces; unenforced terms teach clients to ignore them.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Mobile dog grooming: three package sizes, drive time between homes.

Output:

```
NICHE SERVICE BOOKING RULES PLANNER RESULT
Durations and buffers: Small dog 60 minutes plus 20 travel; large dog 120 plus 30.
Deposit rule: Deposit charged at booking, amount set by owner.
Cancellation wording: Cancel before 48 hours free; later deposit kept, example given.
Blocked bookings: Bookings blocked when drive time makes arrival impossible.
```
