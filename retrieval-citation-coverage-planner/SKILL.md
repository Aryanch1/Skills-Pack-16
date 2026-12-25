---
name: Retrieval Citation Coverage Planner
description: "Measures what share of an agent answers carry checkable citations and plans fixes for the uncited remainder. Trigger with /retrieval-citation-coverage-planner, or in plain words such as use Retrieval Citation Coverage Planner for this. Help trigger: /retrieval-citation-coverage-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Retrieval Citation Coverage Planner

Author: Aryanmouli Cherupalli

Theme: Agent Infrastructure: Search, Context, Permissions and Cost

Measures what share of an agent answers carry checkable citations and plans fixes for the uncited remainder.

## How to trigger this skill

**Command style**

- `/retrieval-citation-coverage-planner`
- `/retrieval-citation-coverage-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Retrieval Citation Coverage Planner for this"
- "Measures what share of an agent answers carry checkable citations and plans fixes for the uncited remainder."
- "Run /retrieval-citation-coverage-planner on my details"

**Help style** - hear what this skill does without running it:

- `/retrieval-citation-coverage-planner help`
- "What does /retrieval-citation-coverage-planner do?"
- "What does this skill do?"
- "Explain the Retrieval Citation Coverage Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. sample of agent answers
2. sources available
3. answers that must cite

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score the sample: cited, partially cited, uncited.
2. Group uncited answers by topic to find source gaps.
3. Add or fix sources for the biggest gap first.
4. Set a coverage target and remeasure on new samples.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RETRIEVAL CITATION COVERAGE PLANNER RESULT
Coverage score: <...>
Gap topics: <...>
Source fixes: <...>
Target and remeasure: <...>
```

## Honesty rules

- Citations must support the claim beside them; decorative links count as uncited.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sample of 50 support answers; 31 fully cited, 9 partial, 10 uncited, mostly refund topics.

Output:

```
RETRIEVAL CITATION COVERAGE PLANNER RESULT
Coverage score: Coverage 62 percent full, 18 percent partial, 20 percent uncited.
Gap topics: Refund and warranty topics hold most uncited answers.
Source fixes: Publish refund policy pages in retrievable form first.
Target and remeasure: Target 90 percent full coverage, remeasure in two weeks.
```
