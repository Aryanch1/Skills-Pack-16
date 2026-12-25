---
name: Creator Content Approval Queue Planner
description: "Builds an approval queue for a creator team: who approves what, turnaround times, and what ships without approval. Trigger with /creator-content-approval-queue-planner, or in plain words such as use Creator Content Approval Queue Planner for this. Help trigger: /creator-content-approval-queue-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Creator Content Approval Queue Planner

Author: Aryanmouli Cherupalli

Theme: Creator Delivery and Publishing

Builds an approval queue for a creator team: who approves what, turnaround times, and what ships without approval.

## How to trigger this skill

**Command style**

- `/creator-content-approval-queue-planner`
- `/creator-content-approval-queue-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator Content Approval Queue Planner for this"
- "Builds an approval queue for a creator team: who approves what, turnaround times, and what ships without approval."
- "Run /creator-content-approval-queue-planner on my details"

**Help style** - hear what this skill does without running it:

- `/creator-content-approval-queue-planner help`
- "What does /creator-content-approval-queue-planner do?"
- "What does this skill do?"
- "Explain the Creator Content Approval Queue Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. content types produced weekly
2. team members and roles
3. brand risk areas

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort content into auto ship, editor approve, creator approve.
2. Set turnaround per queue so approvals do not stall posting.
3. Attach checklist per type: claims, disclosure, captions.
4. Escalate stale approvals after the turnaround passes.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR CONTENT APPROVAL QUEUE PLANNER RESULT
Queue tiers: <...>
Turnaround times: <...>
Checklists: <...>
Stale escalation: <...>
```

## Honesty rules

- Approval queues exist to catch risk, not to let one person bottleneck everything.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Daily shorts, weekly sponsor post, community replies; editor plus creator.

Output:

```
CREATOR CONTENT APPROVAL QUEUE PLANNER RESULT
Queue tiers: Replies auto ship; shorts editor approve; sponsor creator approve.
Turnaround times: Shorts four hours; sponsor one business day.
Checklists: Checklist covers claims, disclosure, captions, links.
Stale escalation: Stale items ping creator with ship or hold choice.
```
