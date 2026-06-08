---
title: Decision Rules
tags: [analysis, principles, operations]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[minimize-custom-code]], [[voice-agent-prompting-framework]], [[source-of-truth-and-logging]], [[strategic-priorities]]
last_updated: 2026-06-08
---

# Decision Rules

Decision rules are reusable heuristics Tim can apply across projects.

## Automation decisions

- Use native n8n nodes unless custom code clearly improves maintainability.
- Keep data transformations visible and documented.
- Validate AI outputs before downstream actions.
- Log every meaningful action.

## Voice-agent decisions

- Favor safe transfer over unsupported improvisation.
- Ask one idea per turn.
- Normalize variables before acting on them.
- Do not expose implementation details to callers.

## Product decisions

- Prioritize features that reduce operational load or prove business value.
- Prefer systems that compound: dashboards, logs, reusable prompts, and knowledge pages.
- Mark unknowns clearly when preparing briefs or strategy docs.
