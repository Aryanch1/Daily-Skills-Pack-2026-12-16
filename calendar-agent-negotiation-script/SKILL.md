---
name: Calendar Agent Negotiation Script
description: "Scripts how a calendar agent proposes times, handles conflicts, and declines politely without overcommitting you."
author: Aryanmouli Cherupalli
---

# Calendar Agent Negotiation Script

Author: Aryanmouli Cherupalli

Theme: Personal Agents and Automation

Scripts how a calendar agent proposes times, handles conflicts, and declines politely without overcommitting you.

## How to trigger this skill

**Command style**

- `/calendar-agent-negotiation-script`
- `/calendar-agent-negotiation-script` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Calendar Agent Negotiation Script for this"
- "Scripts how a calendar agent proposes times, handles conflicts, and declines politely without overcommitting you."
- "Run /calendar-agent-negotiation-script on my details"

**Help style** - hear what this skill does without running it:

- `/calendar-agent-negotiation-script help`
- "What does /calendar-agent-negotiation-script do?"
- "Explain the Calendar Agent Negotiation Script skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. your working hours and buffers
2. meeting types you accept
3. decline preferences

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write proposal template offering 3 slots max.
2. Write conflict rule: never double-book, always offer next day.
3. Write decline templates: wrong fit, no capacity, async instead.
4. Set protected blocks the agent can never offer.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CALENDAR AGENT NEGOTIATION SCRIPT RESULT
Proposal template: <...>
Conflict rule: <...>
Decline templates: <...>
Protected blocks: <...>
```

## Honesty rules

- Never let the agent invent your availability; it reads the calendar or asks.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Work 9-5, 15-min buffers, no meetings Friday afternoon.

Output:

```
CALENDAR AGENT NEGOTIATION SCRIPT RESULT
Proposal template: Here are three times that work: Tue 10:00, Tue 14:30, Wed 11:00 (30 min).
Conflict rule: On conflict, apologise once and offer the next working day, never squeeze buffers
Decline templates: Async: 'Could we solve this by email? I reply same day.' Capacity: 'Booked this week; next week?'
Protected blocks: Fri after 13:00, lunch 12:30-13:15, focus block 9-10 daily
```
