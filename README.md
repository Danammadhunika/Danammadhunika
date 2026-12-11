<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Madhunika Danam: AI/ML Engineer" width="100%" />
</picture>

## ✦ About

I build enterprise-grade generative AI systems that solve real business problems. At Northern Trust, I design LLM platforms, RAG architectures, and agentic AI workflows. I'm strongest at end-to-end AI system design—from retrieval pipeline optimization and prompt engineering through production deployment and observability.

## ✦ Selected work

| Project | What it does | Impact | Stack |
|---------|-------------|--------|-------|
| **Webex Contact Center Agent Assist** | Real-time call transcript analysis for 4,000+ agents: summarization, intent detection, topic classification, and contextual guidance | Processed **2.5M** daily events; reduced p95 latency **34%** (920ms → 610ms); improved ungrounded responses **18%** | Python, FastAPI, vLLM, Triton, Kubernetes, pgvector, Redis, Kafka |
| **Northern Trust AI Copilot & RAG Platform** | Enterprise semantic search and AI assistants over **250k+** documents with agentic workflows and function calling | Reduced retrieval time **42%**; improved search accuracy **37%**; automated processes reduced manual effort **34%** | OpenAI APIs, LangChain, LangGraph, FastAPI, Pinecone, Python |
| **AIO Paydown Simulator** | Conversational chat interface for loan repayment modeling and analysis | Serves **100+** end users; eliminated manual financial calculation dependency | Python, RAG, AI agents, n8n |
| **Prompt & Context Engineering Framework** | Systematic approach to LLM response quality and hallucination reduction | Increased response consistency **31%** while minimizing hallucinations | Python, Prompt engineering, LangChain |

<details><summary>Webex Contact Center Agent Assist, in depth</summary>

**The problem**
Cisco's Webex Contact Center needed real-time guidance for agents handling complex calls across 25+ enterprise tenants. Call transcripts arrived as streaming events, but converting them into actionable summaries, intent signals, and contextual recommendations at scale—while keeping inference latency under 650ms—required careful orchestration of multiple models and retrieval systems.

**The approach**
I designed distributed Python and FastAPI services processing **2.5M** conversation and workflow events daily. I reduced latency from 920ms to 610ms by enabling vLLM prefix caching, tuning continuous batching, adding Triton dynamic batching for embeddings and reranking, and trimming retrieved context from eight chunks to four. For guidance retrieval, I built pgvector HNSW search over approved support knowledge, added a cross-encoder reranker, and deployed per-tenant Redis semantic cache with a 22% hit rate. I deployed vLLM and Triton Inference Server on Kubernetes GPU node pools.

**The result**
Built offline and online evaluation pipelines gating model, prompt, and retrieval changes before release, scoring groundedness, summarization quality, and retrieval relevance across **1,500+** labeled scenarios and catching **12+** regressions before production. Ungrounded responses dropped **18%**.

</details>

<details><summary>Northern Trust AI Copilot & RAG Platform, in depth</summary>

**The problem**
Northern Trust needed enterprise-grade AI assistants to help business users find and act on information buried in **250k+** documents. Retrieval had to be accurate, fast, and contextually aware—and the system needed to handle complex workflows where AI agents orchestrate multiple tools and APIs to solve multi-step problems.

**The approach**
I built RAG platforms using vector embeddings, semantic search, and contextual retrieval pipelines with Pinecone. I implemented hybrid search combining dense and sparse retrieval, designed per-tenant knowledge bases, and engineered prompt and context frameworks. I created agentic AI workflows leveraging function calling, tool integration, and workflow orchestration with LangChain and LangGraph. I integrated everything through FastAPI microservices and REST APIs, optimized vector retrieval and prompt execution workflows to lower latency **36%**.

**The result**
Reduced information retrieval time **42%** across business operations and improved search accuracy **37%**. Agentic workflows automated critical processes, reducing manual effort **34%**. The AIO paydown simulator chat interface launched serving **100+** end users.

</details>

## ✦ Experience

| Period | Role | Company | Highlights |
|--------|------|---------|-----------|
| *Feb 2025 – Present* | AI Engineer | Northern Trust | Built RAG platforms processing **250k+** documents; reduced retrieval time **42%** and search accuracy improved **37%**; designed agentic workflows automating processes with **34%** manual effort reduction. |
| *Jan 2022 – Jun 2023* | AI/ML Engineer | Hexaware Technology | Operated agent assist platform for **4,000+** agents across **25+** tenants; reduced p95 inference latency **34%** (920ms → 610ms); built evaluation pipelines catching **12+** regressions before production. |

## ✦ Credentials

- **M.S.** Computer Science and Information Technology, Sacred Heart University, Dec 2024
- **B.Sc.** Mathematics, Statistics and Computer Science, Osmania University, July 2023

## ✦ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,java,go,bash,rust,css,js,fastapi,flask,githubactions,jenkins,docker,kubernetes,git,linux,aws&theme=dark&perline=8" alt="py, java, go, bash, rust, css, js, fastapi, flask, githubactions, jenkins, docker, kubernetes, git, linux, aws" />
</p>

<p align="center"><a href="mailto:madhunika.danam@belvionus.com"><b>Email</b></a> &nbsp;·&nbsp; <a href="https://github.com/Danammadhunika"><b>GitHub</b></a></p>

## ✦ Projects

- [purgedcv](https://github.com/Danammadhunika/purgedcv) — Purged, embargoed walk-forward cross-validation for time series that reports how much of a model's backtested skill was leakage, using a known-zero-signal…
- [docwhisper](https://github.com/Danammadhunika/docwhisper) — Local semantic search over your own documents. Index a folder of PDFs / Markdown / text, search it in plain English, ask it questions — no cloud, no server, no…
- [keeper](https://github.com/Danammadhunika/keeper) — A Kubernetes operator in Go for scheduled, application-consistent backups of PVC workloads, with CSI snapshot and file-copy drivers, retention policies, S3…
- [metricdiff](https://github.com/Danammadhunika/metricdiff) — Diff two snapshots of your metrics and fail the build when something moves too much.
- [plait](https://github.com/Danammadhunika/plait) — A compact declarative infrastructure-as-code engine in Go with an HCL-subset parser, dependency DAG, plan and apply, state locking, crash-safe recovery and…
- [swimring](https://github.com/Danammadhunika/swimring) — A from-scratch Go implementation of SWIM gossip membership with Lifeguard, a consistent-hash ring and a quorum-replicated cache, runnable over UDP or a…
- [minirun](https://github.com/Danammadhunika/minirun) — A minimal OCI-style Linux container runtime in Go that builds containers from namespaces, cgroup v2, overlayfs, pivot_root, capabilities and a self-written…
- [tagvault](https://github.com/Danammadhunika/tagvault) — An industrial process historian in Rust: Sparkplug B MQTT ingest, swinging-door compression with a proven error bound, Gorilla-encoded storage and a crash-safe…
