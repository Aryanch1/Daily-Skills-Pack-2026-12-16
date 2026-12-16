---
name: Subscription Agent Negotiation Planner
description: "Plans using an agent to audit subscriptions and draft negotiation or cancellation messages you approve before sending."
author: Aryanmouli Cherupalli
---

# Subscription Agent Negotiation Planner

Author: Aryanmouli Cherupalli

Theme: Job Money and Solopreneur Agents

Plans using an agent to audit subscriptions and draft negotiation or cancellation messages you approve before sending.

## How to trigger this skill

**Command style**

- `/subscription-agent-negotiation-planner`
- `/subscription-agent-negotiation-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Subscription Agent Negotiation Planner for this"
- "Plans using an agent to audit subscriptions and draft negotiation or cancellation messages you approve before sending."
- "Run /subscription-agent-negotiation-planner on my details"

**Help style** - hear what this skill does without running it:

- `/subscription-agent-negotiation-planner help`
- "What does /subscription-agent-negotiation-planner do?"
- "Explain the Subscription Agent Negotiation Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. subscription list with prices
2. which you actually use
3. target monthly saving

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Tag subscriptions keep, negotiate, cancel.
2. Draft negotiation scripts citing usage and competitor price you verified.
3. Queue cancellations for your approval one by one.
4. Track saved amount only after confirmation.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SUBSCRIPTION AGENT NEGOTIATION PLANNER RESULT
Keep negotiate cancel tags: <...>
Negotiation scripts: <...>
Approval queue: <...>
Savings tracker: <...>
```

## Honesty rules

- Agent drafts only; never cancel or negotiate in the user's name without approval per item.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 9 subscriptions $180/mo, use 5 weekly, target save $50.

Output:

```
SUBSCRIPTION AGENT NEGOTIATION PLANNER RESULT
Keep negotiate cancel tags: Keep 5, negotiate 2, cancel 2 (named with prices)
Negotiation scripts: Script: usage, years as customer, competitor price checked, ask for loyalty rate
Approval queue: Each cancel/negotiate message approved individually before sending
Savings tracker: Saved counted only on confirmation email; target $50/mo
```
