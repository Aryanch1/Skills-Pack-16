---
name: Meeting Decision Reversal Log Planner
description: "Records when a meeting reverses an earlier decision, why, and who must be told, so teams stop relitigating settled calls. Trigger with /meeting-decision-reversal-log-planner, or in plain words such as use Meeting Decision Reversal Log Planner for this. Help trigger: /meeting-decision-reversal-log-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Meeting Decision Reversal Log Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Meetings, Email and Delegation

Records when a meeting reverses an earlier decision, why, and who must be told, so teams stop relitigating settled calls.

## How to trigger this skill

**Command style**

- `/meeting-decision-reversal-log-planner`
- `/meeting-decision-reversal-log-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Meeting Decision Reversal Log Planner for this"
- "Records when a meeting reverses an earlier decision, why, and who must be told, so teams stop relitigating settled calls."
- "Run /meeting-decision-reversal-log-planner on my details"

**Help style** - hear what this skill does without running it:

- `/meeting-decision-reversal-log-planner help`
- "What does /meeting-decision-reversal-log-planner do?"
- "What does this skill do?"
- "Explain the Meeting Decision Reversal Log Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. earlier decision and date
2. new decision and reason
3. people affected

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. State the old decision and the new one side by side.
2. Record the evidence or event that changed the call.
3. List who acted on the old decision and needs rework.
4. Name the date after which the topic is closed again.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MEETING DECISION REVERSAL LOG PLANNER RESULT
Old versus new: <...>
Reason for change: <...>
Rework list: <...>
Closure date: <...>
```

## Honesty rules

- A reversal without a stated reason reads as politics; always capture the trigger.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Old: launch in March. New: launch in May because payment provider review slipped six weeks.

Output:

```
MEETING DECISION REVERSAL LOG PLANNER RESULT
Old versus new: March launch replaced by May launch.
Reason for change: Trigger: payment provider review slipped six weeks.
Rework list: Marketing dates and hiring start need rework.
Closure date: Topic closed unless provider slips again.
```
