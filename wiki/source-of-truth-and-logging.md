---
title: Source of Truth and Logging
tags: [concept, ops, architecture]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[n8n-workflow-architecture]], [[outbound-multitouch-automation]], [[manager-dashboard]], [[ai-call-analytics]]
last_updated: 2026-06-08
---

# Source of Truth and Logging

Source-of-truth and logging discipline is a recurring need across Tim's systems.

## Principle

Every automation should leave behind enough structured state for a human or AI to reconstruct what happened.

## Minimum useful log fields

- Entity ID.
- Timestamp.
- Action taken.
- Input summary.
- Output summary.
- Tool/API called.
- Status.
- Error message, if any.
- Next recommended action.

## Why this matters

AI systems produce useful but sometimes ambiguous outputs. Structured logs make debugging, analytics, compliance review, and future automation possible.
