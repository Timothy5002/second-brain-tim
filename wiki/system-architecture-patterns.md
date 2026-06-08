---
title: System Architecture Patterns
tags: [analysis, architecture, systems]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[n8n-workflow-architecture]], [[knowledge-base-pipeline]], [[outbound-multitouch-automation]], [[manager-dashboard]], [[source-of-truth-and-logging]]
last_updated: 2026-06-08
---

# System Architecture Patterns

This page captures recurring architecture patterns across Tim's systems.

## Pattern: Ingest → Normalize → Enrich → Store → Act → Log

Many of Tim's workflows follow this shape:

1. Ingest data from a webhook, source app, file, or API.
2. Normalize names, formats, and metadata.
3. Enrich with AI or external APIs.
4. Store in a durable system.
5. Act through email, calls, dashboards, or updates.
6. Log what happened.

## Pattern: AI as transformation layer, not source of truth

AI is used to parse, summarize, classify, and generate. The source of truth should remain a structured store, source file, CRM, project system, or log.

## Pattern: Human-readable schemas

Tim benefits from schemas that can be understood by non-developers: Markdown, n8n nodes, Google Docs templates, and explicit payload examples.
