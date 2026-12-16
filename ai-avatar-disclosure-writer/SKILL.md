---
name: AI Avatar Disclosure Writer
description: "Writes honest AI-avatar disclosures for profiles, video captions, and sponsor posts that satisfy platform rules."
author: Aryanmouli Cherupalli
---

# AI Avatar Disclosure Writer

Author: Aryanmouli Cherupalli

Theme: AI Video and Multimodal Creator

Writes honest AI-avatar disclosures for profiles, video captions, and sponsor posts that satisfy platform rules.

## How to trigger this skill

**Command style**

- `/ai-avatar-disclosure-writer`
- `/ai-avatar-disclosure-writer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Avatar Disclosure Writer for this"
- "Writes honest AI-avatar disclosures for profiles, video captions, and sponsor posts that satisfy platform rules."
- "Run /ai-avatar-disclosure-writer on my details"

**Help style** - hear what this skill does without running it:

- `/ai-avatar-disclosure-writer help`
- "What does /ai-avatar-disclosure-writer do?"
- "Explain the AI Avatar Disclosure Writer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. where avatar appears
2. is it the creator's likeness
3. sponsor involved or not

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write profile disclosure in one plain sentence.
2. Write per-video caption disclosure, first line.
3. Write sponsor-post disclosure naming paid partnership and AI presenter.
4. Check wording does not claim the avatar is a real recording.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI AVATAR DISCLOSURE WRITER RESULT
Profile disclosure: <...>
Caption disclosure: <...>
Sponsor disclosure: <...>
```

## Honesty rules

- Never write disclosure designed to be missed; plain and early is the point.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Avatar of me presents product demos; sponsor pays per video.

Output:

```
AI AVATAR DISCLOSURE WRITER RESULT
Profile disclosure: This channel uses an AI avatar of me to present demos I script and approve.
Caption disclosure: AI avatar presenting. Script and opinions are mine.
Sponsor disclosure: Paid partnership. Presented by my AI avatar; product claims checked by me before posting.
```
