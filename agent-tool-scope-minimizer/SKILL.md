---
name: Agent Tool Scope Minimizer
description: "Cuts an agent's tool list to the smallest set that still does the job, removing broad tools that invite misuse."
author: Aryanmouli Cherupalli
---

# Agent Tool Scope Minimizer

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Governance

Cuts an agent's tool list to the smallest set that still does the job, removing broad tools that invite misuse.

## How to trigger this skill

**Command style**

- `/agent-tool-scope-minimizer`
- `/agent-tool-scope-minimizer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Tool Scope Minimizer for this"
- "Cuts an agent's tool list to the smallest set that still does the job, removing broad tools that invite misuse."
- "Run /agent-tool-scope-minimizer on my details"

**Help style** - hear what this skill does without running it:

- `/agent-tool-scope-minimizer help`
- "What does /agent-tool-scope-minimizer do?"
- "Explain the Agent Tool Scope Minimizer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current tool list
2. the one job the agent must do
3. examples of finished work

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map each finished example to the tools it actually used.
2. Flag tools unused in any example.
3. Replace broad tools (shell, full drive) with narrow ones (one folder, read-only).
4. Re-test the job description against the reduced set on paper.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT TOOL SCOPE MINIMIZER RESULT
Keep list with reason: <...>
Remove list: <...>
Narrower replacements: <...>
Residual risk note: <...>
```

## Honesty rules

- Never remove a tool the examples prove is needed just to make the list shorter.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tools: shell, email send, calendar read, drive all, web. Job: summarise meetings.

Output:

```
AGENT TOOL SCOPE MINIMIZER RESULT
Keep list with reason: Calendar read (finds meetings); web read (checks links)
Remove list: Shell; drive-all; email send (not needed to summarise)
Narrower replacements: Drive-all -> read-only one shared folder
Residual risk note: Summaries still need a human to send them; that is intentional
```
