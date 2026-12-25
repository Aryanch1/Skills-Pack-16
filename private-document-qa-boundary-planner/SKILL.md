---
name: Private Document Qa Boundary Planner
description: "Sets boundaries for private document question answering: which folders the tool may read, cite, and never send outside. Trigger with /private-document-qa-boundary-planner, or in plain words such as use Private Document Qa Boundary Planner for this. Help trigger: /private-document-qa-boundary-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Private Document Qa Boundary Planner

Author: Aryanmouli Cherupalli

Theme: Local First AI and SMB Micro SaaS

Sets boundaries for private document question answering: which folders the tool may read, cite, and never send outside.

## How to trigger this skill

**Command style**

- `/private-document-qa-boundary-planner`
- `/private-document-qa-boundary-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Private Document Qa Boundary Planner for this"
- "Sets boundaries for private document question answering: which folders the tool may read, cite, and never send outside."
- "Run /private-document-qa-boundary-planner on my details"

**Help style** - hear what this skill does without running it:

- `/private-document-qa-boundary-planner help`
- "What does /private-document-qa-boundary-planner do?"
- "What does this skill do?"
- "Explain the Private Document Qa Boundary Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. document folders available
2. sensitive categories inside
3. who uses the tool

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Allowlist folders explicitly; everything else is invisible.
2. Require citations to document and page for every answer.
3. Block external sending of quoted sensitive passages.
4. Log questions asked for owner review.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PRIVATE DOCUMENT QA BOUNDARY PLANNER RESULT
Allowlisted folders: <...>
Citation rule: <...>
Sending blocks: <...>
Question log: <...>
```

## Honesty rules

- Private means the documents stay local; any cloud step must be named and approved.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Law office memos, client files, and public templates on one drive.

Output:

```
PRIVATE DOCUMENT QA BOUNDARY PLANNER RESULT
Allowlisted folders: Templates and memos allowlisted; client files excluded by default.
Citation rule: Answers cite document name and page.
Sending blocks: Copy out of client category passages blocked with a warning.
Question log: Question log reviewed weekly by the owner.
```
