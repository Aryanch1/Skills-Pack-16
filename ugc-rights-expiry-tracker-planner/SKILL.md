---
name: Ugc Rights Expiry Tracker Planner
description: "Tracks user generated content rights: who granted what, where it may run, and when permission expires. Trigger with /ugc-rights-expiry-tracker-planner, or in plain words such as use Ugc Rights Expiry Tracker Planner for this. Help trigger: /ugc-rights-expiry-tracker-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Ugc Rights Expiry Tracker Planner

Author: Aryanmouli Cherupalli

Theme: Creator Delivery and Publishing

Tracks user generated content rights: who granted what, where it may run, and when permission expires.

## How to trigger this skill

**Command style**

- `/ugc-rights-expiry-tracker-planner`
- `/ugc-rights-expiry-tracker-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Ugc Rights Expiry Tracker Planner for this"
- "Tracks user generated content rights: who granted what, where it may run, and when permission expires."
- "Run /ugc-rights-expiry-tracker-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ugc-rights-expiry-tracker-planner help`
- "What does /ugc-rights-expiry-tracker-planner do?"
- "What does this skill do?"
- "Explain the Ugc Rights Expiry Tracker Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. UGC assets in use
2. permission terms per creator
3. campaigns running them

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Register each asset with creator, grant scope, and expiry.
2. Flag assets expiring within 30 days of a live campaign.
3. Renew or replace before expiry, never after.
4. Keep proof of permission with the asset record.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
UGC RIGHTS EXPIRY TRACKER PLANNER RESULT
Asset register: <...>
Expiry flags: <...>
Renew or replace: <...>
Proof storage: <...>
```

## Honesty rules

- Using UGC beyond its granted scope or date is infringement, even if the creator once said yes.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 12 customer videos in ads; grants range 90 days to one year.

Output:

```
UGC RIGHTS EXPIRY TRACKER PLANNER RESULT
Asset register: 12 assets registered with scope and expiry dates.
Expiry flags: Two expire during next month campaign, flagged now.
Renew or replace: Renewal asks sent; replacements shortlisted.
Proof storage: Permission screenshots stored with each record.
```
