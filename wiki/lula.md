---
title: Lula
tags: [organization, client-context, voice]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[verification-appointment-bots]], [[voice-agent-prompting-framework]], [[ai-voice-implementation]]
last_updated: 2026-06-08
---

# Lula

Lula is a client/domain context with specific operational rules for AI voice scheduling and support.

## Captured operational rules

- Scheduling is weekdays only.
- Use broad windows: 8-12, 12-4, 4-8.
- Avoid exact times and weekends.
- Collect three weekday options with one gentle nudge.
- Switch to Spanish only when clearly requested.
- Emergencies or far-future/unavailable situations transfer.
- Do not discuss billing, approvals, or pricing.
- Support line: (913) 444-9295.
- Outside-only jobs can accept “anytime works.”
- Confirm dates with explicit weekday and calendar date.
- Use `job_description` when verified.
- Escalate unclear multiple requests.
- Say “a licensed Lula pro,” not a specific pro name.
- Keep text/app notices generic unless enabled.

## Implementation note

Lula rules are a good example of why agent prompts need domain-specific policies instead of generic customer-service instructions.
