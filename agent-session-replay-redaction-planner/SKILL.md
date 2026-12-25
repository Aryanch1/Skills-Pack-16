---
name: Agent Session Replay Redaction Planner
description: "Plans session replay for debugging agents with personal data redacted before storage, so failures can be studied safely. Trigger with /agent-session-replay-redaction-planner, or in plain words such as use Agent Session Replay Redaction Planner for this. Help trigger: /agent-session-replay-redaction-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Session Replay Redaction Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure: Search, Context, Permissions and Cost

Plans session replay for debugging agents with personal data redacted before storage, so failures can be studied safely.

## How to trigger this skill

**Command style**

- `/agent-session-replay-redaction-planner`
- `/agent-session-replay-redaction-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Session Replay Redaction Planner for this"
- "Plans session replay for debugging agents with personal data redacted before storage, so failures can be studied safely."
- "Run /agent-session-replay-redaction-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-session-replay-redaction-planner help`
- "What does /agent-session-replay-redaction-planner do?"
- "What does this skill do?"
- "Explain the Agent Session Replay Redaction Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. what sessions record
2. personal data likely inside
3. who may view replays

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Record steps, tool calls, and decisions, not raw user content by default.
2. Redact names, emails, and secrets at capture time.
3. Limit replay access to named debuggers with an audit log.
4. Set replay retention short, such as 30 days.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SESSION REPLAY REDACTION PLANNER RESULT
Capture scope: <...>
Redaction at capture: <...>
Access list: <...>
Retention: <...>
```

## Honesty rules

- Debugging convenience never justifies storing unredacted customer data.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Support agent sessions include customer emails and order details.

Output:

```
AGENT SESSION REPLAY REDACTION PLANNER RESULT
Capture scope: Capture tool calls and decisions; message bodies stored only as summaries.
Redaction at capture: Emails and order numbers masked before writing to storage.
Access list: Two named engineers may view; views logged.
Retention: Replays deleted after 30 days automatically.
```
