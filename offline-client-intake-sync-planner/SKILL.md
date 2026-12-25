---
name: Offline Client Intake Sync Planner
description: "Designs offline client intake for field work: capture without signal, sync later, and resolve conflicts without losing records. Trigger with /offline-client-intake-sync-planner, or in plain words such as use Offline Client Intake Sync Planner for this. Help trigger: /offline-client-intake-sync-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Offline Client Intake Sync Planner

Author: Aryanmouli Cherupalli

Theme: Local First AI and SMB Micro SaaS

Designs offline client intake for field work: capture without signal, sync later, and resolve conflicts without losing records.

## How to trigger this skill

**Command style**

- `/offline-client-intake-sync-planner`
- `/offline-client-intake-sync-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Offline Client Intake Sync Planner for this"
- "Designs offline client intake for field work: capture without signal, sync later, and resolve conflicts without losing records."
- "Run /offline-client-intake-sync-planner on my details"

**Help style** - hear what this skill does without running it:

- `/offline-client-intake-sync-planner help`
- "What does /offline-client-intake-sync-planner do?"
- "What does this skill do?"
- "Explain the Offline Client Intake Sync Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. intake fields needed
2. devices and signal conditions
3. system records sync into

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Capture the full intake on device with local validation.
2. Queue records with timestamps and device id.
3. Sync in order when signal returns; confirm receipt per record.
4. Flag conflicts for human review instead of overwriting.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
OFFLINE CLIENT INTAKE SYNC PLANNER RESULT
Offline capture: <...>
Sync queue: <...>
Receipt confirmation: <...>
Conflict handling: <...>
```

## Honesty rules

- Offline records are client data; device lock and encryption are not optional extras.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Home care intake visits in rural areas with poor signal; tablet per nurse.

Output:

```
OFFLINE CLIENT INTAKE SYNC PLANNER RESULT
Offline capture: Intake form validates required fields offline on the tablet.
Sync queue: Records queue with time and nurse id attached.
Receipt confirmation: Sync confirms each record; failures stay queued with reason.
Conflict handling: Duplicate client records flagged for office review.
```
