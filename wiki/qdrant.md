---
title: Qdrant
tags: [tool, vector-store, database]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[knowledge-base-pipeline]], [[vector-store-pipeline]], [[openai-embeddings]]
last_updated: 2026-06-08
---

# Qdrant

Qdrant is the vector store used in Tim's n8n knowledge-base pipeline.

## Captured n8n setup

The n8n integration includes:

- Recursive Character Text Splitter.
- Default Data Loader.
- Embeddings via OpenAI.
- Qdrant Vector Store node.

## What to preserve in future notes

- Collection naming conventions.
- Payload metadata schema.
- Upsert rules.
- Delete/update behavior when sources change.
- Retrieval filters.
- Chunk size and overlap decisions.
