# 24-Week AI Engineer Roadmap

Oct 30, 2026 · @Arindam

Over 24 weeks (about 9 hours a week) you go from PyTorch fluency to a served, evaluated, load-tested LLM service, and every week ends with one small artifact in a single Git repo.

## How to use this plan

**Weekly rhythm (about 9 hours)**

- 3 h learn: the week's reading, lecture or paper.
- 5 h build: the exercises, always running real code and measuring something.
- 1 h write: a short README or design note in the repo, covering what you built, what you measured, and what surprised you.

**One repo for everything.** Create `ai-eng-roadmap/` with one folder per week (`w01-autograd/`, `w02-dataloaders/` and so on), a shared `results/` folder for benchmark tables and plots, and a `docs/decisions/` folder for short architecture decision records. This repo is your portfolio.

**Three rules**

1. **No week is done without its mini-capstone.** Reading alone does not count.
2. **Respect the stop-point.** Each week lists the point at which you move on, even if the topic is still interesting. The plan only works if you do.
3. **Measure before you explain.** Every performance claim in a write-up needs a number from your own run.

**Hardware and budget**

| Phase | Weeks | Where it runs | Rental needed |
| --- | --- | --- | --- |
| 1. PyTorch fluency | 1-5 | Your RTX 3050 4 GB | None |
| 2. Fine-tuning | 6-9 | 3050 for 0.5B models with QLoRA; free Colab/Kaggle as backup | Optional, 1-2 h |
| 3. CUDA, Triton, inference | 10-15 | 3050 for kernels | Optional |
| 4. Serving and distributed | 16-20 | Rented single GPU, then rented multi-GPU | About 6-10 h single, 2-4 h multi |
| 5. Application and capstone | 21-24 | 3050 or CPU plus a rented GPU for load tests | A few hours |

Budget roughly $30-60 in total on a provider such as RunPod, Lambda or Vast.ai. Prices vary, so check current rates before booking.

**A note on resources.** Titles and authors below are from memory and links are not verified. If a URL has moved, search the title.

**Slack built in.** Weeks 5, 9, 15 and 20 are lighter on purpose. Use them to catch up, not to start new topics.

## Phase 1: PyTorch fluency (Weeks 1-5)

By week 5 you own a 500-line training framework, `mytrain`, that you built one feature at a time and can explain line by line. Each weekly mini-capstone adds a piece.

### Week 1: Autograd and nn.Module internals

- **Resources:** PyTorch docs "Autograd mechanics" and "A Gentle Introduction to torch.autograd"; Edward Yang's blog post "PyTorch internals"; the docs page on extending autograd with `torch.autograd.Function`.
- **Do:** Write Linear, LayerNorm and softmax-cross-entropy as custom `autograd.Function` classes with hand-written backward passes. Verify each with `torch.autograd.gradcheck`. Inspect the `grad_fn` chain of a small model. Register forward and backward hooks that log per-layer activation and gradient norms.
- **Mini-capstone:** `mylayers.py` with three layers that pass gradcheck, plus a hook-based gradient-norm logger running on your nanoGPT.
- **Stop-point:** You can explain what `loss.backward()` does step by step, and the difference between `detach()`, `no_grad()` and `requires_grad_(False)`.

### Week 2: Data pipelines that don't starve the GPU

- **Resources:** PyTorch tutorial "Writing Custom Datasets, DataLoaders and Transforms"; the `torch.utils.data` docs; the PyTorch tutorial on `pin_memory` and `non_blocking`; Hugging Face `datasets` streaming docs.
- **Do:** Build a map-style dataset over a memory-mapped token file (as in nanoGPT) and an iterable, packed-sequence dataset. Benchmark `num_workers`, `pin_memory` and `prefetch_factor`. Use the PyTorch Profiler to show GPU idle time caused by data stalls.
- **Mini-capstone:** `data.py` plus a table of samples per second against worker count, with a three-sentence conclusion.
- **Stop-point:** The data loader is not among the top three costs in your profiled training step, and you can explain why pinned memory speeds up host-to-device copies.

### Week 3: Training-loop engineering

