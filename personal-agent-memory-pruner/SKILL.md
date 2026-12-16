---
name: Personal Agent Memory Pruner
description: "Reviews what a personal agent remembers and prunes stale, wrong, or too-sensitive memories with a keep list."
author: Aryanmouli Cherupalli
---

# Personal Agent Memory Pruner

Author: Aryanmouli Cherupalli

Theme: Personal Agents and Automation

Reviews what a personal agent remembers and prunes stale, wrong, or too-sensitive memories with a keep list.

## How to trigger this skill

**Command style**

- `/personal-agent-memory-pruner`
- `/personal-agent-memory-pruner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Personal Agent Memory Pruner for this"
- "Reviews what a personal agent remembers and prunes stale, wrong, or too-sensitive memories with a keep list."
- "Run /personal-agent-memory-pruner on my details"

**Help style** - hear what this skill does without running it:

- `/personal-agent-memory-pruner help`
- "What does /personal-agent-memory-pruner do?"
- "Explain the Personal Agent Memory Pruner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. memory export or list
2. what the agent helps with
3. sensitive topics

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Tag memories: useful, stale, wrong, sensitive.
2. Keep only memories that change future help.
3. Rewrite wrong memories as corrections, not silent edits.
4. Set a monthly prune reminder and export habit.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PERSONAL AGENT MEMORY PRUNER RESULT
Tagged memories: <...>
Keep list: <...>
Corrections: <...>
Prune routine: <...>
```

## Honesty rules

- Sensitive memories are deleted or kept only by explicit user choice, never by default.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Memories: old address, coffee order, ex-client, medical appointment, current project.

Output:

```
PERSONAL AGENT MEMORY PRUNER RESULT
Tagged memories: Stale: old address. Useful: coffee order, current project. Sensitive: medical appointment. Wrong: ex-client marked active
Keep list: Coffee order; current project goals
Corrections: Ex-client -> former client, ended March (correction dated)
Prune routine: Prune monthly; export before deleting anything
```
