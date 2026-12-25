---
name: Tool Permission Expiry Planner
description: "Sets expiry and review dates on every tool permission an agent holds so access does not outlive the job it was granted for. Trigger with /tool-permission-expiry-planner, or in plain words such as use Tool Permission Expiry Planner for this. Help trigger: /tool-permission-expiry-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Tool Permission Expiry Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure: Search, Context, Permissions and Cost

Sets expiry and review dates on every tool permission an agent holds so access does not outlive the job it was granted for.

## How to trigger this skill

**Command style**

- `/tool-permission-expiry-planner`
- `/tool-permission-expiry-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Tool Permission Expiry Planner for this"
- "Sets expiry and review dates on every tool permission an agent holds so access does not outlive the job it was granted for."
- "Run /tool-permission-expiry-planner on my details"

**Help style** - hear what this skill does without running it:

- `/tool-permission-expiry-planner help`
- "What does /tool-permission-expiry-planner do?"
- "What does this skill do?"
- "Explain the Tool Permission Expiry Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tools the agent can use
2. why each was granted
3. review cadence owner accepts

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List each permission with its original reason.
2. Set an expiry or review date per permission by risk.
3. Auto flag permissions unused for 30 days.
4. Require a named human to renew high risk access.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
TOOL PERMISSION EXPIRY PLANNER RESULT
Permission register: <...>
Expiry dates: <...>
Unused flags: <...>
Renewal owners: <...>
```

## Honesty rules

- Expired access must actually stop working; a review date nobody enforces is decoration.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent holds email send, calendar write, and database read from a finished project.

Output:

```
TOOL PERMISSION EXPIRY PLANNER RESULT
Permission register: Three permissions registered with original project reason.
Expiry dates: Database read expires at project end; email reviewed monthly.
Unused flags: Calendar write unused 45 days, flagged for removal.
Renewal owners: Ops lead renews email send access by name.
```