- **Resources:** PyTorch "Automatic Mixed Precision" recipe and notes; the saving and loading checkpoints tutorial; the reproducibility notes; Karpathy's "Let's reproduce GPT-2 (124M)", rewatched with an engineer's eye on accumulation, bf16 and fused AdamW.
- **Do:** Write a `Trainer` with bf16 autocast (the 3050 is Ampere, so bf16 works), gradient accumulation, gradient clipping, warmup plus cosine LR, and seeded runs. Checkpoint model, optimizer, scheduler, RNG state and data position.
- **Mini-capstone:** `mytrain` v0.1 with a test that kills a run at step N, resumes it, and shows the loss curve matches an uninterrupted run.
- **Stop-point:** Resume reproduces the original curve within a small tolerance, and you can say why fp16 needs a grad scaler but bf16 does not.

### Week 4: Memory accounting and profiling

- **Resources:** PyTorch blog "Understanding GPU Memory" (parts 1 and 2); the PyTorch Profiler tutorial; EleutherAI's "Transformer Math 101"; the `torch.utils.checkpoint` docs.
- **Do:** Write a function that predicts peak memory from parameters, gradients, optimizer state and activations. Compare it with `torch.cuda.max_memory_allocated`. Record a memory snapshot and view it in the PyTorch memory visualizer. Turn on activation checkpointing and measure memory saved against time cost. Find the largest batch size that fits in 4 GB.
- **Mini-capstone:** `memory_model.py` that predicts peak memory within about 15% for three configurations, plus an annotated profiler trace listing your top three costs.
- **Stop-point:** Your prediction is within about 15% on all three configs, and you can say where the missing memory went when it isn't.

### Week 5 (lighter): torch.compile, debugging and the Phase 1 capstone

- **Resources:** The `torch.compile` tutorial and troubleshooting docs; Horace He's "Making Deep Learning Go Brrrr From First Principles"; skim the modded-nanogpt repository for practical speed tricks.
- **Do:** Compile your model and measure speedup against compile time. Find a graph break with `torch._dynamo.explain`. Practice debugging: inject a NaN and track it with `set_detect_anomaly`, and fix a deliberate shape, dtype and device bug using hooks.
- **Phase 1 capstone:** `mytrain` v1.0 with AMP, accumulation, clipping, checkpoint and resume, profiling hooks, optional compile and a memory report. Add a README table listing each feature with its measured cost and benefit on your GPU. Then take an older training script of yours, make it resumable and profiled, and make it faster.
- **Stop-point:** The old script runs at least 1.5x faster, and you can justify every change with a profiler number.

## Phase 2: Fine-tuning done rigorously (Weeks 6-9)

By week 9 you have a fine-tune whose gains you can prove with an eval you built first, and you understand LoRA well enough to implement it yourself.

### Week 6: Build the eval harness before touching the model

- **Resources:** Hamel Husain's writing on evals ("Your AI Product Needs Evals" and his evals FAQ); EleutherAI `lm-evaluation-harness` docs; Chip Huyen's *AI Engineering*, the evaluation chapters.
- **Do:** Pick one narrow task (for example structured extraction, classification with explanations, or SQL generation) and a 0.5B-1.5B base model such as a Qwen2.5 or SmolLM2 variant. Assemble 200-500 held-out examples. Write automatic metrics, plus a small manually labelled sample to check that the metrics agree with your own judgment.
- **Mini-capstone:** `eval/` that scores any model on your task and outputs a results table. Run it on the untouched base model and on one prompted baseline.
- **Stop-point:** You have a baseline number you trust and have confirmed that the metric correlates with human judgment on at least 30 examples.

### Week 7: LoRA from scratch

- **Resources:** The LoRA paper (Hu et al., 2021); Sebastian Raschka's LoRA walk-throughs; Hugging Face PEFT docs for later comparison.
- **Do:** Implement a `LoRALinear` module and inject it into a small GPT (your own from Phase 1) and then into a Hugging Face model. Write merge and unmerge. Count trainable parameters and verify that the merged model matches the unmerged output. Then train it on your task using `mytrain`.
- **Mini-capstone:** `lora.py` (about 100 lines) with tests for parameter counts, merge correctness and a gradient-flow check.
- **Stop-point:** Your implementation gives results close to the PEFT library's on the same config, and you can explain what rank and alpha scale.

