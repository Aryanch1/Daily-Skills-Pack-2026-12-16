---
name: Agent Approval Fatigue Auditor
description: "Finds approval prompts users rubber-stamp and redesigns them so only real decisions interrupt a human."
author: Aryanmouli Cherupalli
---

# Agent Approval Fatigue Auditor

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Governance

Finds approval prompts users rubber-stamp and redesigns them so only real decisions interrupt a human.

## How to trigger this skill

**Command style**

- `/agent-approval-fatigue-auditor`
- `/agent-approval-fatigue-auditor` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Approval Fatigue Auditor for this"
- "Finds approval prompts users rubber-stamp and redesigns them so only real decisions interrupt a human."
- "Run /agent-approval-fatigue-auditor on my details"

**Help style** - hear what this skill does without running it:

- `/agent-approval-fatigue-auditor help`
- "What does /agent-approval-fatigue-auditor do?"
- "Explain the Agent Approval Fatigue Auditor skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. list of approval prompts
2. how often each fires
3. what a wrong yes costs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort prompts by frequency times cost of a wrong yes.
2. Batch low-cost frequent prompts into one daily digest.
3. Upgrade high-cost prompts with a plain consequence line.
4. Delete prompts that protect nothing.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT APPROVAL FATIGUE AUDITOR RESULT
Rubber-stamp risks: <...>
Batch into digest: <...>
Keep as interrupt: <...>
Delete: <...>
```

## Honesty rules

- Never recommend auto-approving a prompt whose wrong-yes cost the user has not stated.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Prompts: send email (30/day), delete file (rare), spend $2 (10/day), rename tag (50/day).

Output:

```
AGENT APPROVAL FATIGUE AUDITOR RESULT
Rubber-stamp risks: Rename tag and $2 spend: high volume, low thought per click
Batch into digest: Rename tags: daily digest. $2 spends: weekly total with cap
Keep as interrupt: Delete file: interrupt with file name and undo window
Delete: Send-email prompt for internal drafts: protects nothing, drafts are reversible
```
