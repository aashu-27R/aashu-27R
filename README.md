# Hi, I'm Aashritha 👋

MS in Computer Science and Engineering, UC Santa Cruz. Focused on backend systems, ML/AI engineering, and applied NLP/RAG systems.

- 🎓 MS CSE, UC Santa Cruz (2026) · BTech CSE, Guru Ghasidas Vishwavidyalaya (2024)
- 🔭 Currently building agentic AI pipelines, RAG systems, and GPU/systems-level projects
- 📍 Bay Area, CA
- 📫 aasankin@ucsc.edu · [LinkedIn](https://linkedin.com/in/aashritha27)

## Tech Stack

- **Languages:** Python, TypeScript/JavaScript, Java (Spring Boot), C++, Rust, SQL
- **AI/ML:** RAG pipelines, vector embeddings, LangGraph.js, LangChain, HuggingFace, OpenAI/Anthropic APIs
- **Backend & Infra:** Node.js, React, Docker, AWS, PostgreSQL, Neo4j, Redis, GitHub Actions CI/CD

## Featured Projects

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

### CUDA Tiled Matrix Multiplication
- Tiled matmul kernel verified on an NVIDIA T4 (Google Colab)
- 703.55 GFLOPS at 1024×1024, 19–24% of cuBLAS throughput
- Profiled with Nsight Compute
- Tested bank-conflict padding as an optimization, documented as a negative result

### [Lung Cancer Detection (CT Scans)](https://github.com/aashu-27R/Lung-cancer-detection-project-)
- CNN classifier on the CLID dataset (MATLAB Deep Learning Toolbox)
- 98.06% binary accuracy, 98.78% sensitivity, 95.24% specificity, 0.9878 F1
- Benchmarked against a 93.20% nearest-centroid baseline

### SalesSignal & CallIntel
- Multi-agent pipelines in TypeScript/LangGraph.js for B2B sales intelligence and sales-call analysis
- Typed shared state across agents, Zod schema validation
- Braintrust eval harnesses (3 scorers, 15 grading checkpoints per build)

## Experience

- **Graduate Student Researcher, AIEA Lab** — UC Santa Cruz (Sep 2024 – Jun 2026)
- **Software Development Intern** — Mars Telecom Systems (May 2023 – Apr 2024)

---
📄 Co-authored BayLearn 2026 abstract on hybrid RAG legal QA systems.
