# Phase: phase-02-retrieval-rag
Last updated: 2026-07-17
Sessions completed: 1

## Topics Covered
- Hybrid retrieval (dense vs sparse, fusion, reranking role) — 2026-07-17
- Chunking strategies (fixed, recursive/structure-aware, semantic, parent–child) — 2026-07-17
- GraphRAG vs hybrid+rerank trade-offs — 2026-07-17
- Agentic / iterative retrieval for multi-hop — 2026-07-17
- Layered RAG debugging (retrieval vs rerank vs generation; RAGAS vs prod) — 2026-07-17
- BM25 + Reciprocal Rank Fusion (RRF) — 2026-07-17
- Cross-encoder vs bi-encoder reranking funnel — 2026-07-17

## Strengths
- High-level production instincts: GraphRAG index/maintenance cost, hard stops on agent tool loops, overlap for fixed-size chunking — 2026-07-17
- Correct that cross-encoders are too expensive for first-stage full-corpus scoring — 2026-07-17
- Recognizes offline eval can diverge from user experience (RAGAS vs prod) at a high level — 2026-07-17

## Weaknesses
- Confused parent–child (retrieve-small/generate-large) with multi-header structure-aware splitting — 2026-07-17
- Overclaimed GraphRAG always beats standard retrieval; use case framed as “long unordered text” instead of multi-hop / relational / corpus sensemaking — 2026-07-17
- Agentic RAG underspecified: “maximize search” instead of adaptive sufficiency; missing decompose/grade/dedupe/rerank/latency budget details — 2026-07-17
- Debug answers defaulted to LLM-as-judge for every layer; missing recall@k / nDCG / faithfulness separation and concrete per-layer fixes — 2026-07-17
- Did not know BM25 mechanics or why RRF beats raw weighted score fusion — 2026-07-17
- Cross-encoder accuracy reason incomplete (missed joint cross-attention vs independent bi-encoder embeddings) — 2026-07-17

## Recommended Focus for Next Session
- Drill BM25 + hybrid + RRF until fluent (whiteboard: sparse vs dense failure modes, fuse ranks not raw scores)
- Parent–child and two-stage retrieve→rerank→generate with precise vocabulary (bi-encoder vs cross-encoder)
- GraphRAG decision framework with concrete query examples; agentic loop with stop conditions and context-bloat controls
- Retrieval eval metrics (recall@k, MRR, nDCG) layered with RAGAS faithfulness — resume-tie to Dembrane LightRAG/RAGAS

## Session Log
### 2026-07-17
- Questions asked:
  1. When pure dense fails; design hybrid retrieval + fusion + what rerank fixes
  2. Compare fixed / recursive / semantic / parent–child chunking
  3. When GraphRAG over hybrid+rerank (resume: LightRAG/GraphRAG)
  4. Agentic iterative retrieval for multi-hop without full GraphRAG
  5. Systematic debug when RAGAS strong but users unhappy
  6. BM25 + RRF (candidate: DK)
  7. Cross-encoder vs bi-encoder (why accurate; why not first-stage)
- Candidate performance notes:
  - Conceptual architecture OK; terminology and mechanisms weak for a senior RAG round.
  - Strongest on cost/scale intuition; weakest on IR fundamentals (BM25/RRF) and precise failure localization.
  - Resume GraphRAG experience did not translate into a crisp “when yes / when no” interview answer.
- Updated strengths/weaknesses:
  - Added strengths on cost awareness and first-stage scaling; added weaknesses on sparse/dense, parent–child, GraphRAG overclaim, agentic detail, layered metrics, BM25/RRF, cross-encoder joint attention.
