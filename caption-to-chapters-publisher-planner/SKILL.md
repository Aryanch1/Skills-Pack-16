---
name: Caption To Chapters Publisher Planner
description: "Turns a video transcript into chapters, a description outline, and pinned comment that help viewers and search alike. Trigger with /caption-to-chapters-publisher-planner, or in plain words such as use Caption To Chapters Publisher Planner for this. Help trigger: /caption-to-chapters-publisher-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Caption To Chapters Publisher Planner

Author: Aryanmouli Cherupalli

Theme: Creator Delivery and Publishing

Turns a video transcript into chapters, a description outline, and pinned comment that help viewers and search alike.

## How to trigger this skill

**Command style**

- `/caption-to-chapters-publisher-planner`
- `/caption-to-chapters-publisher-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Caption To Chapters Publisher Planner for this"
- "Turns a video transcript into chapters, a description outline, and pinned comment that help viewers and search alike."
- "Run /caption-to-chapters-publisher-planner on my details"

**Help style** - hear what this skill does without running it:

- `/caption-to-chapters-publisher-planner help`
- "What does /caption-to-chapters-publisher-planner do?"
- "What does this skill do?"
- "Explain the Caption To Chapters Publisher Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. transcript with timestamps
2. video title and goal
3. links to include

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split the transcript at real topic changes, not even intervals.
2. Name chapters with viewer words, not internal section names.
3. Write description opening with the payoff and chapter list.
4. Pin a comment asking the question the video raises.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CAPTION TO CHAPTERS PUBLISHER PLANNER RESULT
Chapter list: <...>
Chapter names: <...>
Description outline: <...>
Pinned comment: <...>
```

## Honesty rules

- Chapter timestamps must match the actual video; wrong chapters anger viewers fast.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 18 minute tutorial transcript with four topic shifts and a product link.

Output:

```
CAPTION TO CHAPTERS PUBLISHER PLANNER RESULT
Chapter list: Five chapters at true topic changes.
Chapter names: Names use task words viewers search for.
Description outline: Description leads with result, then chapters, then link.
Pinned comment: Pinned comment asks which step viewers got stuck on.
```
