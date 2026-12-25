---
name: Skill Support Faq From Tickets Planner
description: "Turns repeated support tickets into a buyer FAQ that answers the top questions before they become tickets. Trigger with /skill-support-faq-from-tickets-planner, or in plain words such as use Skill Support Faq From Tickets Planner for this. Help trigger: /skill-support-faq-from-tickets-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Skill Support Faq From Tickets Planner

Author: Aryanmouli Cherupalli

Theme: Skills Distribution and Marketplace Growth

Turns repeated support tickets into a buyer FAQ that answers the top questions before they become tickets.

## How to trigger this skill

**Command style**

- `/skill-support-faq-from-tickets-planner`
- `/skill-support-faq-from-tickets-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Skill Support Faq From Tickets Planner for this"
- "Turns repeated support tickets into a buyer FAQ that answers the top questions before they become tickets."
- "Run /skill-support-faq-from-tickets-planner on my details"

**Help style** - hear what this skill does without running it:

- `/skill-support-faq-from-tickets-planner help`
- "What does /skill-support-faq-from-tickets-planner do?"
- "What does this skill do?"
- "Explain the Skill Support Faq From Tickets Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. support tickets or messages
2. skill setup steps
3. questions with no good answer yet

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Cluster tickets by question and count repeats.
2. Answer top questions in buyer words with exact steps.
3. Link each answer to the help command topic.
4. Escalate unanswerable clusters into the next skill update.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SKILL SUPPORT FAQ FROM TICKETS PLANNER RESULT
Question clusters: <...>
FAQ answers: <...>
Help links: <...>
Update escalations: <...>
```

## Honesty rules

- FAQ answers must match current skill behavior; stale answers create more tickets.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 40 tickets; half ask where to install, a quarter ask about triggers.

Output:

```
SKILL SUPPORT FAQ FROM TICKETS PLANNER RESULT
Question clusters: Install location 20 tickets; trigger wording 10; refunds 5; other 5.
FAQ answers: Install answer shows folder path per tool with screenshots described.
Help links: Each answer ends with the matching help command.
Update escalations: Refund cluster escalated to clearer listing copy.
```
