---
title: Google Drive Email Templates
tags: [source-system, templates, sales]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[lead-research-personalization]], [[outbound-multitouch-automation]]
last_updated: 2026-06-08
---

# Google Drive Email Templates

Google Drive hosts Tim's reusable email templates for outbound automation.

## Captured structure

- Folder name: Email Templates.
- Templates are individual Google Docs.
- Example file names: `email_1`, `email_2`, `block_it`.

## Why this matters

Keeping templates in Google Docs allows non-developers to edit messaging without changing workflow code. n8n can fetch the template, pass it to an LLM with lead context, and produce customized outreach.

## Governance rule

Templates should have versioning or changelog notes. Otherwise workflow behavior can change silently when a document is edited.
