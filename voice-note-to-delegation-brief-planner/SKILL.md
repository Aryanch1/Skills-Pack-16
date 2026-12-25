---
name: Voice Note To Delegation Brief Planner
description: "Turns a rambling voice note transcript into a delegation brief with owner, deadline, done definition, and open questions. Trigger with /voice-note-to-delegation-brief-planner, or in plain words such as use Voice Note To Delegation Brief Planner for this. Help trigger: /voice-note-to-delegation-brief-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Voice Note To Delegation Brief Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Meetings, Email and Delegation

Turns a rambling voice note transcript into a delegation brief with owner, deadline, done definition, and open questions.

## How to trigger this skill

**Command style**

- `/voice-note-to-delegation-brief-planner`
- `/voice-note-to-delegation-brief-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Voice Note To Delegation Brief Planner for this"
- "Turns a rambling voice note transcript into a delegation brief with owner, deadline, done definition, and open questions."
- "Run /voice-note-to-delegation-brief-planner on my details"

**Help style** - hear what this skill does without running it:

- `/voice-note-to-delegation-brief-planner help`
- "What does /voice-note-to-delegation-brief-planner do?"
- "What does this skill do?"
- "Explain the Voice Note To Delegation Brief Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. voice note transcript
2. who the work goes to
3. deadline if known

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pull the actual ask out of the ramble and state it in one line.
2. Name the owner, deadline, and what finished looks like.
3. List decisions only the sender can make as open questions.
4. Cut background that does not change the work.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VOICE NOTE TO DELEGATION BRIEF PLANNER RESULT
The ask: <...>
Owner and deadline: <...>
Done definition: <...>
Open questions: <...>
```

## Honesty rules

- Never invent a deadline or owner the note did not name; mark them missing instead.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Transcript: ask Priya to redo the pricing slide before Thursday client call, numbers from finance sheet, not sure about discount line.

Output:

```
VOICE NOTE TO DELEGATION BRIEF PLANNER RESULT
The ask: Redo the pricing slide with finance sheet numbers.
Owner and deadline: Owner Priya; deadline before Thursday client call.
Done definition: Slide updated and sent back for a quick look.
Open questions: Discount line: include or leave out, sender must decide.
```
