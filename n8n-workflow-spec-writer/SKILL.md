---
name: n8n Workflow Spec Writer
description: "Writes a buildable n8n workflow spec: trigger, nodes in order, data passed between them, and error path."
author: Aryanmouli Cherupalli
---

# n8n Workflow Spec Writer

Author: Aryanmouli Cherupalli

Theme: Personal Agents and Automation

Writes a buildable n8n workflow spec: trigger, nodes in order, data passed between them, and error path.

## How to trigger this skill

**Command style**

- `/n8n-workflow-spec-writer`
- `/n8n-workflow-spec-writer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use n8n Workflow Spec Writer for this"
- "Writes a buildable n8n workflow spec: trigger, nodes in order, data passed between them, and error path."
- "Run /n8n-workflow-spec-writer on my details"

**Help style** - hear what this skill does without running it:

- `/n8n-workflow-spec-writer help`
- "What does /n8n-workflow-spec-writer do?"
- "Explain the n8n Workflow Spec Writer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. trigger event
2. apps involved
3. desired end result

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Name trigger and exact input fields.
2. List nodes in order with the one job of each.
3. Write the data shape passed node to node.
4. Add error path: retry, notify, and where failed items land.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
N8N WORKFLOW SPEC WRITER RESULT
Trigger and inputs: <...>
Node list: <...>
Data shapes: <...>
Error path: <...>
```

## Honesty rules

- Spec only; never claim the workflow was built or tested in n8n.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: New form lead -> enrich -> CRM -> Slack alert.

Output:

```
N8N WORKFLOW SPEC WRITER RESULT
Trigger and inputs: Trigger: form webhook. Fields: name, email, company, message
Node list: Webhook -> validate email -> enrich company -> create CRM contact -> Slack alert
Data shapes: {name,email,company} -> +{industry,size} -> {crm_id} -> alert text
Error path: Enrich fail: continue without it. CRM fail: retry twice, then email owner with payload
```
