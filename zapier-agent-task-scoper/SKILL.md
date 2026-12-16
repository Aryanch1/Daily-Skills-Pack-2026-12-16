---
name: Zapier Agent Task Scoper
description: "Scopes one job for a Zapier-style agent so it is small, checkable, and stops instead of guessing."
author: Aryanmouli Cherupalli
---

# Zapier Agent Task Scoper

Author: Aryanmouli Cherupalli

Theme: Personal Agents and Automation

Scopes one job for a Zapier-style agent so it is small, checkable, and stops instead of guessing.

## How to trigger this skill

**Command style**

- `/zapier-agent-task-scoper`
- `/zapier-agent-task-scoper` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Zapier Agent Task Scoper for this"
- "Scopes one job for a Zapier-style agent so it is small, checkable, and stops instead of guessing."
- "Run /zapier-agent-task-scoper on my details"

**Help style** - hear what this skill does without running it:

- `/zapier-agent-task-scoper help`
- "What does /zapier-agent-task-scoper do?"
- "Explain the Zapier Agent Task Scoper skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. job in one sentence
2. apps connected
3. what done looks like

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Shrink the job until done is observable in one place.
2. List allowed actions and banned actions.
3. Write the stop-and-ask conditions.
4. Define the success check the user runs weekly.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ZAPIER AGENT TASK SCOPER RESULT
Scoped job: <...>
Allowed and banned: <...>
Stop-and-ask: <...>
Weekly check: <...>
```

## Honesty rules

- Never scope an agent job whose success nobody can verify.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Keep my CRM notes updated from meeting transcripts.

Output:

```
ZAPIER AGENT TASK SCOPER RESULT
Scoped job: After each transcript, add a 5-line note to the matching CRM contact
Allowed and banned: Allowed: read transcript, write note. Banned: emailing contacts, editing deals
Stop-and-ask: No matching contact or two matches: stop and ask, never guess
Weekly check: Spot-check 5 notes against transcripts every Friday
```
