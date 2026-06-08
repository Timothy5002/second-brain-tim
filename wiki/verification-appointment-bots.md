---
title: Verification and Appointment Bots
tags: [concept, voice, scheduling]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[voice-agent-prompting-framework]], [[lula]], [[ai-voice-implementation]]
last_updated: 2026-06-08
---

# Verification and Appointment Bots

Verification and appointment bots are a recurring class of voice agents in Tim's work. They verify the caller or request, collect the right details, and schedule or transfer according to policy.

## Design pattern

A strong verification/appointment bot should:

- Confirm the task or issue.
- Collect required customer and job details.
- Normalize dates, windows, addresses, and contact information.
- Offer policy-compliant scheduling options.
- Avoid exact times when only windows are allowed.
- Transfer when the request falls outside rules.

## Conversation structure

Use one idea per turn. Ask for one missing item at a time unless collecting a short bundle is natural. Confirm only the pieces that matter for downstream action.

## Failure handling

The bot should not keep asking forever. After a small number of failed attempts, it should gracefully transfer or explain the next step.
