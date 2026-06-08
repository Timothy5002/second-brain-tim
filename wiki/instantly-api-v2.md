---
title: Instantly API v2
tags: [tool, email, sales]
sources:
  - raw/2026-06-08-tim-context-snapshot.md
related: [[outbound-multitouch-automation]], [[lead-research-personalization]]
last_updated: 2026-06-08
---

# Instantly API v2

Instantly API v2 is part of Tim's planned cold-email automation stack.

## Captured intended uses

- Sending cold emails.
- Managing leads.
- Tracking campaign activity.

## Integration concern

Instantly should be treated as an action layer, not the source of all truth. n8n or another system should preserve internal logs and summaries so outreach history remains queryable outside the email platform.

## Open gaps

Add endpoint docs, authentication pattern, rate limits, lead schema, campaign schema, and webhook behavior from primary API documentation.
