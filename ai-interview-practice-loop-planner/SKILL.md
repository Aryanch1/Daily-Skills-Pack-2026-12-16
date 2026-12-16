---
name: AI Interview Practice Loop Planner
description: "Builds a 7-day interview practice loop: question sets, timed answers, feedback rubric, and retry of weak spots."
author: Aryanmouli Cherupalli
---

# AI Interview Practice Loop Planner

Author: Aryanmouli Cherupalli

Theme: Job Money and Solopreneur Agents

Builds a 7-day interview practice loop: question sets, timed answers, feedback rubric, and retry of weak spots.

## How to trigger this skill

**Command style**

- `/ai-interview-practice-loop-planner`
- `/ai-interview-practice-loop-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Interview Practice Loop Planner for this"
- "Builds a 7-day interview practice loop: question sets, timed answers, feedback rubric, and retry of weak spots."
- "Run /ai-interview-practice-loop-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ai-interview-practice-loop-planner help`
- "What does /ai-interview-practice-loop-planner do?"
- "Explain the AI Interview Practice Loop Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. target role
2. interview date or window
3. weak areas you know

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split days: stories, technical, system, behavioural, mock, weak-spot retry, rest.
2. Time answers: 2 minutes stories, 5 minutes technical.
3. Score with rubric: structure, evidence, clarity, close.
4. Retry lowest-scored answers on day 6.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI INTERVIEW PRACTICE LOOP PLANNER RESULT
7-day plan: <...>
Timing rules: <...>
Scoring rubric: <...>
Retry list method: <...>
```

## Honesty rules

- Practice feedback is rehearsal, not a prediction of the hiring decision.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Backend role, interview in 10 days, weak on system design.

Output:

```
AI INTERVIEW PRACTICE LOOP PLANNER RESULT
7-day plan: D1 stories D2 technical D3 system design D4 behavioural D5 full mock D6 retry weak D7 light review
Timing rules: Stories 2 min, technical 5 min, system 25 min with diagram talk-through
Scoring rubric: Structure / Evidence / Clarity / Close, 1-5 each
Retry list method: Any answer scoring under 3 gets rewritten and re-recorded day 6
```
