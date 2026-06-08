---
title: Replit Web App
tags: [tool, web-app, dashboard]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[manager-dashboard]], [[n8n-workflow-architecture]]
last_updated: 2026-06-08
---

# Replit Web App

A Replit-hosted web app is part of Tim's Manager Dashboard architecture.

## Captured role

The app receives structured data from n8n via HTTP POST. The payload includes tasks, projects, and users.

## Design concern

The app should have a stable API contract with n8n. If the payload shape changes, the dashboard should fail visibly rather than silently showing incorrect data.

## Open gaps

Add route definitions, payload schema, authentication approach, hosting constraints, and UI requirements.
