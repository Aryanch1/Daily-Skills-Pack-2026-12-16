---
name: Local Business Agent Receptionist Planner
description: "Plans an AI receptionist for a local business: services, booking rules, prices it may quote, and human handoff."
author: Aryanmouli Cherupalli
---

# Local Business Agent Receptionist Planner

Author: Aryanmouli Cherupalli

Theme: AI Search Brand and Commerce

Plans an AI receptionist for a local business: services, booking rules, prices it may quote, and human handoff.

## How to trigger this skill

**Command style**

- `/local-business-agent-receptionist-planner`
- `/local-business-agent-receptionist-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Local Business Agent Receptionist Planner for this"
- "Plans an AI receptionist for a local business: services, booking rules, prices it may quote, and human handoff."
- "Run /local-business-agent-receptionist-planner on my details"

**Help style** - hear what this skill does without running it:

- `/local-business-agent-receptionist-planner help`
- "What does /local-business-agent-receptionist-planner do?"
- "Explain the Local Business Agent Receptionist Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. business type and services
2. booking rules
3. prices that are fixed vs quoted

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List questions the agent may answer alone.
2. Set booking rules: slots, deposits, cancellation.
3. Separate fixed prices it may quote from quote-only jobs.
4. Write handoff triggers and after-hours behaviour.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LOCAL BUSINESS AGENT RECEPTIONIST PLANNER RESULT
Answer-alone list: <...>
Booking rules: <...>
Price rules: <...>
Handoff and after-hours: <...>
```

## Honesty rules

- Agent must identify as automated when asked and never invent availability.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Barber shop, cuts and beard trims, walk-ins welcome.

Output:

```
LOCAL BUSINESS AGENT RECEPTIONIST PLANNER RESULT
Answer-alone list: Hours, services, parking, walk-in wait estimate from queue
Booking rules: Book named barber, 30-min slots, no deposit, cancel free up to 2h
Price rules: Quote fixed: cut $25, beard $15. Quote-only: wedding parties
Handoff and after-hours: Complaints or group bookings -> human. After hours: take callback number
```
