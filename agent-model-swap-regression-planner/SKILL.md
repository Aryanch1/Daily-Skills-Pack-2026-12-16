---
name: Agent Model Swap Regression Planner
description: "Plans regression checks when swapping the model under an agent so quality, cost, and refusals are compared fairly."
author: Aryanmouli Cherupalli
---

# Agent Model Swap Regression Planner

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Governance

Plans regression checks when swapping the model under an agent so quality, cost, and refusals are compared fairly.

## How to trigger this skill

**Command style**

- `/agent-model-swap-regression-planner`
- `/agent-model-swap-regression-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Model Swap Regression Planner for this"
- "Plans regression checks when swapping the model under an agent so quality, cost, and refusals are compared fairly."
- "Run /agent-model-swap-regression-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-model-swap-regression-planner help`
- "What does /agent-model-swap-regression-planner do?"
- "Explain the Agent Model Swap Regression Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current model and candidate
2. 10 representative tasks
3. quality bar

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Freeze the 10 tasks and their expected outputs.
2. Run both models on identical inputs and tools.
3. Score quality, latency, cost, and refusal behaviour separately.
4. Decide swap, keep, or split traffic with a written reason.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MODEL SWAP REGRESSION PLANNER RESULT
Frozen test set: <...>
Scorecard fields: <...>
Decision rule: <...>
```

## Honesty rules

- Never compare models on different prompts or tools and call it a model difference.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Swap a support agent to a cheaper model; quality bar: no wrong refund promises.

Output:

```
AGENT MODEL SWAP REGRESSION PLANNER RESULT
Frozen test set: 10 past tickets: 4 refunds, 3 shipping, 3 account, with approved replies
Scorecard fields: Correctness, wrong-promise count, seconds per reply, cost per 100 replies
Decision rule: Swap only if wrong promises = 0 and correctness within 5% of current
```
