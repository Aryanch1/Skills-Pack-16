---
name: Skills Help 16
description: "Lists all 51 commands in Skills Pack 16 (50 real work skills plus this help skill) in one place in the chat. Trigger with /skills-help-16, or in plain words such as show me all the Skills Pack 16 commands. Help trigger: /skills-help-16 help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Skills Help 16

Author: Aryanmouli Cherupalli

Theme: Help

Lists all 51 commands in Skills Pack 16 (50 real work skills plus this help skill) in one place in the chat.

## How to trigger this skill

**Command style**

- `/skills-help-16`

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Skills Help 16 for this"
- "Show me all the Skills Pack 16 commands"
- "What skills are in Skills Pack 16?"

**Help style** - hear what this skill does without running it:

- `/skills-help-16 help`
- "What does /skills-help-16 do?"
- "What does this skill do?"
- "Explain the Skills Help 16 skill"

When help is asked, describe this skill in three to five plain lines and stop. Do not run the workflow.

## What you give it

1. Nothing required. Optionally, a theme or goal, and the help skill points to the best matching commands first.

## Workflow

1. List all 51 commands grouped by theme, exactly as in the command list below.
2. If the user named a goal, highlight the three best matching commands first, then show the full list.
3. Remind the user every skill also answers to `/<command> help`.
4. Never invent commands that are not in the list below.

## Output format

Produce exactly this structure: the five theme groups with their ten commands each, then the Help entry, 51 commands total.

## Command list (51 commands)

### Agent Work Partners: Meetings, Email and Delegation

- `/voice-note-to-delegation-brief-planner` - **Voice Note To Delegation Brief Planner**: Turns a rambling voice note transcript into a delegation brief with owner, deadline, done definition, and open questions.
- `/inbox-promise-tracker-planner` - **Inbox Promise Tracker Planner**: Extracts every promise made in an email thread, who owes it, and the date it comes due, so nothing said in mail quietly expires.
- `/meeting-decision-reversal-log-planner` - **Meeting Decision Reversal Log Planner**: Records when a meeting reverses an earlier decision, why, and who must be told, so teams stop relitigating settled calls.
- `/weekly-commitment-renegotiation-planner` - **Weekly Commitment Renegotiation Planner**: Reviews a week of commitments against real capacity and renegotiates the overflow early instead of missing silently.
- `/delegation-acceptance-check-planner` - **Delegation Acceptance Check Planner**: Checks a delegated task was actually accepted: owner confirmed, first step named, deadline agreed, and check in set.
- `/async-standup-blocker-router-planner` - **Async Standup Blocker Router Planner**: Routes async standup blockers to the one person who can unblock each, with context attached, instead of broadcasting to everyone.
- `/client-call-prep-dossier-planner` - **Client Call Prep Dossier Planner**: Builds a one page prep dossier before a client call: history, open promises, likely objections, and the one outcome wanted.
- `/notes-to-calendar-holds-planner` - **Notes To Calendar Holds Planner**: Turns scattered notes into tentative calendar holds for deadlines, follow ups, and prep time before the week fills up.
- `/polite-chase-sequence-planner` - **Polite Chase Sequence Planner**: Writes a three step polite chase sequence for an unanswered request that gets replies without burning the relationship.
- `/shift-handover-open-loops-planner` - **Shift Handover Open Loops Planner**: Writes a shift handover that lists open loops, risks in the next hours, and exactly what the next person should watch first.

### Agent Infrastructure: Search, Context, Permissions and Cost

- `/machine-readable-pricing-page-planner` - **Machine Readable Pricing Page Planner**: Makes a pricing page readable by buying agents: structured tiers, limits, and terms a machine can parse without guessing.
- `/agent-api-discovery-manifest-planner` - **Agent Api Discovery Manifest Planner**: Writes an agent discovery manifest for a product API: capabilities, auth method, rate limits, and safe first calls.
- `/agent-checkout-readiness-planner` - **Agent Checkout Readiness Planner**: Checks whether an agent can complete checkout on a store: structured cart, clear totals, guest path, and confirmation data.
- `/tool-permission-expiry-planner` - **Tool Permission Expiry Planner**: Sets expiry and review dates on every tool permission an agent holds so access does not outlive the job it was granted for.
- `/context-freshness-sla-planner` - **Context Freshness Sla Planner**: Defines how fresh each context source for an agent must be, and what the agent does when a source goes stale.
- `/retrieval-citation-coverage-planner` - **Retrieval Citation Coverage Planner**: Measures what share of an agent answers carry checkable citations and plans fixes for the uncited remainder.
- `/model-gateway-fallback-matrix-planner` - **Model Gateway Fallback Matrix Planner**: Builds a fallback matrix for a model gateway: which model takes over per task when the primary fails, slows, or spikes in price.
- `/agent-session-replay-redaction-planner` - **Agent Session Replay Redaction Planner**: Plans session replay for debugging agents with personal data redacted before storage, so failures can be studied safely.
- `/eval-golden-set-refresh-planner` - **Eval Golden Set Refresh Planner**: Refreshes an eval golden set so it tracks real current tasks instead of last quarter easy cases.
- `/per-seat-agent-usage-cap-planner` - **Per Seat Agent Usage Cap Planner**: Sets per seat agent usage caps for a team so heavy users get coaching or bigger plans before one seat eats the budget.

### Creator Delivery and Publishing

