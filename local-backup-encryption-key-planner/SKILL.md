---
name: Local Backup Encryption Key Planner
description: "Plans encrypted local backups for a small business: key custody, recovery test, and what happens if the key holder leaves. Trigger with /local-backup-encryption-key-planner, or in plain words such as use Local Backup Encryption Key Planner for this. Help trigger: /local-backup-encryption-key-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Local Backup Encryption Key Planner

Author: Aryanmouli Cherupalli

Theme: Local First AI and SMB Micro SaaS

Plans encrypted local backups for a small business: key custody, recovery test, and what happens if the key holder leaves.

## How to trigger this skill

**Command style**

- `/local-backup-encryption-key-planner`
- `/local-backup-encryption-key-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Local Backup Encryption Key Planner for this"
- "Plans encrypted local backups for a small business: key custody, recovery test, and what happens if the key holder leaves."
- "Run /local-backup-encryption-key-planner on my details"

**Help style** - hear what this skill does without running it:

- `/local-backup-encryption-key-planner help`
- "What does /local-backup-encryption-key-planner do?"
- "What does this skill do?"
- "Explain the Local Backup Encryption Key Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. data to back up
2. backup locations
3. people trusted with keys

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Encrypt backups before they leave the main device.
2. Store the key in two places, never with the backup itself.
3. Test recovery quarterly on a spare machine.
4. Write key handover steps for staff changes.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LOCAL BACKUP ENCRYPTION KEY PLANNER RESULT
Encryption step: <...>
Key custody: <...>
Recovery test: <...>
Handover steps: <...>
```

## Honesty rules

- An encrypted backup with a lost key is deleted data with extra steps; custody is the product.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Accounting office: client records backed up to external drive weekly.

Output:

```
LOCAL BACKUP ENCRYPTION KEY PLANNER RESULT
Encryption step: Backups encrypted on the office machine before copying.
Key custody: Key in password manager plus sealed envelope in the safe.
Recovery test: Quarterly restore test to a spare laptop, timed.
Handover steps: Handover checklist covers key rotation when staff leave.
```
