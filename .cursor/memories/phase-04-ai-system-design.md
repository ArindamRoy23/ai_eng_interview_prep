# Phase: AI System Design
Last updated: 2026-07-29
Sessions completed: 1

## Topics Covered
- Enterprise Document QA — requirements & clarifying questions — 2026-07-29
- RAG ingestion & query pipeline architecture — 2026-07-29
- Multi-tenant isolation & retrieval filter strategies — 2026-07-29
- Cost/latency optimization (caching, ablations, latency budget) — 2026-07-29
- Evaluation, observability & regression gates — 2026-07-29
- On-call incident response & rollback — 2026-07-29

## Strengths
- Strong RAG pipeline fundamentals: correct stage ordering (extract → chunk → embed → index; query → hybrid retrieve → rerank → generate) with practical tooling (Docling, LiteLLM, cross-encoder reranking)
- Good clarifying-question instinct: asked about tenancy scoping, doc types, language, retention/decay before designing
- Hybrid retrieval awareness (dense + sparse) and reranking — shows knowledge beyond naive vector search
- Eval-driven cost optimization mindset: proposed ablations on golden set before shipping changes (skip rerank, smaller embed model, LLM router)
- Multi-tenant cache scoping awareness: bifurcated cache by scope
- Solid offline eval metric selection: groundedness, faithfulness, MRR, precision@k; gate on every release
- Good incident triage segmentation: checks provider health, retrieval vs generation impact, per-subsystem degradation, tenant/team metadata breakdown

## Weaknesses
- Requirements scoping incomplete on first pass: missed ingestion pipeline, citations, access control enforcement, and decomposed latency budget (left vector search as "n seconds")
- Architecture gaps: no async ingestion orchestration (S3 → queue → workers), no auth/RBAC layer, no citation assembly, sparse index location unspecified
- Multi-tenant isolation underspecified: said "tenant from env" (should be JWT claims); missing mandatory pre-filter mechanics, RLS, and concrete code-review checks (cross-tenant integration tests)
- Team-level scoping thin: focused on tenant isolation but didn't fully address Team A vs Team B filtering within same org
- Shared-doc pattern vague: "filter by metadata" without duplicate-metadata vs ACL-table trade-off
- Caching: didn't name semantic cache implementation (Redis + vector index, cosine threshold) or invalidation on doc update
- Latency budget: query embedding estimate too high (1000ms vs typical 50–200ms); missing p50/p99 distinction and streaming TTFT
- Online eval: no sampling strategy for LLM-as-judge at scale; suggested BLEU (poor fit for generative QA); severity levels inverted (Sev-1 should be PII leak, not mild degrade)
- Observability: multi-level logs too vague; missing per-stage tracing fields (embed_ms, retrieve_ms, tokens, cost_usd)
- Regression gate missing deployment ladder: shadow → canary → rollback trigger with numeric thresholds
- On-call response: didn't check midnight ingestion job logs (directly relevant to scenario); mitigation for data issue lacked vector index rollback/revert of bad chunks; "close tomorrow" for PL bug too passive for production incident

## Recommended Focus for Next Session
- Full end-to-end design under time pressure: enterprise chatbot or AI customer support (45-min timed run)
- Deep dive: multi-tenant isolation patterns with concrete DB features (Qdrant collection-per-tenant, mandatory pre-filters, RLS)
- Production ops: deployment ladder (shadow/canary/rollback), incident severity definitions, and vector index snapshot/revert strategies
- Voice AI or multi-agent workflow design (trending 2026 senior topics from curriculum)

## Session Log
### 2026-07-29
- Questions asked:
  1. Design enterprise Document QA — clarifying questions, functional/non-functional requirements, scale assumptions
  2. High-level architecture — ingestion path and query path with components and data stores
  3. Multi-tenant isolation — enforcement at DB/app/code-review level, retrieval filter strategy, shared docs across teams
  4. Cost/latency optimization — caching layers, cost reduction levers, latency budget decomposition
  5. Evaluation & observability — offline golden set, online eval, tracing/alerts, regression gate
  6. On-call incident — 25% faithfulness drop with no deploy; triage, root causes, mitigation, rollback
- Candidate performance notes:
  - Strong on RAG pipeline mechanics and eval-driven optimization thinking
  - Good instinct for multi-tenancy and hybrid retrieval but needs sharper enforcement details
  - Production ops (observability severity, deployment ladder, index rollback) is the main gap vs senior bar
  - First session for this phase; solid foundation to build on with timed full designs
- Updated strengths/weaknesses:
  - Added RAG fundamentals and ablation mindset to strengths
  - Added isolation specifics, observability/deployment ops, and on-call rollback gaps to weaknesses
