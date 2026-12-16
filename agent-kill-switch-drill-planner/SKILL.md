---
name: Agent Kill Switch Drill Planner
description: "Plans a timed drill to stop a runaway agent: who pulls the switch, what stops first, and how work resumes safely."
author: Aryanmouli Cherupalli
---

# Agent Kill Switch Drill Planner

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Governance

Plans a timed drill to stop a runaway agent: who pulls the switch, what stops first, and how work resumes safely.

## How to trigger this skill

**Command style**

- `/agent-kill-switch-drill-planner`
- `/agent-kill-switch-drill-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Kill Switch Drill Planner for this"
- "Plans a timed drill to stop a runaway agent: who pulls the switch, what stops first, and how work resumes safely."
- "Run /agent-kill-switch-drill-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-kill-switch-drill-planner help`
- "What does /agent-kill-switch-drill-planner do?"
- "Explain the Agent Kill Switch Drill Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent and where it runs
2. who is on call
3. state that must not be lost

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Name the single stop control and its backup.
2. Order shutdown: stop new tasks, cancel sends, snapshot state.
3. Set a drill clock with checkpoints at 1, 5, and 15 minutes.
4. Write resume rules: what restarts automatically and what waits for review.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT KILL SWITCH DRILL PLANNER RESULT
Stop controls: <...>
Shutdown order: <...>
Drill timeline: <...>
Safe resume rules: <...>
```

## Honesty rules

- Never advise disabling safety controls to make the drill pass; a failed drill is a finding, not a failure to hide.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Support agent on a cloud worker; I am on call; open tickets must not lose drafts.

Output:

```
AGENT KILL SWITCH DRILL PLANNER RESULT
Stop controls: Primary: pause queue button. Backup: revoke API key
Shutdown order: 1 Stop new tickets. 2 Cancel pending sends. 3 Snapshot drafts
Drill timeline: 0:00 trigger. 1:00 queue paused. 5:00 sends cancelled. 15:00 snapshot verified
Safe resume rules: Reads resume automatically; sends wait for owner review of the snapshot
```
