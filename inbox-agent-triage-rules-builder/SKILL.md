---
name: Inbox Agent Triage Rules Builder
description: "Builds triage rules for an inbox agent: urgent, reply-draft, file, and delete-candidate, with examples per rule."
author: Aryanmouli Cherupalli
---

# Inbox Agent Triage Rules Builder

Author: Aryanmouli Cherupalli

Theme: Personal Agents and Automation

Builds triage rules for an inbox agent: urgent, reply-draft, file, and delete-candidate, with examples per rule.

## How to trigger this skill

**Command style**

- `/inbox-agent-triage-rules-builder`
- `/inbox-agent-triage-rules-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Inbox Agent Triage Rules Builder for this"
- "Builds triage rules for an inbox agent: urgent, reply-draft, file, and delete-candidate, with examples per rule."
- "Run /inbox-agent-triage-rules-builder on my details"

**Help style** - hear what this skill does without running it:

- `/inbox-agent-triage-rules-builder help`
- "What does /inbox-agent-triage-rules-builder do?"
- "Explain the Inbox Agent Triage Rules Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. typical senders
2. what counts as urgent for you
3. mail you never want auto-handled

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define urgent by sender plus keyword, not keyword alone.
2. Set draft rules: tone, length, never promise dates or money.
3. Set file rules by project label.
4. Set delete-candidate rules that only ever queue for review.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
INBOX AGENT TRIAGE RULES BUILDER RESULT
Urgent rule: <...>
Draft rules: <...>
File rules: <...>
Delete-candidate rule: <...>
```

## Honesty rules

- The agent drafts and files; sending and deleting stay human unless the user explicitly changes that.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Urgent: clients and bank. Newsletters pile up. Legal mail hands-off.

Output:

```
INBOX AGENT TRIAGE RULES BUILDER RESULT
Urgent rule: Urgent: client domain or bank alert -> flag immediately, no draft
Draft rules: Drafts: 3 lines max, friendly, no dates or prices promised
File rules: File: receipts to Finance, project mail to project label
Delete-candidate rule: Newsletters unread 30 days -> weekly delete-candidate list for my review
```
