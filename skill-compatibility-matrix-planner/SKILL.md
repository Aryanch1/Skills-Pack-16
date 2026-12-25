---
name: Skill Compatibility Matrix Planner
description: "Builds a compatibility matrix for a skill: which agent tools, versions, and file setups it works with, tested not assumed. Trigger with /skill-compatibility-matrix-planner, or in plain words such as use Skill Compatibility Matrix Planner for this. Help trigger: /skill-compatibility-matrix-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Skill Compatibility Matrix Planner

Author: Aryanmouli Cherupalli

Theme: Skills Distribution and Marketplace Growth

Builds a compatibility matrix for a skill: which agent tools, versions, and file setups it works with, tested not assumed.

## How to trigger this skill

**Command style**

- `/skill-compatibility-matrix-planner`
- `/skill-compatibility-matrix-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Skill Compatibility Matrix Planner for this"
- "Builds a compatibility matrix for a skill: which agent tools, versions, and file setups it works with, tested not assumed."
- "Run /skill-compatibility-matrix-planner on my details"

**Help style** - hear what this skill does without running it:

- `/skill-compatibility-matrix-planner help`
- "What does /skill-compatibility-matrix-planner do?"
- "What does this skill do?"
- "Explain the Skill Compatibility Matrix Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. skill requirements
2. tools buyers use
3. versions actually tested

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List tools and versions with tested, untested, or broken status.
2. Note setup differences per tool in one line each.
3. Date every test so stale claims are visible.
4. Put the matrix where buyers see it before paying.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SKILL COMPATIBILITY MATRIX PLANNER RESULT
Matrix rows: <...>
Setup notes: <...>
Test dates: <...>
Placement: <...>
```

## Honesty rules

- Never mark a tool compatible because it probably works; tested means someone ran it.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Skill tested on two agent tools; third tool untested; one old version broken.

Output:

```
SKILL COMPATIBILITY MATRIX PLANNER RESULT
Matrix rows: Two tools tested working; third marked untested; old version marked broken.
Setup notes: Setup note: one tool needs the folder in a skills directory.
Test dates: Test dates shown beside each row.
Placement: Matrix placed above the buy button and in the readme.
```