### Week 8: QLoRA and ablations on the 3050

- **Resources:** The QLoRA paper (Dettmers et al., 2023); the `bitsandbytes` docs; Thinking Machines' "LoRA Without Regret" and the paper "LoRA Learns Less and Forgets Less"; PEFT's QLoRA guide.
- **Do:** Fine-tune your model with 4-bit QLoRA within 4 GB (use a short sequence length, small micro-batch and gradient accumulation; if the model still doesn't fit, use free Colab or Kaggle). Run ablations on rank, target modules and learning rate, one change at a time. Log memory, tokens per second and eval score.
- **Mini-capstone:** An ablation table with at least six runs and a short paragraph on what mattered most.
- **Stop-point:** You can state which two settings moved your eval score the most, with run IDs as evidence.

### Week 9 (lighter): Failure analysis and the Phase 2 capstone

- **Resources:** Your own eval outputs; Hamel Husain's error-analysis guidance; the DPO paper only if you want an optional extension.
- **Do:** Read 50 failures by hand and group them into categories. Check for overfitting, data leakage and regressions on general ability (run a few general benchmarks on the tuned model against the base). Decide whether the data, the model or the prompt is the bottleneck.
- **Phase 2 capstone:** A fine-tuning report with the before and after table, the ablation table, a failure taxonomy with counts, and one recommended next experiment. Publish the adapter and the eval code in your repo.
- **Stop-point:** Someone else can rerun your eval and get your numbers, and your report says honestly where the tuned model is worse than the base.

## Phase 3: CUDA, Triton and inference internals (Weeks 10-15)

By week 15 you can classify any GPU kernel as compute-, memory- or launch-bound, write simple kernels in CUDA and Triton, and predict how fast a model decodes from first principles. Your RTX 3050 is enough for all of it.

### Week 10: GPU architecture and your first kernels

- **Resources:** *Programming Massively Parallel Processors* (PMPP, 4th ed.) chapters 1-3; Stanford CS149 lectures on GPU architecture and CUDA; the CUDA C++ Programming Guide as reference; the GPU MODE lecture series (search "GPU MODE lectures") for the first few sessions.
- **Do:** Install the CUDA toolkit on Linux or WSL2. Query your device properties (SM count, memory bandwidth, warp size). Write vector add and an elementwise GELU kernel. Time them with CUDA events and compute effective bandwidth in GB/s.
- **Mini-capstone:** `vecadd.cu` and `gelu.cu` with correctness checks against PyTorch and a bandwidth number compared with your card's theoretical peak.
- **Stop-point:** Vector add reaches roughly 70-80% of theoretical bandwidth, and you can explain threads, blocks, warps and grids without notes.

### Week 11: Memory hierarchy and tiled matrix multiplication

- **Resources:** PMPP chapters 4-5; Simon Boehm's blog post "How to Optimize a CUDA Matmul Kernel"; the Nsight Compute documentation.
- **Do:** Write three GEMM kernels: naive, coalesced and shared-memory tiled. Compare each with `torch.matmul` (cuBLAS). Open each in Nsight Compute and note memory throughput, achieved occupancy and the warp stall reasons.
- **Mini-capstone:** `gemm/` with a table of GFLOP/s per kernel version across matrix sizes.
- **Stop-point:** The tiled kernel is several times faster than the naive one and you can say exactly why. Do not try to match cuBLAS; that is a rabbit hole.

### Week 12: Reductions, softmax and RMSNorm

- **Resources:** PMPP chapter 10 (reduction) and the sections on warp-level primitives; Nsight Compute's roofline view.
- **Do:** Write a parallel reduction using shared memory and then warp shuffles. Build softmax and a fused RMSNorm kernel. Compare each with PyTorch eager, which runs several separate kernels for the same work.
- **Mini-capstone:** The **kernel performance lab report**: one table with every kernel, its time, effective bandwidth or FLOP/s, and a classification of compute-bound, memory-bound or launch-bound with the evidence for it.
- **Stop-point:** You can explain why fusing RMSNorm helps (fewer memory round trips) and why a tiny kernel can be limited by launch overhead.

### Week 13: Triton and FlashAttention

- **Resources:** The official Triton tutorials (vector add, fused softmax, matrix multiplication, fused attention); the FlashAttention paper (Dao et al., 2022); GPU MODE sessions on Triton.
- **Do:** Reimplement vector add, fused softmax and RMSNorm in Triton. Benchmark them against your CUDA versions, PyTorch eager and `torch.compile`. Work through the fused-attention tutorial and sketch how tiling and the online softmax avoid materializing the full attention matrix.
- **Mini-capstone:** `triton_kernels/` with benchmarks, plus your Triton RMSNorm swapped into your GPT, with end-to-end step time measured before and after.
- **Stop-point:** You can explain FlashAttention on a whiteboard in five minutes, and you know when writing a custom kernel is worth it versus trusting `torch.compile`.

### Week 14: Inference internals

- **Resources:** Kipply's blog post "Transformer Inference Arithmetic"; the PagedAttention paper (Kwon et al., 2023, vLLM); the Orca paper on continuous batching; Lilian Weng's post "Large Transformer Model Inference Optimization".
- **Do:** Add a KV cache to your GPT and measure decoding with and without it. Separate prefill time from per-token decode time. Work out the arithmetic intensity of decode and your card's bandwidth-limited ceiling, then compare with measured tokens per second. Try 8-bit or 4-bit weights and measure the speed and quality change.
- **Mini-capstone:** A table of tokens per second against context length, with a predicted-versus-measured column for decode speed.
- **Stop-point:** You can predict decode tokens per second from memory bandwidth and model size to within about 30%, and you can say why decode is memory-bound while prefill is compute-bound.

### Week 15 (lighter): Scheduler simulator and the Phase 3 capstone

- **Resources:** The vLLM paper and blog on continuous batching and PagedAttention; vLLM's docs on scheduling.
- **Do:** Write a Python discrete-event simulator. Requests arrive as a Poisson process with sampled prompt and output lengths. Model a KV-cache memory budget in blocks. Implement static batching and continuous batching. Calibrate step times using your Week 14 measurements.
- **Phase 3 capstone:** `sched_sim/` with plots of throughput and p95 time-to-first-token against arrival rate for both policies, plus the kernel lab report from Week 12 polished into a README.
- **Stop-point:** The simulator shows continuous batching beating static batching when output lengths vary, and you can point to the arrival rate where latency starts climbing sharply.

## Phase 4: Serving and distributed compute (Weeks 16-20)

By week 20 you can answer "how many GPUs do I need for this workload and latency target?" with measured numbers, and you know what fails when a serving system is distributed. This is the phase that needs rented GPUs; plan the sessions so each one has a written checklist and you shut the instance down when you finish.

### Week 16: Run vLLM and benchmark it honestly

- **Resources:** vLLM documentation (quickstart, `vllm serve`, benchmarking tools such as `vllm bench serve`, and the metrics page); your Week 15 simulator.
- **Do:** Serve a model on a single rented GPU (a 7B-8B model on a 24 GB card works well). Sweep concurrency, prompt length and output length. Record time-to-first-token (TTFT), inter-token latency (ITL), throughput and GPU memory. Then change `max_num_seqs`, `max_num_batched_tokens` and `gpu_memory_utilization` one at a time.
- **Mini-capstone:** A results table and plots, plus a short note on how closely your Week 15 simulator predicted the real shape of the curves.
- **Stop-point:** You can point to the saturation concurrency, say which setting moved it, and explain the gap between simulator and reality.

### Week 17: A gateway with admission control

- **Resources:** The Google SRE book chapters on service level objectives and on handling overload (free online); Little's Law (any short explainer); FastAPI and `asyncio` docs for streaming responses.
- **Do:** Build a gateway in front of one or two vLLM instances. Give it a bounded queue, a per-request timeout, admission control that returns HTTP 429 when the queue is full, a streaming proxy, and Prometheus-style metrics. Load test with an open-loop generator (requests arrive on a schedule regardless of responses), not a closed loop.
- **Mini-capstone:** `gateway/` plus load-test results at roughly 0.5x, 1x and 1.5x of measured capacity.
- **Stop-point:** At 1.5x capacity your system rejects fast and keeps latency for accepted requests bounded, instead of letting every request get slow.

### Week 18: Distributed-systems essentials, applied to your gateway

- **Resources:** *Designing Data-Intensive Applications* chapters 1, 5, 6, 8 and 9 (the second edition if you can get it); MIT 6.5840 lectures on RPC and fault tolerance, and the overview lectures on replication and Raft (watch them, skip the labs).
- **Do:** Add idempotency keys and retries with backoff to the gateway. Run failure experiments while under load: kill a vLLM replica mid-stream, restart the gateway, add network delay. Write down what each failure does to in-flight and queued requests.
- **Mini-capstone:** `docs/decisions/failure-modes.md`, a table of failure, observed behavior, and fix, backed by your kill-test results.
- **Stop-point:** You can explain why exactly-once delivery is hard, how timeouts, retries and idempotency interact, and what your gateway does and does not guarantee.

### Week 19: Parallelism, collectives and a multi-GPU session

- **Resources:** Hugging Face "The Ultra-Scale Playbook"; the communication chapters of "How to Scale Your Model" (JAX scaling book); PyTorch DDP and FSDP tutorials; the ZeRO paper (Rajbhandari et al., 2020); the Megatron-LM paper (Shoeybi et al., 2019); the `nccl-tests` repository.
- **Do:** Build a spreadsheet or notebook cost model for data, tensor and pipeline parallelism: all-reduce time, per-layer tensor-parallel communication, pipeline bubble and checkpoint size and write time. Then rent a 2-4 GPU machine for 2-4 hours. Run `nccl-tests` all-reduce, then run `mytrain` under `torchrun` with DDP and FSDP on a 100M-300M parameter GPT and record scaling efficiency.
- **Mini-capstone:** A scaling table of predicted versus measured step time for 1, 2 and 4 GPUs.
- **Stop-point:** Your cost model is within roughly 25% of measurement, and you can say when you would choose DDP, FSDP or tensor parallelism and why.

### Week 20 (lighter): Phase 4 capstone, the capacity analysis

- **Resources:** Your own Week 16-19 data; the vLLM docs on tensor parallel and data parallel deployment.
- **Do:** On a rented multi-GPU machine, compare three setups for one workload: a single replica, two independent replicas behind your gateway, and tensor parallelism across two GPUs. Use a model that fits on one GPU, so the cost of tensor-parallel communication is visible. Record TTFT, ITL, throughput, memory and estimated cost per request.
- **Phase 4 capstone:** A two-page capacity analysis answering "given this SLO and traffic pattern, how many GPUs, and which layout?", with the measured table, a simple formula, and a stated assumption list.
- **Stop-point:** You can explain when adding replicas beats adding tensor-parallel GPUs, and which of your assumptions would change the answer most.

## Phase 5: Application layer and final capstone (Weeks 21-24)

By week 24 you have a working multi-tenant LLM serving prototype, an evaluated application running on it, and a design document you can defend in a review. The first two weeks cover the layer most AI engineer roles hire for; the last two tie the whole stack together.

### Week 21: Retrieval-augmented generation with real retrieval metrics

- **Resources:** Chip Huyen's *AI Engineering*, the RAG and agents chapters; Anthropic's "Contextual Retrieval" post; the `sentence-transformers` docs; FAISS or pgvector docs; a BM25 library such as `rank_bm25`.
- **Do:** Build a RAG system over a document set you care about (for example the docs of a library you use). Compare three setups: fixed-size chunks with dense retrieval, structure-aware chunks, and hybrid BM25 plus dense retrieval with a reranker. Write 50-100 questions with known source passages.
- **Mini-capstone:** `rag/` with a table of recall@k and answer-faithfulness scores for the three setups.
- **Stop-point:** You can show with numbers which change improved retrieval, and which "improvements" did nothing.

### Week 22: Agents, evals and observability

- **Resources:** Anthropic's "Building effective agents"; Hamel Husain's writing on evals; OpenTelemetry docs plus either Langfuse or Arize Phoenix for tracing.
- **Do:** Write a tool-calling loop without an agent framework: two or three tools, a step limit, error handling and full trace logging. Track tokens and cost per task. Build a regression eval set and run it automatically in CI (GitHub Actions) on every change to prompts or models.
- **Mini-capstone:** An agent with traces, plus an eval suite that reports pass rate, latency and cost per task.
- **Stop-point:** Any prompt or model change gets an automatic before-and-after score, and you can read a trace to find where a failed task went wrong.

### Week 23: Capstone RFC and prototype

- **Resources:** Your own Weeks 15-20 artifacts; Google SRE book chapter on SLOs; a design-doc template (the structure is listed under Week 24).
- **Do:** Days 1-2: write the RFC for a **multi-tenant LLM serving platform**: requirements, workload model, SLOs, and at least two competing designs. Days 3-5: extend your Week 17 gateway with per-tenant rate limits and quotas, priority queues, routing across replicas, and per-tenant metrics. Use your Week 21-22 application as one of the clients.
- **Mini-capstone:** The RFC and a prototype that serves two tenants with different limits.
- **Stop-point:** Scope discipline: if a feature isn't needed to demonstrate your capacity, isolation or failure story, cut it. Measurement matters more than features.

### Week 24: Load tests, failure injection and the design review

- **Resources:** Your RFC; the SRE book chapters on postmortems and incident response, as a model for writing up failures.
- **Do:** Load test the platform with a mixed workload. Show that one noisy tenant cannot starve another. Kill a replica, restart the gateway and overload the system, then record recovery behavior. Compute cost per request. Write the final document and present it, even if only to a friend or a recorded video.
- **Final capstone deliverable:** A design document with these sections:
  1. Problem, requirements and non-goals
  2. Workload assumptions and SLOs
  3. Capacity and cost model
  4. Architecture and interfaces
  5. Data flow and control flow
  6. Failure modes and recovery
  7. Observability and operations
  8. Alternatives considered and rejected
  9. Benchmarks and evidence
  10. Rollout and rollback plan
- **Stop-point:** You can present it in 20 minutes, and defend at least three trade-offs with your own measured numbers.

## Depth limits, checklist and what to cut

The three topics you asked about are bottomless, so each has a ceiling. When you reach it, move on.

| Topic | Go this deep | Stop before |
| --- | --- | --- |
| CUDA and GPU programming | Write and profile vector add, tiled GEMM, reduction and RMSNorm; redo some in Triton; explain FlashAttention | Beating cuBLAS, tensor-core programming, CUTLASS |
| Distributed compute | Cost models for DP, TP, PP and FSDP; one real multi-GPU run; NCCL all-reduce numbers | Implementing NCCL, writing your own parallelism library |
| System design | Gateway with admission control, failure experiments, capacity model, one design doc | Memorizing interview templates; building a production platform |

### Portfolio checklist

- [ ] `mytrain`: training framework with AMP, resume, profiling and memory report (Week 5)
- [ ] Fine-tuning report with eval harness, LoRA from scratch and ablations (Week 9)
- [ ] Kernel performance lab in CUDA and Triton (Weeks 12-13)
- [ ] KV-cache decode study and scheduler simulator (Weeks 14-15)
- [ ] vLLM benchmark and gateway with overload and failure tests (Weeks 16-18)
- [ ] Multi-GPU scaling table and capacity analysis (Weeks 19-20)
- [ ] RAG and agent project with automated evals (Weeks 21-22)
- [ ] Capstone: multi-tenant serving prototype and design document (Weeks 23-24)

### If you fall behind

Cut in this order, and never cut the mini-capstones themselves:

1. Optional readings (papers beyond the one named each week).
2. Week 13's Triton fused-attention tutorial.
3. The FSDP half of Week 19 (keep DDP and the cost model).
4. Week 22's CI integration (keep the eval suite).

If a week overruns, take the next lighter week (5, 9, 15 or 20) as extra time rather than rushing the following phase.

### After week 24

Pick the one layer you enjoyed most and go deeper: distributed training (FSDP, ZeRO, checkpointing at scale), GPU performance (FlashAttention internals, CUTLASS), or production serving (Kubernetes scheduling, multi-region reliability, GPU cost economics). This plan builds technical depth and a portfolio. Seniority beyond that comes from owning real systems at work, so look for chances to apply these skills on the job.
