---
name: Message First Agent Brief Writer
description: "Writes the brief for a message-first personal agent: what it may do by text, what needs a tap, and its daily report."
author: Aryanmouli Cherupalli
---

# Message First Agent Brief Writer

Author: Aryanmouli Cherupalli

Theme: Personal Agents and Automation

Writes the brief for a message-first personal agent: what it may do by text, what needs a tap, and its daily report.

## How to trigger this skill

**Command style**

- `/message-first-agent-brief-writer`
- `/message-first-agent-brief-writer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Message First Agent Brief Writer for this"
- "Writes the brief for a message-first personal agent: what it may do by text, what needs a tap, and its daily report."
- "Run /message-first-agent-brief-writer on my details"

**Help style** - hear what this skill does without running it:

- `/message-first-agent-brief-writer help`
- "What does /message-first-agent-brief-writer do?"
- "Explain the Message First Agent Brief Writer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tasks you want handled
2. apps it may touch
3. things it must never do

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort tasks into do-silently, draft-for-approval, never-do.
2. Write the exact commands you will text it.
3. Define the morning and evening report format.
4. Set escalation: when it must stop texting and call attention plainly.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MESSAGE FIRST AGENT BRIEF WRITER RESULT
Task tiers: <...>
Text commands: <...>
Daily reports: <...>
Escalation rule: <...>
```

## Honesty rules

- Never brief an agent to impersonate you to other people without disclosure where it matters.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Handle email drafts, calendar holds, expense logging. Never send money.

Output:

```
MESSAGE FIRST AGENT BRIEF WRITER RESULT
Task tiers: Silent: log expenses. Draft: email replies, calendar holds. Never: payments, deleting mail
Text commands: 'draft replies', 'hold friday 3pm', 'log $12 taxi', 'status'
Daily reports: Morning: today's holds + drafts waiting. Evening: done list + spend total
Escalation rule: Two failed attempts or any money request: stop and flag URGENT
```
