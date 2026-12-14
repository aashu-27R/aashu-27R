# Hi, I'm Aashritha 👋

MS in Computer Science and Engineering, UC Santa Cruz. Focused on backend systems, ML/AI engineering, and applied NLP/RAG systems.

- 🎓 MS CSE, UC Santa Cruz (2026) · BTech CSE, Guru Ghasidas Vishwavidyalaya (2024)
- 🔭 Currently building agentic AI pipelines, RAG systems, and GPU/systems-level projects
- 📍 Bay Area, CA
- 📫 aasankin@ucsc.edu · [LinkedIn](https://linkedin.com/in/aashritha27)

## Tech Stack

- **Languages:** Python, TypeScript/JavaScript, Java (Spring Boot), C++, Rust, SQL
- **AI/ML:** MCP, RAG pipelines, vector embeddings, LangGraph.js, LangChain, HuggingFace, OpenAI/Anthropic APIs
- **Backend & Infra:** FastAPI, Node.js, React, Docker, AWS, PostgreSQL, Neo4j, Redis, GitHub Actions CI/CD

## Featured Projects

### [Incident Copilot](https://github.com/aashu-27R/incident-copilot)
- Multi agent incident investigation over MCP, with specialist agents for logs, code changes, and runbooks
- Every tool call passes a security gateway with least privilege scopes, human approval bound to the exact call, prompt injection redaction, call budgets, and an audit log
- On 56 synthetic incidents in offline mode, 96.4% correct culprit commit against 39.3% for a naive latest deploy baseline, 87.5% full diagnosis, and 8 of 8 prompt injections flagged
- The repo states the limit clearly. The offline score is a sanity check on synthetic incidents, not a claim about real production accuracy

### [LLM Gateway](https://github.com/aashu-27R/llm-gateway)
- OpenAI and Anthropic compatible gateway that routes each request to a small or frontier model, with a strict cache, circuit breakers and failover, PII redaction, per team budgets, and cost and latency telemetry
- The cache refuses hits when prompts differ by negations, numbers, or entities, so similar looking questions do not get each other's answers
- In a simulated 2,000 request benchmark, routing plus cache cost 59% less than frontier only, with quality 0.904 against 0.915 and 0 false cache hits. Failover took availability from 80.1% to 100% in the chaos test
- Provider quality, latency, and prices in that benchmark are simulation assumptions, and the repo includes a live evaluation path for real models

### [California Legal RAG](https://github.com/aashu-27R/CALIFORNIA-LEGAL-RAG)
- Hybrid RAG pipeline for California legal QA over 480+ document sections
- Neo4j graph (32,453 nodes / 81,173 edges) for citation traversal + vector retrieval
- 85% retrieval accuracy, 95% citation correctness, 99.5% uptime
- Redis caching cut query latency from 2.8s to 1.7s
- Parallelized ingestion cut processing time from 2hrs to 48min

### [PG Life](https://github.com/aashu-27R/pg-life-website)
- Full-stack accommodation platform, 5 backend microservices (Auth, Users, Listings, Bookings, Reviews)
- 100 property listings in PostgreSQL
- 47ms p50 / 148ms p95 latency at 100 concurrent requests
- JWT + RBAC auth, zero failures across a 500-request concurrent login benchmark
- Dockerized with GitHub Actions CI

### [CUDA Tiled Matrix Multiplication](https://github.com/aashu-27R/cuda-tiled-matmul-benchmark)
- Tiled matmul kernel verified on an NVIDIA T4 (Google Colab)
- 703.55 GFLOPS at 1024×1024, 19–24% of cuBLAS throughput
- Profiled with Nsight Compute
- Tested bank-conflict padding as an optimization, documented as a negative result

### [Lung Cancer Detection (CT Scans)](https://github.com/aashu-27R/Lung-cancer-detection-project-)
- CNN classifier on the CLID dataset (MATLAB Deep Learning Toolbox)
- 98.06% binary accuracy, 98.78% sensitivity, 95.24% specificity, 0.9878 F1
- Benchmarked against a 93.20% nearest-centroid baseline

### [SalesSignal](https://github.com/aashu-27R/SalesSignal-Multi-Agent-Sales-Intelligent-System) & [CallIntel](https://github.com/aashu-27R/CallIntel-Multi-Agent-Meeting-Intelligence-System)
- Multi-agent pipelines in TypeScript/LangGraph.js for B2B sales intelligence and sales-call analysis
- Typed shared state across agents, Zod schema validation
- Braintrust eval harnesses (3 scorers, 15 grading checkpoints per build)

## Experience

- **Graduate Student Researcher, AIEA Lab** — UC Santa Cruz (Sep 2024 – Jun 2026)
- **Software Development Intern** — Mars Telecom Systems (May 2023 – Apr 2024)

---
📄 Co-authored BayLearn 2026 abstract on hybrid RAG legal QA systems.
