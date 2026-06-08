---
title: AI Call Analytics
tags: [concept, analytics, voice]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[ai-voice-implementation]], [[bland-ai]], [[vego-cs]], [[source-of-truth-and-logging]]
last_updated: 2026-06-08
---

# AI Call Analytics

AI call analytics is Tim's practice of measuring AI calling performance against human benchmarks and operational outcomes.

## Captured metrics

- Pickup rates.
- Total call durations.
- Resource usage.
- Completion status.
- Inbound/outbound flag.
- Error messages.

## Remembered dataset

A referenced call-log dataset had:

- 23,645 rows.
- 44 columns.
- Fields including `completed`, `call_length`, `inbound`, and `error_message`.
- Most calls marked completed.
- Average `call_length` around 0.72 in the unit provided.
- Inbound rate approximately 0.0.
- Frequent error message: `-`, followed by `Call failed. The number you dialed is not found.`

## Analysis constraint

For that dataset, focus analysis only on January 1-31.

## Useful dashboard slices

- Human vs AI by pickup rate.
- Human vs AI by successful outcome.
- Error category distribution.
- Call length distribution.
- Cost/resource usage per useful conversation.