- `/first-three-seconds-retention-planner` - **First Three Seconds Retention Planner**: Plans the first three seconds of a short video: visual hook, spoken line, and on screen text that earn the next ten seconds.
- `/caption-to-chapters-publisher-planner` - **Caption To Chapters Publisher Planner**: Turns a video transcript into chapters, a description outline, and pinned comment that help viewers and search alike.
- `/sponsored-content-approval-delivery-planner` - **Sponsored Content Approval Delivery Planner**: Runs sponsored content from brief to delivery: approval points, disclosure placement, and file handover without last minute chaos.
- `/comment-question-to-live-agenda-planner` - **Comment Question To Live Agenda Planner**: Turns repeated comment questions into a live session agenda ordered by demand, with answers prepared for the top five.
- `/crosspost-format-adapter-planner` - **Crosspost Format Adapter Planner**: Adapts one piece of content to each platform format: aspect, caption length, hook placement, and link rules per channel.
- `/creator-content-approval-queue-planner` - **Creator Content Approval Queue Planner**: Builds an approval queue for a creator team: who approves what, turnaround times, and what ships without approval.
- `/thumbnail-promise-audit-planner` - **Thumbnail Promise Audit Planner**: Audits thumbnails against the video they sell so the promise on the cover is visibly paid off inside.
- `/newsletter-to-short-video-planner` - **Newsletter To Short Video Planner**: Turns a newsletter issue into three short videos, each carrying one idea, without reading the email aloud.
- `/podcast-clip-delivery-checklist-planner` - **Podcast Clip Delivery Checklist Planner**: Delivers podcast clips ready to post: captions burned or sidecar, loudness matched, guest approval, and file naming.
- `/ugc-rights-expiry-tracker-planner` - **Ugc Rights Expiry Tracker Planner**: Tracks user generated content rights: who granted what, where it may run, and when permission expires.

### Skills Distribution and Marketplace Growth

- `/skill-demo-video-storyboard-planner` - **Skill Demo Video Storyboard Planner**: Storyboards a 60 second demo video for a skill: problem, command, result, and honest limit, shot by shot.
- `/skill-compatibility-matrix-planner` - **Skill Compatibility Matrix Planner**: Builds a compatibility matrix for a skill: which agent tools, versions, and file setups it works with, tested not assumed.
- `/skill-version-rollback-guide-planner` - **Skill Version Rollback Guide Planner**: Writes a rollback guide for a skill update so buyers can return to the prior version safely if the new one breaks their flow.
- `/skill-support-faq-from-tickets-planner` - **Skill Support Faq From Tickets Planner**: Turns repeated support tickets into a buyer FAQ that answers the top questions before they become tickets.
- `/skill-bundle-cross-sell-map-planner` - **Skill Bundle Cross Sell Map Planner**: Maps which skills in a bundle naturally lead buyers to the next pack, based on job sequence rather than pushy upsells.
- `/skill-beta-tester-recruitment-planner` - **Skill Beta Tester Recruitment Planner**: Recruits beta testers for a new skill pack who match real buyers and will report failures, not just praise.
- `/skill-pricing-input-worksheet-planner` - **Skill Pricing Input Worksheet Planner**: Collects the inputs an owner needs to price a skill: buyer value, alternatives, costs, and proof, without setting the price.
- `/skill-trust-badge-evidence-planner` - **Skill Trust Badge Evidence Planner**: Plans trust badges for a skill listing backed by checkable evidence: trial counts, update history, and support response.
- `/skill-creator-collab-bundle-planner` - **Skill Creator Collab Bundle Planner**: Plans a collaboration bundle between two skill creators: split of work, revenue terms owner sets, and buyer support ownership.
- `/skill-refund-reason-fix-planner` - **Skill Refund Reason Fix Planner**: Turns refund reasons into fixes: listing clarity, trigger conflicts, or setup help, ranked by refund count.

### Local First AI and SMB Micro SaaS

- `/offline-client-intake-sync-planner` - **Offline Client Intake Sync Planner**: Designs offline client intake for field work: capture without signal, sync later, and resolve conflicts without losing records.
- `/private-document-qa-boundary-planner` - **Private Document Qa Boundary Planner**: Sets boundaries for private document question answering: which folders the tool may read, cite, and never send outside.
- `/niche-service-booking-rules-planner` - **Niche Service Booking Rules Planner**: Writes booking rules for a niche service: durations, buffers, deposits, and cancellation terms clients actually understand.
- `/field-estimate-photo-checklist-planner` - **Field Estimate Photo Checklist Planner**: Builds a photo checklist for field estimates so quotes are accurate and disputes have evidence.
- `/van-stock-replenishment-planner` - **Van Stock Replenishment Planner**: Plans van stock for field crews: minimum levels per part, restock triggers, and a Friday count that takes ten minutes.
- `/appointment-reminder-consent-planner` - **Appointment Reminder Consent Planner**: Sets appointment reminder consent and wording: opt in at booking, channel choice, and an easy stop that actually stops.
- `/local-backup-encryption-key-planner` - **Local Backup Encryption Key Planner**: Plans encrypted local backups for a small business: key custody, recovery test, and what happens if the key holder leaves.
- `/small-team-access-handover-planner` - **Small Team Access Handover Planner**: Hands over account access when a team member leaves: inventory, transfer ownership, rotate shared secrets, and confirm removal.
- `/micro-saas-onboarding-activation-planner` - **Micro Saas Onboarding Activation Planner**: Designs onboarding for a micro SaaS so new users reach the first real result in one session, measured by activation not signups.
- `/service-menu-margin-mapper-planner` - **Service Menu Margin Mapper Planner**: Maps a service menu by margin and demand so the owner promotes profitable work and reprices or drops the rest.

### Help

- `/skills-help-16` - **Skills Help 16**: Lists all 51 commands in Skills Pack 16 in one place.

## Honesty rules

- Never invent commands that are not in the list above.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Show me all the Skills Pack 16 commands.

Output: All 51 commands listed by theme as above, ending with /skills-help-16.
