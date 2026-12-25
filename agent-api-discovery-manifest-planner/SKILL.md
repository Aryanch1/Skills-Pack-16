---
name: Agent Api Discovery Manifest Planner
description: "Writes an agent discovery manifest for a product API: capabilities, auth method, rate limits, and safe first calls. Trigger with /agent-api-discovery-manifest-planner, or in plain words such as use Agent Api Discovery Manifest Planner for this. Help trigger: /agent-api-discovery-manifest-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Api Discovery Manifest Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure: Search, Context, Permissions and Cost

Writes an agent discovery manifest for a product API: capabilities, auth method, rate limits, and safe first calls.

## How to trigger this skill

**Command style**

- `/agent-api-discovery-manifest-planner`
- `/agent-api-discovery-manifest-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Api Discovery Manifest Planner for this"
- "Writes an agent discovery manifest for a product API: capabilities, auth method, rate limits, and safe first calls."
- "Run /agent-api-discovery-manifest-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-api-discovery-manifest-planner help`
- "What does /agent-api-discovery-manifest-planner do?"
- "What does this skill do?"
- "Explain the Agent Api Discovery Manifest Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. API capabilities
2. auth method
3. rate limits and pricing

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List capabilities as verb plus object an agent can match to tasks.
2. State auth type and how an agent obtains credentials.
3. Publish rate limits, costs, and error meanings upfront.
4. Give one safe read only first call as the entry point.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT API DISCOVERY MANIFEST PLANNER RESULT
Capability list: <...>
Auth method: <...>
Limits and costs: <...>
Safe first call: <...>
```

## Honesty rules

- Never advertise a capability the API cannot actually perform today.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Inventory API with stock lookup, order creation, API key auth, 100 calls a minute.

Output:

```
AGENT API DISCOVERY MANIFEST PLANNER RESULT
Capability list: Capabilities: check stock, reserve item, create order, track shipment.
Auth method: API key auth; keys issued from the dashboard by the account owner.
Limits and costs: 100 calls a minute; errors documented with retry guidance.
Safe first call: First call: stock lookup for a sample SKU, read only.
```
