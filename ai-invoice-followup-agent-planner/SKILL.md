---
name: AI Invoice Followup Agent Planner
description: "Plans an invoice follow-up agent: reminder ladder, tone per step, dispute pause, and payment confirmation."
author: Aryanmouli Cherupalli
---

# AI Invoice Followup Agent Planner

Author: Aryanmouli Cherupalli

Theme: Job Money and Solopreneur Agents

Plans an invoice follow-up agent: reminder ladder, tone per step, dispute pause, and payment confirmation.

## How to trigger this skill

**Command style**

- `/ai-invoice-followup-agent-planner`
- `/ai-invoice-followup-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Invoice Followup Agent Planner for this"
- "Plans an invoice follow-up agent: reminder ladder, tone per step, dispute pause, and payment confirmation."
- "Run /ai-invoice-followup-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ai-invoice-followup-agent-planner help`
- "What does /ai-invoice-followup-agent-planner do?"
- "Explain the AI Invoice Followup Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. invoice terms
2. client types
3. tone you want

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set ladder: friendly before due, firm at 7 days, final at 14.
2. Write tone rules per step, no threats you will not carry out.
3. Pause ladder instantly on dispute or promise-to-pay date.
4. Confirm payment and thank client automatically after approval.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI INVOICE FOLLOWUP AGENT PLANNER RESULT
Reminder ladder: <...>
Tone per step: <...>
Pause rules: <...>
Payment confirmation: <...>
```

## Honesty rules

- Never threaten legal action or fees the user has not agreed to and cannot enforce.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Net 14 terms, freelance clients, friendly but firm.

Output:

```
AI INVOICE FOLLOWUP AGENT PLANNER RESULT
Reminder ladder: Day -2 friendly heads-up, day 0 due note, day 7 firm, day 14 final + call offer
Tone per step: Friendly -> clear -> firm; always state amount, invoice no., pay link
Pause rules: Dispute or promised date pauses ladder; human takes over
Payment confirmation: On payment: thank-you draft for approval, mark invoice paid
```
