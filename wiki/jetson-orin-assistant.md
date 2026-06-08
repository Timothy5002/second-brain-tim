---
title: Jetson Orin Assistant
tags: [project, personal-ai, hardware]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[knowledge-base-pipeline]], [[ai-second-brain-operating-system]], [[vector-store-pipeline]]
last_updated: 2026-06-08
---

# Jetson Orin Assistant

The Jetson Orin Assistant is a planned virtual assistant that captures and processes audio recordings throughout the day.

## Captured workflow

- Audio recordings are captured throughout the day.
- Files transfer automatically when the recording device is plugged in.
- Recordings are transcribed through a hosted model, not necessarily OpenAI due to token constraints.
- Transcripts are indexed into a vector database.

## Strategic link

This project connects personal memory capture, vector search, and the second-brain concept. It can become a raw-source generator for this wiki if transcripts are summarized and routed into `raw/` or `wiki/`.

## Open design questions

- What device records the audio?
- What transcription model is used?
- What privacy rules govern capture?
- What gets stored raw vs summarized?
- How are action items extracted?
