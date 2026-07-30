# Phase: Evaluation
Last updated: 2026-07-31
Sessions completed: 1

## Topics Covered
- Offline vs online RAG evaluation layers — 2026-07-31
- Retrieval/rerank metrics (MRR, Precision@k, Hit Rate) vs generation metrics — 2026-07-31
- RAGAS faithfulness & answer relevancy (mechanics + failure modes) — 2026-07-31
- Diagnosing high faithfulness/relevancy with wrong answers — 2026-07-31
- Offline golden-set design for mortgage/policy compliance RAG — 2026-07-31
- LLM-as-judge trustworthiness (rubric, calibration, biases) — 2026-07-31
- Agentic trajectory evaluation (tools, order, handoffs, loops) — 2026-07-31
- Offline trajectory asserts vs online agent success metrics (payment deferral workflow) — 2026-07-31

## Strengths
- Structures RAG eval as offline/online with retrieval vs generation split; strong production online signals (thumbs, behavior, KL on query dist, A/B ablation) — Q1
- Domain-aware golden-set design for regulated RAG: time-versioned policy truth, multi-hop, servicer-specific cases, PII red-teaming in CI — Q4
- Excellent agent trajectory framing (“execution policy acceptable”), including tool args/order, read-before-write, approval-before-execute, handoff state loss, retry storms — Q6
- Concrete multi-step deferral workflow with hybrid LLM-judge + deterministic trajectory compare; solid online agent ops metrics — Q7

## Weaknesses
- Generation metrics thin/overlapping (faithfulness ≈ groundedness); underused answer relevance, context precision/recall, and answer correctness — Q1–Q2
- RAGAS under-the-hood imprecise (relevancy ≠ same claim check as faithfulness; faithfulness is vs retrieved context only) — Q2
- Over-concludes “LLM OK” from high faithfulness; dirty-data remediation jumped to embedding/reranker before source-of-truth/versioning/reindex — Q3
- For compliance, ranked response Acc/Prec as nice-to-have instead of MUST release gate; skipped judge calibration & explicit CI blockers when asked — Q4
- LLM-as-judge answer weak: conflated rubric with dataset coverage; proposed BLEU for calibration; missed position/verbosity/self-preference biases and human-agreement metrics (κ/Spearman) — Q5

## Recommended Focus for Next Session
- LLM-as-judge deep dive: rubric writing, human calibration (κ/correlation), bias mitigations, when judges must not gate releases
- RAGAS / DeepEval metric internals + “faithful but wrong” eval design (correctness, citation accuracy, policy versioning)
- CI release gates for RAG/agents: mandatory metrics, thresholds, and SME spot-check policy for compliance changes

## Session Log
### 2026-07-31
- Questions asked:
  1. Design eval layers for production RAG (offline/online, retrieval vs generation)
  2. RAGAS faithfulness & answer relevancy mechanics + distrust/failure modes
  3. Diagnose high faithfulness/relevancy but wrong policy answers
  4. Offline golden set + scoring + CI gates for mortgage policy Q&A
  5. Make LLM judge trustworthy for policy correctness in CI
  6. Evaluate multi-agent systems (trajectory vs final answer)
  7. Concrete payment-deferral workflow: offline asserts, online metrics, offline/online miss asymmetry
- Candidate performance notes:
  - Strong systems/ops and agent-eval depth; resume-aligned examples (RAGAS, multi-agent servicing) used effectively late session.
  - Weaker on metric internals and judge calibration; correctness underweighted vs grounding early on.
  - Improved when given concrete workflow prompt; Q6–Q7 clearly above Q5.
- Updated strengths/weaknesses:
  - Added strengths on online RAG ops, compliance golden-set principles, and agent trajectory eval.
  - Added weaknesses on faithfulness≠correctness, RAGAS mechanics, and LLM-as-judge calibration/biases.
