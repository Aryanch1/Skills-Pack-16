---
name: Small Team Access Handover Planner
description: "Hands over account access when a team member leaves: inventory, transfer ownership, rotate shared secrets, and confirm removal. Trigger with /small-team-access-handover-planner, or in plain words such as use Small Team Access Handover Planner for this. Help trigger: /small-team-access-handover-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Small Team Access Handover Planner

Author: Aryanmouli Cherupalli

Theme: Local First AI and SMB Micro SaaS

Hands over account access when a team member leaves: inventory, transfer ownership, rotate shared secrets, and confirm removal.

## How to trigger this skill

**Command style**

- `/small-team-access-handover-planner`
- `/small-team-access-handover-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Small Team Access Handover Planner for this"
- "Hands over account access when a team member leaves: inventory, transfer ownership, rotate shared secrets, and confirm removal."
- "Run /small-team-access-handover-planner on my details"

**Help style** - hear what this skill does without running it:

- `/small-team-access-handover-planner help`
- "What does /small-team-access-handover-planner do?"
- "What does this skill do?"
- "Explain the Small Team Access Handover Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. accounts the person used
2. shared secrets known
3. replacement owner per account

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Inventory every account and shared secret the person touched.
2. Transfer ownership before the last day, not after.
3. Rotate shared passwords and revoke sessions.
4. Confirm removal with a checklist signed by the owner.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SMALL TEAM ACCESS HANDOVER PLANNER RESULT
Access inventory: <...>
Ownership transfers: <...>
Secret rotation: <...>
Removal confirmation: <...>
```

## Honesty rules

- Never keep a departed member access active for convenience; convenience is the breach.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Marketing coordinator leaving; holds social logins, ad account, and shared drive.

Output:

```
SMALL TEAM ACCESS HANDOVER PLANNER RESULT
Access inventory: Inventory: three social accounts, ad account, drive folders.
Ownership transfers: Ownership transferred to owner account before final day.
Secret rotation: Shared passwords rotated; sessions revoked on all devices.
Removal confirmation: Checklist signed; ex member confirmed removed everywhere.
```
