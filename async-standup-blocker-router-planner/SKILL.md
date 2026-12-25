---
name: Async Standup Blocker Router Planner
description: "Routes async standup blockers to the one person who can unblock each, with context attached, instead of broadcasting to everyone. Trigger with /async-standup-blocker-router-planner, or in plain words such as use Async Standup Blocker Router Planner for this. Help trigger: /async-standup-blocker-router-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Async Standup Blocker Router Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Meetings, Email and Delegation

Routes async standup blockers to the one person who can unblock each, with context attached, instead of broadcasting to everyone.

## How to trigger this skill

**Command style**

- `/async-standup-blocker-router-planner`
- `/async-standup-blocker-router-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Async Standup Blocker Router Planner for this"
- "Routes async standup blockers to the one person who can unblock each, with context attached, instead of broadcasting to everyone."
- "Run /async-standup-blocker-router-planner on my details"

**Help style** - hear what this skill does without running it:

- `/async-standup-blocker-router-planner help`
- "What does /async-standup-blocker-router-planner do?"
- "What does this skill do?"
- "Explain the Async Standup Blocker Router Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. standup updates with blockers
2. team roles
3. urgency per blocker

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract each blocker in one line.
2. Match it to the person who owns that decision or access.
3. Attach the context they need so they can act in one read.
4. Set a response window by urgency and track aging blockers.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ASYNC STANDUP BLOCKER ROUTER PLANNER RESULT
Blocker list: <...>
Routed owners: <...>
Context packets: <...>
Response windows: <...>
```

## Honesty rules

- Never route a blocker to a whole channel and call it assigned.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Blockers: API key approval, design sign off, flaky test environment.

Output:

```
ASYNC STANDUP BLOCKER ROUTER PLANNER RESULT
Blocker list: Three blockers extracted from six updates.
Routed owners: Key approval to ops lead; design to product; tests to platform.
Context packets: Each packet includes link, impact, and decision needed.
Response windows: Key approval four hours; others one business day.
```
