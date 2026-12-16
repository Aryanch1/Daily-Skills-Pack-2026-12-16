---
name: Automation Approval Inbox Designer
description: "Designs one approval inbox for all your automations: risk labels, one-tap actions, and expiry for stale requests."
author: Aryanmouli Cherupalli
---

# Automation Approval Inbox Designer

Author: Aryanmouli Cherupalli

Theme: Personal Agents and Automation

Designs one approval inbox for all your automations: risk labels, one-tap actions, and expiry for stale requests.

## How to trigger this skill

**Command style**

- `/automation-approval-inbox-designer`
- `/automation-approval-inbox-designer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Automation Approval Inbox Designer for this"
- "Designs one approval inbox for all your automations: risk labels, one-tap actions, and expiry for stale requests."
- "Run /automation-approval-inbox-designer on my details"

**Help style** - hear what this skill does without running it:

- `/automation-approval-inbox-designer help`
- "What does /automation-approval-inbox-designer do?"
- "Explain the Automation Approval Inbox Designer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. automations that ask approval
2. risk levels
3. how you review (phone/desktop)

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Label requests by risk: money, send, delete, routine.
2. Give each request Approve, Edit, Reject, and Snooze.
3. Expire routine requests after 48 hours with a note.
4. Sort by risk then age, never by arrival alone.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AUTOMATION APPROVAL INBOX DESIGNER RESULT
Risk labels: <...>
Actions per request: <...>
Expiry rule: <...>
Sort order: <...>
```

## Honesty rules

- Expiry must never auto-approve; expired means cancelled or re-asked.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agents ask about emails, spends, posts, file deletes. I review on phone.

Output:

```
AUTOMATION APPROVAL INBOX DESIGNER RESULT
Risk labels: RED money/delete, AMBER send/post, GREEN routine
Actions per request: Approve / Edit / Reject / Snooze 4h, consequence line on RED
Expiry rule: GREEN expires 48h = cancelled with note. RED never expires silently
Sort order: RED first, then oldest AMBER, then GREEN digest
```
