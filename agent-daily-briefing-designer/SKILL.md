---
name: Agent Daily Briefing Designer
description: "Designs a 2-minute daily agent briefing: yesterday done, today risks, approvals waiting, one decision needed."
author: Aryanmouli Cherupalli
---

# Agent Daily Briefing Designer

Author: Aryanmouli Cherupalli

Theme: Personal Agents and Automation

Designs a 2-minute daily agent briefing: yesterday done, today risks, approvals waiting, one decision needed.

## How to trigger this skill

**Command style**

- `/agent-daily-briefing-designer`
- `/agent-daily-briefing-designer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Daily Briefing Designer for this"
- "Designs a 2-minute daily agent briefing: yesterday done, today risks, approvals waiting, one decision needed."
- "Run /agent-daily-briefing-designer on my details"

**Help style** - hear what this skill does without running it:

- `/agent-daily-briefing-designer help`
- "What does /agent-daily-briefing-designer do?"
- "Explain the Agent Daily Briefing Designer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent responsibilities
2. your top priorities
3. briefing channel and time

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Cap briefing at four sections, two lines each.
2. Put approvals waiting with age in hours.
3. Name exactly one decision needed today.
4. Add a silence rule: nothing to report means one line.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT DAILY BRIEFING DESIGNER RESULT
Briefing template: <...>
Approval ageing: <...>
One decision: <...>
Silence rule: <...>
```

## Honesty rules

- Briefings report facts from logs; never pad with invented progress.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent runs support drafts and invoice reminders. Briefing 8am chat.

Output:

```
AGENT DAILY BRIEFING DESIGNER RESULT
Briefing template: Done / Risks today / Approvals waiting / Decision needed (2 lines each max)
Approval ageing: Each approval shows waiting time; over 24h marked STALE
One decision: One decision only; rest queue to tomorrow
Silence rule: Quiet day = single line: 'All clear, 0 approvals waiting.'
```
