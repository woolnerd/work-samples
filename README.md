# Representative Work Samples - Dave Woolner

Selected deployed products, live demonstrations, and sanitized client case studies illustrating customer discovery, full-stack & API integration delivery, human-in-the-loop (HITL) review workflows, and AI-assisted engineering.

---

## 1. Sensible - Consumer AI Safety Product (Discovery -> Production -> Honest Sunset)

- **Landing page:** https://getsensible.app *(pilot closed; removed from the Chrome Web Store and iOS App Store)*
- **Stack:** Chrome Extension (MV3), Safari Web Extension (Xcode/iOS), Next.js, TypeScript, Supabase (Postgres, Edge Functions, Auth), Playwright, Vitest, Sentry

**Problem:** Parents wanted visibility into how their children were using AI chatbots without resorting to invasive full-screen surveillance or complex setup.

**My contribution:**
- Conducted parent interviews to shape the product model. Feedback from early conversations shifted the design from "surveillance" to "alerts with context" and highlighted the primary user request ("Is it on my phone?"), driving a pivot from a Chrome extension to an iOS Safari Web Extension.
- Built a Chrome MV3 extension capturing conversations across six AI platforms with different transport protocols (fetch SSE, XHR, WebSockets), a Next.js parent dashboard (per-child profiles, pairing codes, Block / Full Access / Alerts Only modes, weekly digests), and Supabase Edge Functions combining deterministic keyword checks with AI severity classification.
- Shipped the iOS app through App Store review (Guideline 5.1.1 AI data-sharing consent gate and account deletion with anonymization).
- **AI-assisted development:** Directed coding agents (Claude Code, Codex) across 78 merged PRs (74% AI-coauthored commits) from written specs and issues, verifying core dashboard flows and auth/device boundaries with Playwright E2E and Vitest tests.

**Outcome:** Shipped to the Chrome Web Store and iOS App Store (20 signups, <5 active). Closed the pilot and removed the apps from both stores in Aug 2026 after confirming a structural platform limit: iOS prevents capturing chats inside native AI apps (only Safari web chats), making onboarding too heavy relative to user value. The landing page remains up for waitlist signups.

---

## 2. Cited Document Q&A (RAG) - Live Demo

- **Live demo:** https://rag.getfreetime.ai
- **Code repository:** https://github.com/woolnerd/cited-doc-qa
- **Stack:** Python, FastAPI, Supabase (PostgreSQL + `pgvector`), Gemini embeddings, Cohere Rerank, Claude, OpenRouter, pytest, GitHub Actions, Docker

**Problem:** Built as a live demonstration aimed at Entrepreneurs Through Acquisition (ETA) buyers who needed to query business documents with verifiable source citations rather than ungrounded chat responses.

**My contribution:**
- Designed and built the ingestion and retrieval pipeline: PDF/DOCX/TXT extraction, contextual chunking (400-600 tokens with metadata), Gemini embeddings in `pgvector`, hybrid search (top-30 vector + top-30 Postgres full-text merged with Reciprocal Rank Fusion), Cohere reranking to top 5, and Claude answers with inline source citations and signed document URLs.
- Tuned public demo constraints: added per-session upload isolation, capped retrieval and LLM costs for public access, added timing logs, and moved reranking in-process to cut query latency.
- **AI-assisted development:** Set the architecture and used coding agents for rapid implementation while enforcing automated quality controls: unit, integration, and pytest performance benchmarks, `ruff` + `mypy`, and an 80% coverage gate in GitHub Actions CI.

**Outcome:** Deployed and running on Docker/VPS with automated CI/CD. *(Known gap: offline retrieval-quality evaluation such as recall@k / MRR across vector-only vs. hybrid + rerank is not yet built.)*

---

## 3. Sanitized Case Study: Cross-Account CRM Sync & Ad-Suppression Review Queue

- **Engagement:** Independent client delivery (client names omitted for confidentiality)
- **Stack:** GoHighLevel REST API, n8n, JavaScript, Python, Google Sheets

**Problem:** A multi-brand legal marketing team operated two separate CRM accounts and risked continuing to spend ad budget targeting already-retained or qualified clients across accounts. Automated CRM writes were unsafe because family members and assistants frequently shared phone numbers or email addresses.

