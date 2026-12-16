---
name: Micro Agency Agent Roster Planner
description: "Plans a micro-agency roster of agents by role, each with owner, budget cap, and the human who approves its output."
author: Aryanmouli Cherupalli
---

# Micro Agency Agent Roster Planner

Author: Aryanmouli Cherupalli

Theme: Job Money and Solopreneur Agents

Plans a micro-agency roster of agents by role, each with owner, budget cap, and the human who approves its output.

## How to trigger this skill

**Command style**

- `/micro-agency-agent-roster-planner`
- `/micro-agency-agent-roster-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Micro Agency Agent Roster Planner for this"
- "Plans a micro-agency roster of agents by role, each with owner, budget cap, and the human who approves its output."
- "Run /micro-agency-agent-roster-planner on my details"

**Help style** - hear what this skill does without running it:

- `/micro-agency-agent-roster-planner help`
- "What does /micro-agency-agent-roster-planner do?"
- "Explain the Micro Agency Agent Roster Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agency services
2. client load
3. tools budget

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Assign one agent per repeatable role: research, drafts, QA, reporting.
2. Give each agent a named human owner.
3. Set per-agent monthly tool budget.
4. Define which outputs clients see only after human approval.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MICRO AGENCY AGENT ROSTER PLANNER RESULT
Roster by role: <...>
Owners: <...>
Budgets: <...>
Client-visible approval rule: <...>
```

## Honesty rules

- Clients are told where AI assists when contracts or honesty require it.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Content agency, 6 clients, $200/mo tools.

Output:

```
MICRO AGENCY AGENT ROSTER PLANNER RESULT
Roster by role: Research agent, draft agent, QA agent, reporting agent
Owners: Owner named per agent; no orphan agents
Budgets: Research $50, drafts $80, QA $30, reporting $40 = $200
Client-visible approval rule: Nothing client-facing ships without owner approval
```
