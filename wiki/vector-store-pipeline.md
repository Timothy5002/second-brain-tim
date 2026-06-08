---
title: Vector Store Pipeline
tags: [concept, rag, automation]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[knowledge-base-pipeline]], [[qdrant]], [[openai-embeddings]], [[gemini-2-5-pro]]
last_updated: 2026-06-08
---

# Vector Store Pipeline

The vector-store pipeline is the storage and retrieval layer behind Tim's knowledge-base work.

## Captured components

- Recursive Character Text Splitter.
- Default Data Loader.
- OpenAI embeddings.
- Qdrant Vector Store.
- Possible Pinecone option.
- unstructured.io or similar parsing upstream.

## Design concern

The pipeline should preserve enough metadata to trace answers back to source files, email subjects, dates, and folder decisions. Without this, retrieval may work semantically but fail operationally.

## Useful metadata fields

- Source file name.
- Original upload date.
- Parsed document type.
- Email subject and sender, when applicable.
- Folder/category decision.
- Chunk index.
- Summary.
- Processing status.