**My contribution:**
- Ran stakeholder discovery and audited field/display-value differences across both CRM accounts to reconcile deterministic suppression rules: a candidate required a qualifying pipeline stage, an exact normalized email or phone match in the sister account, and a matching audience category.
- Built daily scheduled account syncs, reciprocal cross-account lookups, deduplication, and no-match logging feeding a structured human review queue.
- **Deterministic rules + HITL judgment:** Intentionally designed the system to produce reviewable recommendations only (never deleting, tagging, setting DND, or mutating CRM records automatically) so operators could verify shared-contact edge cases with full context before taking action.
- **AI-assisted development & handoff:** Used coding agents to generate data-audit scripts, unit-tested matching logic, and workflow JSON from audited schemas; delivered internal and client flow guides and a database review summary to support handoff into a manual proving period.

**Outcome:** Running daily in production. The historical sweep audited 79,162 contact rows across both accounts, and the pipeline has flagged 245 cross-account suppression candidates to date for safe operator review.

---

## 4. Sanitized Case Study: Multi-Service AI Video Pipeline & Client Ops Handoff

- **Engagement:** Independent client delivery (client names omitted for confidentiality)
- **Stack:** Python, GCP (Cloud Functions, Cloud Run, Cloud Scheduler, GCS), AWS Lambda (initial phase), n8n, GoHighLevel, Google Drive, CloudConvert, ElevenLabs, HeyGen, OpenAI, Slack interactive messages

**Problem:** A small real-estate media service manually onboarded clients and produced personalized weekly AI avatar videos across six disconnected tools, causing manual upload checks, stalled jobs, and fragile delivery.

**My contribution:**
- Sole engineer from onboarding requirements through production delivery. Connected six external services across 29 n8n workflows and Python serverless services (initially AWS Lambda, migrated to GCP Cloud Functions and a Cloud Run phrase-captioning service): CRM webhook intake -> duplicate detection -> Google Drive provisioning -> scheduled upload validation -> voice training -> avatar look creation -> weekly script generation and video rendering.
- **Human-in-the-loop QC:** Built an interactive Slack `#internal-qc` workflow with Approve/Reject buttons and a structured rejection-triage form (regenerate script or swap avatar look) feeding back into the job queue before scheduled Friday delivery.
- **AI-assisted development & handoff:** Hand-built the workflow orchestration and used coding agents for Python Cloud Functions, Cloud Run services, and documentation. Authored a complete client-success runbook (every workflow's trigger, schedule, automated actions, manual steps, weekly calendar, and video walkthroughs) plus a next-phase architectural proposal detailing how to replace Google Sheets polling with Postgres, webhooks, and structured retries.

**Outcome:** Supported 5 active agents (up to ~50 videos/week) with automated onboarding checks, human QC, and scheduled weekly delivery, cleanly handed off to the client's operations team.

---

## 5. Media QC Agent - Deterministic Gates, Human Approval & Pre-Registered Evals

- **Code repository:** https://github.com/woolnerd/media-qc-agent
- **Stack:** Python, LLM providers via OpenRouter, browser review UI, CI evals with recorded snapshots

**Problem:** Drawn from lessons running real AI video pipelines (script -> TTS -> avatar video -> captions): catching defects early and repairing only the affected downstream stages without granting an LLM unchecked approval or generation authority.

**My contribution:**
- Designed a layered quality-control architecture: deterministic quality gates run first, and a model only classifies supplied review evidence when no gate finds a defect. The model has no approval or media-generation authority; human approval is bound to an exact immutable repair plan version before any regeneration runs, backed by stable idempotency keys and artifact lineage.
- Scoped repair work to the failure point (for example, redoing video and captions while preserving good script and voice artifacts) and added a browser review UI with fault-injection controls.
- **AI-assisted development & evaluation controls:** Set architecture, invariants (tied directly to automated tests), and Architecture Decision Records (ADRs), and reviewed and merged 33 PRs where coding agents wrote the implementation code across `codex/*` and `claude/*` branches. Ran a pre-registered rules-only baseline evaluation (ADR 0027, 19 held-out synthetic cases): the layered design added no safety failures, cut modeled human review time 34% vs. rules-only, and used 33 model calls vs. 57 for single-shot routing. Replayed acceptance policies across 105 recorded outputs (`grounded-scope-v2` blocked two false passes allowed by `confidence-v1` with no new false blocks).

**Outcome:** Public clean-room architecture and evaluation prototype with recorded snapshots, concurrency tests, and ADRs. *(Known limits stated in the README: synthetic datasets and illustrative gate thresholds; not validated on real production media.)*
