---
title: Knowledge Base Pipeline
tags: [project, knowledge-base, automation]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[n8n-workflow-architecture]], [[vector-store-pipeline]], [[gemini-2-5-pro]], [[qdrant]], [[openai-embeddings]]
last_updated: 2026-06-08
---

# Knowledge Base Pipeline

Tim has worked on a knowledge-base ingestion pipeline in n8n for parsing files and eventually emails.

## Captured architecture

- Webhook trigger begins the workflow.
- Files are analyzed and text is extracted.
- Gemini 2.5 Pro is used through direct HTTP requests to extract text from files.
- Parsed output is chunked and stored in a vector database.
- Qdrant is used through n8n's Qdrant Vector Store integration.
- OpenAI embeddings generate vector representations.
- unstructured.io or similar parsing may be used for document extraction.

## Email-routing vision

The system is intended to parse incoming emails and extract:

- Subject.
- Body.
- Summary.
- Classification/routing decision.

Initially, all processed files route into a central dump folder until folder routing matures.

## Implementation direction

Refactor early custom logic blocks into built-in n8n nodes where possible, especially metadata extraction, file type detection, and chunking.
