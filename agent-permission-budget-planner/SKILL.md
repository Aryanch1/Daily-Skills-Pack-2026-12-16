---
name: Agent Permission Budget Planner
description: "Sets daily caps on what an autonomous agent may spend, send, delete, or change before it must stop and ask."
author: Aryanmouli Cherupalli
---

# Agent Permission Budget Planner

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Governance

Sets daily caps on what an autonomous agent may spend, send, delete, or change before it must stop and ask.

## How to trigger this skill

**Command style**

- `/agent-permission-budget-planner`
- `/agent-permission-budget-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Permission Budget Planner for this"
- "Sets daily caps on what an autonomous agent may spend, send, delete, or change before it must stop and ask."
- "Run /agent-permission-budget-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-permission-budget-planner help`
- "What does /agent-permission-budget-planner do?"
- "Explain the Agent Permission Budget Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent job description
2. tools it can call
3. money/time limits you accept

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List every irreversible or costly action the agent can take.
2. Assign each action a daily cap and a per-action cap.
3. Mark actions that always need approval regardless of cap.
4. Define what happens at 80% and 100% of budget (warn, pause, queue).
5. Write the reset time and who can raise a cap.
6. Produce the result in the exact output format below, complete and in order.
7. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT PERMISSION BUDGET PLANNER RESULT
Permission budget table: <...>
Always-ask list: <...>
At-limit behaviour: <...>
Cap-raise rule: <...>
```

## Honesty rules

- Never present a cap as enforced by software; it is a policy the user must wire into their tool.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Research agent can browse, email 20 people, spend on APIs; I accept $5/day.

Output:

```
AGENT PERMISSION BUDGET PLANNER RESULT
Permission budget table: Browse: 200 pages/day; Email: 5/day, 1 per person; API spend: $5/day, $0.50/call
Always-ask list: Any email to a new domain; any payment; any delete
At-limit behaviour: 80%: warn owner. 100%: pause and queue remaining work, do not retry
Cap-raise rule: Only owner can raise a cap, in writing, for 24 hours max
```
