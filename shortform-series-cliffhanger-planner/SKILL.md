---
name: Shortform Series Cliffhanger Planner
description: "Plans a 5-part short video series where each part ends on a cliffhanger that the next part honestly pays off."
author: Aryanmouli Cherupalli
---

# Shortform Series Cliffhanger Planner

Author: Aryanmouli Cherupalli

Theme: AI Video and Multimodal Creator

Plans a 5-part short video series where each part ends on a cliffhanger that the next part honestly pays off.

## How to trigger this skill

**Command style**

- `/shortform-series-cliffhanger-planner`
- `/shortform-series-cliffhanger-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Shortform Series Cliffhanger Planner for this"
- "Plans a 5-part short video series where each part ends on a cliffhanger that the next part honestly pays off."
- "Run /shortform-series-cliffhanger-planner on my details"

**Help style** - hear what this skill does without running it:

- `/shortform-series-cliffhanger-planner help`
- "What does /shortform-series-cliffhanger-planner do?"
- "Explain the Shortform Series Cliffhanger Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. series topic
2. part count
3. final payoff

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Work backwards from the final payoff.
2. Give each part one complete mini-answer plus one open loop.
3. Write the exact last line of each part.
4. Write the first line of the next part answering the loop.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SHORTFORM SERIES CLIFFHANGER PLANNER RESULT
Part map: <...>
Cliffhanger last lines: <...>
Payoff first lines: <...>
```

## Honesty rules

- Every cliffhanger must be paid off; never plan a loop with no answer.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Topic: fixing a leaking budget in 5 days. Payoff: $212/month saved.

Output:

```
SHORTFORM SERIES CLIFFHANGER PLANNER RESULT
Part map: P1 find leaks, P2 subscriptions, P3 food, P4 bills, P5 total
Cliffhanger last lines: P1: 'The biggest leak was not rent.' P2: 'One app charged me twice.' (etc.)
Payoff first lines: P2 opens: 'It was subscriptions: $86 hiding here.' (answers P1)
```
