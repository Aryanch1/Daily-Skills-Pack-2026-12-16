---
name: Voice Agent Fallback Planner
description: "Plans what a voice agent does when it mishears, the caller is angry, or the request is out of scope."
author: Aryanmouli Cherupalli
---

# Voice Agent Fallback Planner

Author: Aryanmouli Cherupalli

Theme: Personal Agents and Automation

Plans what a voice agent does when it mishears, the caller is angry, or the request is out of scope.

## How to trigger this skill

**Command style**

- `/voice-agent-fallback-planner`
- `/voice-agent-fallback-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Voice Agent Fallback Planner for this"
- "Plans what a voice agent does when it mishears, the caller is angry, or the request is out of scope."
- "Run /voice-agent-fallback-planner on my details"

**Help style** - hear what this skill does without running it:

- `/voice-agent-fallback-planner help`
- "What does /voice-agent-fallback-planner do?"
- "Explain the Voice Agent Fallback Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. voice agent job
2. common mishearings
3. human handoff hours

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write mishear recovery: confirm digits and names back.
2. Write anger path: acknowledge, offer human, stop selling.
3. Write out-of-scope path with a useful alternative.
4. Set maximum turns before offering a human.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VOICE AGENT FALLBACK PLANNER RESULT
Mishear recovery: <...>
Anger path: <...>
Out-of-scope path: <...>
Turn limit: <...>
```

## Honesty rules

- Never script the agent to pretend it understood when it did not.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Restaurant booking voice agent; noisy callers; humans 11am-10pm.

Output:

```
VOICE AGENT FALLBACK PLANNER RESULT
Mishear recovery: Repeat back: 'Table for 4, Friday 7pm, name Sam - correct?'
Anger path: Acknowledge, apologise once, offer human or callback, no upsell
Out-of-scope path: Catering over 20: take number for events team instead of guessing prices
Turn limit: After 3 failed turns, offer human or text link
```
