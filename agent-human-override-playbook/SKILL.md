---
name: Agent Human Override Playbook
description: "Writes the playbook for when a human takes over from an agent mid-task: handover note, context pack, and hand-back rules."
author: Aryanmouli Cherupalli
---

# Agent Human Override Playbook

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Governance

Writes the playbook for when a human takes over from an agent mid-task: handover note, context pack, and hand-back rules.

## How to trigger this skill

**Command style**

- `/agent-human-override-playbook`
- `/agent-human-override-playbook` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Human Override Playbook for this"
- "Writes the playbook for when a human takes over from an agent mid-task: handover note, context pack, and hand-back rules."
- "Run /agent-human-override-playbook on my details"

**Help style** - hear what this skill does without running it:

- `/agent-human-override-playbook help`
- "What does /agent-human-override-playbook do?"
- "Explain the Agent Human Override Playbook skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent task
2. moments a human should take over
3. context the human needs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List takeover triggers (anger, money, legal, confusion loops).
2. Define the handover note: goal, done so far, promises made.
3. Pack context: transcript, files, open questions.
4. Write hand-back rules so the agent does not repeat finished steps.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT HUMAN OVERRIDE PLAYBOOK RESULT
Takeover triggers: <...>
Handover note template: <...>
Context pack: <...>
Hand-back rules: <...>
```

## Honesty rules

- Never hide from the customer that a human took over when they ask directly.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Billing support agent; humans handle disputes over $100.

Output:

```
AGENT HUMAN OVERRIDE PLAYBOOK RESULT
Takeover triggers: Dispute over $100; customer asks for human twice; legal words appear
Handover note template: Goal / Done so far / Promises made / Next step / Do not repeat
Context pack: Full transcript, invoice PDF, refund policy line used
Hand-back rules: Agent resumes only after human marks resolved; agent re-reads handover note first
```
