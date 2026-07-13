# Phase: LLM Engineering
Last updated: 2026-07-13
Sessions completed: 1

## Topics Covered
- Self-attention mechanism and O(n²) complexity — 2026-07-13
- KV cache architecture and memory-compute tradeoffs — 2026-07-13
- Multi-Head Attention (MHA) vs Multi-Query Attention (MQA) vs Grouped-Query Attention (GQA) — 2026-07-13
- PagedAttention (vLLM) vs RadixAttention (SGLang) for inference serving — 2026-07-13
- Continuous batching for LLM inference — 2026-07-13
- Speculative decoding (draft model + verification) — 2026-07-13
- Training vs inference parallelism (teacher forcing vs autoregressive) — 2026-07-13
- Quantization techniques (FP16, INT8, FP8, INT4) — 2026-07-13
- Positional encodings: Sinusoidal vs RoPE — 2026-07-13

## Strengths
- Strong understanding of self-attention mechanism: correctly explained Q·K^T operation creates n×n attention matrix, identified this as the source of quadratic complexity
- Correctly identified KV cache purpose: stores past K/V projections to avoid recomputation, trading memory for speed
- Good grasp of memory-compute tradeoff in serving: understood that model_size + KV_cache < GPU_memory constraint, and batch size inversely proportional to context length
- Clear understanding of continuous batching benefits: recognized that LLM autoregressive generation has variable output lengths, making token-level scheduling more critical than for one-shot inference tasks
- Solid intuition on training vs inference: correctly explained that training uses causal masking with full sequence known, while inference must generate token-by-token sequentially

## Weaknesses
- Confused architecture of GQA/MQA: initially thought query vectors were shared across heads, when actually K/V heads are shared by multiple Q heads
- Didn't know that Query vectors are NOT stored in KV cache — only K and V tensors are cached
- Miscalculated KV cache reduction factor: answered "8" instead of "5" for 40 Q heads → 8 KV heads scenario (reduction = 40/8 = 5×, not 8×)
- Unfamiliar with modern serving optimizations: had no knowledge of PagedAttention (memory fragmentation solution) or RadixAttention (prefix caching with radix tree)
- No knowledge of speculative decoding: didn't know the draft model + parallel verification approach for generating multiple tokens per forward pass
- Unfamiliar with RoPE: didn't know how rotary positional embeddings work or their advantages (relative positioning, extrapolation to longer sequences)
- Incomplete understanding of quantization tradeoffs: thought INT4 had "no gain in efficiency" when it actually provides 4× memory reduction and faster inference, with quality tradeoff

## Recommended Focus for Next Session
- LLM training techniques: LoRA, QLoRA, PEFT, instruction tuning, and when to use each
- Inference optimization deep dive: FlashAttention internals, quantization methods (AWQ, GPTQ), mixed precision strategies
- Tokenization: BPE algorithm mechanics, vocabulary construction, SentencePiece vs WordPiece

## Session Log
### 2026-07-13
- Questions asked:
  1. Self-attention mechanism and O(n²) complexity with practical implications
  2. GQA vs MQA vs MHA architecture differences and KV cache size reduction
  3. PagedAttention vs RadixAttention for inference serving
  4. Continuous batching and why it's critical for LLM inference
  5. Speculative decoding approach
  6. Training vs inference parallelism
  7. Quantization (FP16, INT8, FP8, INT4) and tradeoffs
  8. Positional encodings: Sinusoidal vs RoPE
  
- Candidate performance notes:
  - Strong foundation on transformer architecture fundamentals (self-attention, KV cache concept)
  - Good systems thinking about GPU memory constraints in serving
  - Needed clarification on modern attention variants (GQA/MQA) and which components are shared
  - Required explanations for advanced serving techniques (PagedAttention, RadixAttention, speculative decoding)
  - Unfamiliar with RoPE positional encoding details
  - Partial understanding of quantization — knew the concept but missed INT4 practical usage
  
- Updated strengths/weaknesses:
  - Added strengths: self-attention understanding, KV cache tradeoffs, continuous batching intuition, training vs inference distinction
  - Added weaknesses: GQA/MQA architecture confusion, KV cache reduction calculation error, unfamiliarity with modern serving frameworks, speculative decoding, RoPE, and complete quantization tradeoff landscape
    