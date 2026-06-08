---
title: Minimize Custom Code
tags: [principle, automation, engineering]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[n8n-workflow-architecture]], [[knowledge-base-pipeline]], [[manager-dashboard]]
last_updated: 2026-06-08
---

# Minimize Custom Code

Minimizing custom code is a standing implementation preference in Tim's work context, especially once a system moves beyond prototype stage.

## Why it matters

Native platform modules are easier for the broader team to inspect, maintain, and modify. They reduce dependency on one developer's hidden logic.

## Practical rule

Use custom code when:

- The native node cannot express the transformation.
- A small function replaces a large, fragile node chain.
- Deterministic validation or parsing is required.

Avoid custom code when:

- A built-in node can perform the same operation clearly.
- The code only hides simple field mapping.
- The workflow will be handed off to non-developer operators.

## Review checklist

For each Code node, ask:

1. What exact problem does it solve?
2. Is there a native node replacement?
3. Are inputs and outputs documented?
4. Does failure produce useful information?
