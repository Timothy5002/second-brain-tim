# Tim Second Brain

Obsidian/LLM wiki for Tim’s work context, initialized with the Karpathy-style LLM wiki pattern.

## Structure

- `CLAUDE.md` — full operating schema for Claude-style agents.
- `AGENTS.md` — minimal mirror for other agents.
- `raw/` — immutable source documents. Read only.
- `wiki/` — synthesized markdown pages owned by the AI/wiki workflow.
- `wiki/index.md` — routing table and catalog.
- `wiki/log.md` — append-only operation log.

## Current status

The initial vault is seeded from a memory-derived source snapshot at `raw/2026-06-08-tim-context-snapshot.md`. It focuses on work-relevant second-brain material: AI voice implementation, n8n, VEGO-CS, knowledge-base pipelines, outreach automation, dashboards, strategy, and operating principles.

## Next best step

Add primary source files into `raw/` — current prompts, n8n exports, project specs, dashboard schemas, client briefs, and strategy docs — then ingest them into the wiki so the pages become more grounded and current.
