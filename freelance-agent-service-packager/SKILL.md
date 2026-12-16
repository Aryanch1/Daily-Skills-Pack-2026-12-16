---
name: Freelance Agent Service Packager
description: "Packages an agent-building service for freelancers: fixed-scope offer, deliverables, guardrails, and handover."
author: Aryanmouli Cherupalli
---

# Freelance Agent Service Packager

Author: Aryanmouli Cherupalli

Theme: Job Money and Solopreneur Agents

Packages an agent-building service for freelancers: fixed-scope offer, deliverables, guardrails, and handover.

## How to trigger this skill

**Command style**

- `/freelance-agent-service-packager`
- `/freelance-agent-service-packager` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Freelance Agent Service Packager for this"
- "Packages an agent-building service for freelancers: fixed-scope offer, deliverables, guardrails, and handover."
- "Run /freelance-agent-service-packager on my details"

**Help style** - hear what this skill does without running it:

- `/freelance-agent-service-packager help`
- "What does /freelance-agent-service-packager do?"
- "Explain the Freelance Agent Service Packager skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent you can build
2. client type
3. price range you are considering

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define one fixed-scope outcome, not hours.
2. List deliverables: agent, approval rules, ledger, training call.
3. Write guardrails you install by default.
4. Write handover: docs, kill switch, support window.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FREELANCE AGENT SERVICE PACKAGER RESULT
Fixed-scope offer: <...>
Deliverables: <...>
Default guardrails: <...>
Handover pack: <...>
```

## Honesty rules

- Never promise revenue or time saved you have not measured for that client.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Build inbox triage agents for coaches; considering $750 setup.

Output:

```
FREELANCE AGENT SERVICE PACKAGER RESULT
Fixed-scope offer: Inbox triage agent live in 7 days: drafts, labels, urgent flags
Deliverables: Agent setup, triage rules doc, approval inbox, 45-min training
Default guardrails: Draft-only sending, delete-candidate queue, daily digest
Handover pack: Handover doc, pause switch demo, 14-day fix window
```
