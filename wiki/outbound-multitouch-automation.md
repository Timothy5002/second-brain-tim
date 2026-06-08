---
title: Outbound Multi-Touch Automation
tags: [project, sales, automation]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[n8n-workflow-architecture]], [[instantly-api-v2]], [[bland-ai]], [[lead-research-personalization]], [[sales-jb]]
last_updated: 2026-06-08
---

# Outbound Multi-Touch Automation

Tim has worked on a multi-touch outbound automation system combining email, AI voice calls, and LinkedIn steps.

## Captured sequence

1. Email 1.
2. Bland Call 1.
3. Email 2.
4. LinkedIn Message.
5. Bland Call 2.
6. Email 3.

## System phases

- Lead ingestion.
- Lead research and cleaning.
- Personalized message generation.
- Sequenced outreach actions.
- Branching and timing controls.
- AI-powered interaction logging.

## Implementation notes

Switch nodes and Wait nodes are important for timing and logic branching. Gemini 2.5 Pro may be used to personalize JB-style templates.

## Logging requirement

Every interaction should produce a structured summary that can answer: what happened, what was said, what state changed, and what should happen next.
