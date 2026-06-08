---
title: n8n Workflow Architecture
tags: [concept, automation, n8n]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[knowledge-base-pipeline]], [[outbound-multitouch-automation]], [[minimize-custom-code]], [[source-of-truth-and-logging]]
last_updated: 2026-06-08
---

# n8n Workflow Architecture

n8n is a central automation layer in Tim's work. The architectural theme is moving from prototype-speed custom code toward maintainable native-node workflows.

## Design principles

- Prefer native n8n nodes after prototype stage.
- Keep custom code only where it materially reduces complexity or enables something unavailable in native nodes.
- Use explicit data-shaping steps so later nodes receive predictable payloads.
- Keep webhook boundaries clean.
- Log important actions with summaries, IDs, timestamps, and status.

## Common pattern

1. Trigger: webhook, schedule, or app event.
2. Normalize: clean incoming payload and metadata.
3. Enrich: call AI, APIs, or databases.
4. Branch: Switch nodes for rules and states.
5. Wait: timing and cadence control.
6. Act: send email/call/update record.
7. Log: structured summary for auditing.

## Failure modes

- Too much logic hidden in Code nodes.
- Inconsistent field names across branches.
- No durable interaction log.
- AI outputs not validated before tool calls.
- Missing retry/error paths.
