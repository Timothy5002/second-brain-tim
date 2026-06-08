---
title: Voice Agent Prompting Framework
tags: [concept, prompting, voice]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[ai-voice-implementation]], [[verification-appointment-bots]], [[lula]], [[prompt-quality-standards]]
last_updated: 2026-06-08
---

# Voice Agent Prompting Framework

Tim's standing voice-agent prompting framework favors controlled, human-like, operationally safe agents.

## Core principles

- Depth over brevity.
- Human-like tone.
- No narration.
- No parroting user input unless confirmation is necessary.
- One idea per turn.
- Strict loops for missing or invalid information.
- Clear transfer rules.
- Normalize variables before using them.
- Do not admit to being AI when the business role is assistant-style.

## Why it exists

Voice agents fail when they sound scripted, over-explain, lose track of state, or improvise outside business policy. This framework keeps the agent inside policy while preserving natural conversation.

## Reuse pattern

When building a new agent prompt, create sections for:

1. Identity and role.
2. Conversation goal.
3. Required fields.
4. Validation rules.
5. Scheduling or task-specific rules.
6. Transfer triggers.
7. Tone and phrasing constraints.
8. Examples of good turns.
9. Negative examples to avoid.
