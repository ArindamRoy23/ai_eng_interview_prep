# AI Engineering Interview Prep

> Phases and topics are ordered by importance for an AI engineer role — highest priority first.

---

## Phase 1 — LLM Engineering (Highest Priority)

This should become your strongest area.

### 1. Transformer Architecture

#### Topics

- Self-attention
- Multi-head attention
- KV Cache
- Positional embeddings
- RoPE
- Flash Attention
- MQA
- GQA
- MoE

#### Resources

- The Illustrated Transformer
- Karpathy's "Let's Build GPT"
- Jay Alammar
- Sebastian Raschka's *Build a Large Language Model (From Scratch)*

### 2. Inference

#### Topics

- Continuous batching
- KV cache optimization
- vLLM
- Quantization
- Speculative decoding
- Prefix caching
- TensorRT-LLM
- SGLang

#### Resources

- vLLM documentation
- NVIDIA TensorRT-LLM docs
- SGLang documentation

### 3. LLM Training

#### Topics

- SFT
- LoRA
- QLoRA
- PEFT
- Instruction tuning
- RLHF
- DPO
- Preference optimization
- Pretraining

#### Resources

- Hugging Face TRL docs
- Sebastian Raschka's LLM book
- Stanford CS336 (LLMs)

### 4. Tokenization

#### Topics

- BPE
- SentencePiece
- WordPiece
- Vocabulary construction
- Context windows

#### Resources

- Hugging Face Course
- Karpathy tokenizer video

---

## Phase 2 — Retrieval & RAG

Since you've already worked with LightRAG and GraphRAG, go deeper.

#### Topics

- Dense retrieval
- Hybrid retrieval
- Semantic chunking
- Recursive chunking
- Parent-child chunking
- Cross-encoders
- BM25
- Sparse retrieval
- Context compression
- GraphRAG
- Knowledge graphs
- ColBERT

#### Resources

- RAG Techniques (Nir Diamant GitHub)
- LangChain Academy
- Microsoft GraphRAG repository

---

## Phase 3 — AI Agents

This is becoming the differentiator.

#### Topics

- Tool calling
- ReAct
- Agent orchestration
- Planning
- MCP
- Memory
- Multi-agent systems
- Reflection
- Evaluation
- Human approval workflows
- A2A

#### Resources

- Anthropic MCP specification
- Google ADK
- LangGraph
- AutoGen
- OpenAI Agents SDK

---

## Phase 4 — AI System Design (Most Important for Senior Roles)

### Design (most commonly asked)

- Enterprise chatbot
- Document QA
- AI customer support
- Multi-agent workflow
- GraphRAG platform
- Research agent
- AI coding assistant
- Long-context systems
- Voice AI
- ChatGPT

### Understand

- Latency
- Throughput
- Cost optimization
- Scaling
- Caching
- Guardrails
- Evaluation
- Observability
- Rollback

#### Resources

- Gaurav Sen (system design)
- ByteByteGo
- Microsoft AI Architecture Center
- Databricks AI blogs

---

## Phase 5 — Evaluation

This is increasingly common in interviews and aligns with your benchmarking experience.

#### Topics

- RAGAS
- DeepEval
- LLM-as-a-judge
- Offline evaluation
- Online evaluation
- Hallucination metrics
- Benchmarks
- Latency vs quality trade-offs
- Human evaluation

#### Resources

- RAGAS documentation
- DeepEval documentation
- OpenAI Evals

---

## Phase 6 — Machine Learning (Senior Level)

### Deep Learning

#### Topics

- Transformers
- Attention
- Optimization
- Normalization
- Distributed training
- Mixed precision
- LSTM
- RNN
- CNNs

#### Resources

- Stanford CS231n
- Stanford CS25
- *Dive Into Deep Learning*

### Classical ML

#### Topics

- Cross validation
- Regularization
- Feature engineering
- Calibration
- Ensembling
- Bias/variance
- Time series
- Ranking

#### Resources

- *Hands-On Machine Learning* (Aurélien Géron)

---

## Phase 7 — MLOps

#### Topics

- Docker
- Kubernetes
- CI/CD
- MLflow
- Monitoring
- Drift detection
- Canary deployment
- Blue/Green deployment
- Kubeflow
- Airflow
- Feature stores

#### Resources

- Made With ML
- Full Stack Deep Learning

---

## Phase 8 — Core CS & Software Engineering

**Goal:** Clear coding + system design rounds.

### 1. Python (Advanced)

#### Topics

- Asyncio
- Typing
- Dataclasses
- Context managers
- Decorators
- Generators & iterators
- Multiprocessing vs threading
- GIL
- Logging
- Pytest
- Memory management
- Profiling
- Packaging

#### Resources

- *Fluent Python* (Luciano Ramalho)
- ArjanCodes (YouTube)
- mCoding (YouTube)

### 2. Data Structures & Algorithms

Not FAANG-level competitive programming.

**Focus on:**

- HashMaps
- Arrays
- Trees
- Graphs
- BFS/DFS
- Sliding window
- Binary search
- Heap
- Trie
- Dynamic Programming (medium)

#### Resources

- NeetCode 150
- AlgoMonster

### 3. SQL

#### Topics

- Query optimization
- Indexes
- Window functions
- Execution plans
- Partitioning
- Recursive CTE

#### Resources

- LeetCode SQL 50
- *Use The Index, Luke!*

---

## Phase 9 — Distributed Systems

#### Topics

- Load balancing
- Caching
- Sharding
- Replication
- Message queues
- Event-driven architecture
- Idempotency
- CAP theorem
- Consensus

#### Resources

- *Designing Data-Intensive Applications* (Martin Kleppmann)
- ByteByteGo

---

## Phase 10 — Data Engineering

#### Topics

- Data modeling
- Kafka
- Streaming
- Spark
- CDC
- Delta Lake
- Iceberg
- Flink
- Airflow

#### Resources

- Databricks Academy
- Confluent Developer courses

---

## Phase 11 — Cloud

Focus on one provider (AWS is the broadest market), but understand equivalents.

#### Topics

- SageMaker
- ECS/EKS
- Lambda
- S3
- API Gateway
- Load Balancers
- IAM
- VPC
- Cloud Monitoring

#### Resources

- AWS Skill Builder
- AWS workshops
