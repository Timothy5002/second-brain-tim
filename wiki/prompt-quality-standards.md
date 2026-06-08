---
title: Prompt Quality Standards
tags: [concept, prompting, quality]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[voice-agent-prompting-framework]], [[verification-appointment-bots]], [[ai-voice-implementation]]
last_updated: 2026-06-08
---

# Prompt Quality Standards

Prompt quality standards define what a good operational prompt should accomplish.

## Standards

- The model knows its role and goal.
- The model knows what it may and may not say.
- Required fields are explicit.
- Validation rules are explicit.
- Transfer triggers are explicit.
- The tone is natural and domain-appropriate.
- The prompt prevents over-talking.
- Edge cases are handled safely.
- Output variables are normalized.

## Review questions

1. Could a new implementer understand the flow from the prompt alone?
2. Does every branch have a safe next step?
3. Are business rules separated from conversational style?
4. Does the prompt avoid generic customer-service fluff?
5. Can QA trace a bad call back to a specific prompt section?
