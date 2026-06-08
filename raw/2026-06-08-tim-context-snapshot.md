# Tim Context Snapshot

This source is a manually compiled seed source for Tim's Obsidian/LLM wiki, derived from long-running assistant context and conversation memory available on 2026-06-08. It is intended as an initial working source, not a final biography. Treat claims here as user-context-derived unless superseded by a primary document in `raw/`.

## Identity and Role

- Preferred name: Tim.
- Full name context used by connected tools: Timothy Spray.
- Current role in user profile: Director of AI Voice Implementation.
- Prior/related titles captured in assistant memory include Emerging Tech Engineer and Director of Emerging Tech at a startup.
- Tim works inside the Consolidated Consulting ecosystem and is closely involved with AI voice, product, automation, and implementation work.

## Core Work Themes

- AI voice implementation and voice-agent prompting.
- n8n workflow automation, especially replacing custom code with native nodes when possible.
- Knowledge-base ingestion pipelines using document parsing, embeddings, and vector stores.
- Customer-service and outbound calling systems using AI callers.
- Product dashboards and manager-facing operational visibility.
- Early-stage product leadership in a startup/venture context.
- Company building around VEGO-CS and related umbrella-company entities.

## Voice and Prompting Preferences

Tim has a standing preference for voice-agent prompts following a verification and appointment bot framework:

- Depth over brevity.
- Human-like tone.
- No narration or parroting.
- One idea per turn.
- Strict loop and transfer rules.
- Normalize variables before using them.
- Speak as an assistant, not as an AI.
- Smooth, natural transfer language.
- Avoid exact scheduling times when the domain requires broad windows.
- Escalate unclear or out-of-policy situations instead of improvising.

Lula-specific rules captured in memory include:

- Scheduling weekdays only.
- Use fixed windows: 8-12, 12-4, 4-8.
- Avoid exact times and weekends.
- Collect three weekday options with one gentle nudge.
- Switch to Spanish only when clearly requested.
- Emergencies or far-future/unavailable requests transfer.
- Do not discuss billing, approvals, or pricing.
- Use phone support line: (913) 444-9295.
- Outside-only jobs can accept “anytime works.”
- Confirm dates with explicit weekday and calendar date.
- Use job_description when verified.
- Escalate unclear multiple requests.
- Use “a licensed Lula pro,” not a named pro.
- Keep text/app notices generic unless enabled.

## n8n and Knowledge Base Work

- Tim uses n8n heavily for workflow automation.
- His boss prefers minimizing custom code and using native n8n modules whenever possible.
- Tim has refactored knowledge-base workflows away from custom code toward built-in nodes after prototype stage.
- Tim has used Gemini 2.5 Pro through direct HTTP requests in n8n to extract text from files.
- Tim has worked with unstructured.io or similar parsing for document processing.
- Tim uses Qdrant vector store integration in n8n, with Recursive Character Text Splitter, Default Data Loader, OpenAI embeddings, and Qdrant Vector Store nodes.
- Tim's KB system is intended to parse incoming emails, extract subject/body/summary, and route files into folders; initially files go into a central dump folder.

## Outreach Automation Work

- Tim has worked on a full multi-touch outreach sequence in n8n.
- Sequence shape: Email 1, Bland Call 1, Email 2, LinkedIn Message, Bland Call 2, Email 3.
- Tim planned to use Switches and Wait nodes for timing and branching.
- Tim planned to log all interactions via AI-powered summaries in structured format.
- Tim stores personalized email templates as Google Docs in a Drive folder called Email Templates, with filenames like email_1, email_2, block_it.
- Tim prepared to integrate Instantly API v2 for cold email sending, lead management, and campaign tracking.

## Voice-Agent Analytics

- Tim tracks and compares performance metrics between human and AI cold calling.
- Metrics include pickup rates, total call durations, and resource usage.
- A remembered call-log dataset had 23,645 rows and 44 columns, including completed, call_length, inbound, and error_message.
- For that dataset, analysis should focus only on January 1-31.

## Projects and Products

- Manager Dashboard: aggregates data from ClickUp and other sources to give managers visibility into product teams and projects.
- ClickUp is already organized with spaces, tiers, color coding, and templates.
- Tim built an n8n flow that aggregates ClickUp task data into one payload and sends structured tasks, projects, and users to a Replit-hosted web app via HTTP POST.
- McMill Financial: Tim prepared a client brief and wanted gaps clearly marked for user input.
- Jetson Orin virtual assistant: Tim planned an assistant that ingests audio recordings captured throughout the day, transfers them when a recording device is plugged in, transcribes them, and indexes them into a vector database.

## Companies and Strategy

- Tim is part of Consolidated Consulting.
- Consolidated Consulting has pitched multiple companies under its umbrella to Y Combinator and later focused on VC and enterprise corporate partnership growth.
- Tim collaborates closely with CEO/founder/developer figures.
- VEGO-CS provides outsourced AI-powered customer service.
- VEGO-CS had one client in memory and was expected to become profitable soon.
- Potential enterprise targets mentioned include Crunch Fitness, Planet Fitness, Comcast, and Spectrum Wireless.
- Revenue scenarios discussed for VEGO-CS ranged from major growth to very large enterprise-scale revenue if corporate contracts succeed.
- Tim may co-lead or have significant ownership/operational responsibility in a product-focused spinout if funded by YC or alternative VCs.
- Tim's long-term trajectory includes becoming a senior product/technology leader, with CPO/CTO-style responsibilities discussed in memory.

## Tools and Platforms

- Bland.ai for AI callers and voice cloning/style work.
- n8n for workflow orchestration.
- Gemini 2.5 Pro for document extraction and generation via HTTP requests.
- OpenAI embeddings for vector-store pipelines.
- Qdrant as vector store.
- Pinecone considered/mentioned as a vector database option.
- unstructured.io or similar for document parsing.
- Instantly API v2 for cold email operations.
- Google Drive/Docs for template storage.
- ClickUp for task/project organization.
- Trello boards for managing project tasks.
- Replit-hosted web app for dashboards.
- Jetson Orin for local/personal assistant hardware.

## Working Style and Preferences

- Tim prefers logic and clarity for work-related responses.
- Tim values practical implementation, not abstract explanation.
- Tim often wants reusable frameworks, system designs, prompts, SOPs, and architecture patterns.
- Tim generally prefers native platform modules over custom code when the workflow has moved beyond prototype stage.
- Tim likes the assistant name Frank.
- Tim benefits from clear assumptions, marked gaps, and direct next actions.
