---
name: Field Estimate Photo Checklist Planner
description: "Builds a photo checklist for field estimates so quotes are accurate and disputes have evidence. Trigger with /field-estimate-photo-checklist-planner, or in plain words such as use Field Estimate Photo Checklist Planner for this. Help trigger: /field-estimate-photo-checklist-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Field Estimate Photo Checklist Planner

Author: Aryanmouli Cherupalli

Theme: Local First AI and SMB Micro SaaS

Builds a photo checklist for field estimates so quotes are accurate and disputes have evidence.

## How to trigger this skill

**Command style**

- `/field-estimate-photo-checklist-planner`
- `/field-estimate-photo-checklist-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Field Estimate Photo Checklist Planner for this"
- "Builds a photo checklist for field estimates so quotes are accurate and disputes have evidence."
- "Run /field-estimate-photo-checklist-planner on my details"

**Help style** - hear what this skill does without running it:

- `/field-estimate-photo-checklist-planner help`
- "What does /field-estimate-photo-checklist-planner do?"
- "What does this skill do?"
- "Explain the Field Estimate Photo Checklist Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. job type estimated
2. measurements needed
3. common dispute points

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List required photos: overview, damage close up, access, serial plates.
2. Pair each photo with the measurement it supports.
3. Timestamp and location stamp where the device allows.
4. Attach the set to the quote sent to the client.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FIELD ESTIMATE PHOTO CHECKLIST PLANNER RESULT
Required photos: <...>
Measurement pairs: <...>
Stamps: <...>
Quote attachment: <...>
```

## Honesty rules

- Photos of client property need consent; ask before photographing inside a home.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Bathroom remodel estimates; disputes over hidden water damage.

Output:

```
FIELD ESTIMATE PHOTO CHECKLIST PLANNER RESULT
Required photos: Photos: room overview, floor corners, under sink, access path.
Measurement pairs: Each photo paired with dimensions taken on site.
Stamps: Timestamp on; location only with client consent.
Quote attachment: Photo set attached to quote with exclusions noted.
```
