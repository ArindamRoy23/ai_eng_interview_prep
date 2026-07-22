# Phase: phase-03-ai-agents
Last updated: 2026-07-22
Sessions completed: 1

## Topics Covered
- Agent vs plain LLM vs deterministic workflow — 2026-07-22
- ReAct vs Plan-and-Execute (trade-offs + hybrid) — 2026-07-22
- Tool calling loop + MCP — 2026-07-22
- Multi-agent justification & orchestration (supervisor / handoff / critique) — 2026-07-22
- Short-term vs long-term agent memory — 2026-07-22
- Human-in-the-loop / approval gates for servicing actions — 2026-07-22
- Offline/online agent evaluation (black-box + component) — 2026-07-22

## Strengths
- Clear definition of an agent as a non-predetermined LLM + tool loop with adaptive control flow (Q1, 2026-07-22)
- Good ReAct vs Plan-and-Execute trade-off intuition: cost predictability → P&E, adaptability → ReAct (Q2, 2026-07-22)
- Production multi-agent instincts: access/tool separation, supervisor + child handoffs with confidence threshold, separate critique LLM for quality gating — tied to Livegage experience (Q4, 2026-07-22)
- Memory architecture sketch: session state vs durable store, async memory writer, RAG+rerank retrieve, metadata-filtered ACLs across agents/tenants (Q5, 2026-07-22)
- Correct hard gate: fee posting requires HITL; awareness of framework interrupt/HITL nodes (e.g. LangGraph) (Q6, 2026-07-22)
- Layered evaluation mindset: black-box quality + per-RAG-tool IR metrics + preference for live traces / human-reviewed synthetics (Q7, 2026-07-22)

## Weaknesses
- Blurred deterministic workflows with “LLM as deciding authority”; needed clearer split that workflows own control flow and LLMs sit inside nodes (Q1, 2026-07-22)
- ReAct described as act-think-act and framed as LangChain/LangGraph concepts rather than Reason→Act→Observe and general patterns; skipped locking a mortgage hybrid choice (Q2, 2026-07-22)
- Tool-calling loop incomplete (missing explicit tool_call → execute → tool message → re-invoke); MCP framed mainly as remote “telephone directory” rather than portable client/server protocol + schema/error/idempotency tool design (Q3, 2026-07-22)
- Justified multi-agent partly via hardcoded DAGs (often better as workflows) and “personality”; HITL for irreversible mortgage actions not first-class vs confidence/critique (Q4, 2026-07-22)
- Over-relied on vector LTM for facts; soft on SoR re-reads for mutable loan state, selective write policy, memory prompt-injection, and PII/retention (Q5, 2026-07-22)
- Notice gating via confidence+memory too weak for compliance; thin reviewer packet; anti-bypass via max tool counts only (need DENIED state, approval tickets, idempotency); audit details underspecified (Q6, 2026-07-22)
- Agent eval too RAG-metric-centric (relevancy/faithfulness); conflated LLM confidence gating with deterministic checks; missed refuse-to-optimize-in-isolation metric and concrete fee/notice regression/canary story (Q7, 2026-07-22)

## Recommended Focus for Next Session
- Production HITL state machines: pause/resume, approval tickets, idempotency, anti-bypass, compliance audit packets
- Agent-specific evaluation: trajectory correctness, tool arg accuracy, policy/HITL violation rate, online monitors — not only RAGAS-style judges
- Deeper MCP/tool contracts (schemas, errors, least privilege) and optionally A2A / reflection patterns
- Memory write policies: system-of-record vs LTM; injection and PII controls

## Session Log
### 2026-07-22
- Questions asked:
  - Q1: Agent vs LLM call vs deterministic workflow (+ when to use each)
  - Q2: ReAct vs Plan-and-Execute (mechanics, trade-offs, mortgage scenario)
  - Q3: Tool-calling end-to-end + good tool design + MCP vs hand-rolled tools
  - Q4: Multi-agent justification, orchestration patterns, Livegage split + HITL placement
  - Q5: Short-term / long-term memory design for multi-day servicing agents
  - Q6: HITL for notices and fee posting (gates, pause/resume, anti-bypass, audit)
  - Q7: Offline/online agent evaluation, golden traces, judge vs deterministic vs human
- Candidate performance notes:
  - Strong production multi-agent and trust-boundary thinking; resume experience (Livegage, Dembrane MCP/ADK) came through.
  - Conceptual foundations mostly right; precision gaps on vocabulary (ReAct sequence, MCP, workflow vs agent) and on compliance-grade HITL/eval detail.
  - Escalated from foundations → orchestration → memory/HITL/eval; depth improved when tied to mortgage servicing.
- Updated strengths/weaknesses:
  - Added strengths around adaptive-loop definition, P&E trade-offs, supervisor/critique topology, memory ACL sketch, fee HITL, layered eval.
  - Added weaknesses around workflow/agent blur, ReAct/MCP precision, SoR vs vector memory, HITL bypass/audit, agent-vs-RAG eval metrics.
