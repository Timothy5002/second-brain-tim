---
title: Manager Dashboard
tags: [project, dashboard, clickup]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[clickup]], [[replit-web-app]], [[n8n-workflow-architecture]], [[source-of-truth-and-logging]]
last_updated: 2026-06-08
---

# Manager Dashboard

The Manager Dashboard is a project to aggregate data from multiple sources, including ClickUp, and give managers quick access to product-team and project insights.

## Captured architecture

- ClickUp is organized using spaces, tiers, color coding, and templates.
- n8n aggregates ClickUp task data into a single payload.
- A Function node structures data into `tasks`, `projects`, and `users`.
- The payload is sent by HTTP POST to a Replit-hosted web app.

## Product goal

Managers should see the status and risks of product teams and projects without digging through ClickUp manually.

## Future useful views

- Project health.
- Blocked tasks.
- Overdue tasks.
- Owner workload.
- Sprint/release progress.
- Recently changed high-priority items.
