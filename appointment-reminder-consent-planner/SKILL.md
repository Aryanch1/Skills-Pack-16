---
name: Appointment Reminder Consent Planner
description: "Sets appointment reminder consent and wording: opt in at booking, channel choice, and an easy stop that actually stops. Trigger with /appointment-reminder-consent-planner, or in plain words such as use Appointment Reminder Consent Planner for this. Help trigger: /appointment-reminder-consent-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Appointment Reminder Consent Planner

Author: Aryanmouli Cherupalli

Theme: Local First AI and SMB Micro SaaS

Sets appointment reminder consent and wording: opt in at booking, channel choice, and an easy stop that actually stops.

## How to trigger this skill

**Command style**

- `/appointment-reminder-consent-planner`
- `/appointment-reminder-consent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Appointment Reminder Consent Planner for this"
- "Sets appointment reminder consent and wording: opt in at booking, channel choice, and an easy stop that actually stops."
- "Run /appointment-reminder-consent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/appointment-reminder-consent-planner help`
- "What does /appointment-reminder-consent-planner do?"
- "What does this skill do?"
- "Explain the Appointment Reminder Consent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. booking channels
2. reminder channels available
3. no show rate concern

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Ask consent at booking with channel choice stated.
2. Send reminders at times that help, such as day before and morning of.
3. Include reschedule link in every reminder.
4. Honor stop requests immediately across all channels.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
APPOINTMENT REMINDER CONSENT PLANNER RESULT
Consent ask: <...>
Reminder timing: <...>
Reschedule path: <...>
Stop handling: <...>
```

## Honesty rules

- Reminders without consent are spam, however helpful the intent.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Clinic bookings by phone and web; text and email reminders available.

Output:

```
APPOINTMENT REMINDER CONSENT PLANNER RESULT
Consent ask: Consent asked at booking; client picks text, email, or both.
Reminder timing: Reminders day before at 4 PM and morning of visit.
Reschedule path: Each reminder carries a reschedule link.
Stop handling: Stop by reply ends texts at once; email preference updated same day.
```
