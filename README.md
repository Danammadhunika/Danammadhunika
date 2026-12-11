<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Madhunika Danam: AI/ML Engineer" width="100%" />
</picture>

## ✦ About

I build generative AI systems and LLM platforms for enterprise. At Northern Trust, I ship RAG pipelines, agentic AI workflows, and semantic search solutions that handle hundreds of thousands of documents and serve thousands of users.

## ✦ Selected work

| Project | What it does | Impact | Stack |
|---------|-------------|--------|-------|
| Webex Contact Center Agent Assist | Real-time call transcript analysis for 4,000+ agents: summarization, intent detection, topic classification, and contextual guidance | Processed **2.5M** daily events; reduced p95 latency **34%**; caught **12+** regressions before production | PySpark, Kafka, FastAPI, vLLM, Triton, Kubernetes, pgvector, Redis |
| Northern Trust AI Copilot & RAG Platform | Enterprise-grade AI assistants and semantic search over **250k+** documents with vector embeddings, hybrid search, and knowledge retrieval | **42%** faster information retrieval; **37%** improved search accuracy; **100+** end users | OpenAI APIs, LangChain, LangGraph, FastAPI, Pinecone, Python |
| AI Job Search & Application Agent | Automated workflow retrieving job postings, evaluating fit against resume, and generating application content | Built centralized tracking with **100+** automated tests | Python, Claude API, Adzuna API, SQLAlchemy, SQLite, Pydantic, PyTest |
| AI-Powered Resume Analyzer | Document processing pipeline comparing resumes to job descriptions with ATS match scores and improvement recommendations | Structured prompt workflows for consistent analysis from upload through recommendations | Python, FastAPI, Claude API, Pydantic, pdfplumber |

<details><summary>Webex Contact Center Agent Assist, in depth</summary>

**The problem**
Agents needed real-time guidance during calls: summaries of conversation flow, detected customer intent, topic classification, and next-best actions. The platform had to process streaming transcripts at scale—**2.5M** events daily across 25+ enterprise tenants.

**The approach**
I designed distributed Python and FastAPI services to handle call volume reliably. I reduced inference latency from 920ms to 610ms (**34%**) using vLLM, Triton, and context optimization. I built offline and online evaluation pipelines scoring groundedness, summarization quality, and retrieval relevance across **1,500+** labeled scenarios.

**The result**
The system caught **12+** regressions before production. I designed agent guidance retrieval using pgvector HNSW search, a cross-encoder reranker, and per-tenant Redis semantic cache with a **22%** hit rate, reducing ungrounded responses by **18%**. Deployed vLLM and Triton Inference Server on Kubernetes GPU node pools.

</details>

<details><summary>Northern Trust AI Copilot & RAG Platform, in depth</summary>

**The problem**
Enterprise teams needed conversational access to business-critical information scattered across **250k+** documents.

**The approach**
I built RAG platforms using vector embeddings, semantic search, and contextual retrieval with Pinecone. I implemented prompt and context engineering frameworks, increasing response consistency by **31%**. I designed agentic AI workflows using LangChain, LangGraph, function calling, and tool integration. I launched an AIO paydown simulator as a chat interface serving **100+** end users.

**The result**
Information retrieval time dropped **42%**. Search accuracy improved **37%**. I integrated AI applications with enterprise systems through FastAPI microservices and REST APIs, reducing workflow completion time by **29%**. I optimized vector retrieval pipelines and prompt execution, lowering response latency by **36%** and reducing token consumption costs. Established AI observability and evaluation frameworks, reducing recurring operational issues by **27%**.

</details>

## ✦ Experience

| Period | Role | Company | Highlights |
|--------|------|---------|-----------|
| *Feb 2025 – Present* | AI Engineer | Northern Trust | Built RAG platforms processing **250k+** documents with **37%** improved search accuracy; designed agentic workflows automating business processes and reducing manual effort **34%**; optimized inference reducing latency **36%** and token costs. |
| *Jan 2022 – Jun 2023* | AI/ML Engineer | Hexaware Technology | Engineered services processing **2.5M** daily conversation events for Webex Contact Center; reduced p95 latency **34%** to 610ms via vLLM and Triton optimization; built evaluation pipelines catching **12+** regressions before production. |

## ✦ Credentials

- **M.S. Computer Science and Information Technology**, Sacred Heart University, Dec 2024
- **B.Sc. Mathematics, Statistics and Computer Science**, Osmania University, July 2023

## ✦ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,java,go,bash,css,js,fastapi,flask,githubactions,jenkins,docker,kubernetes,git,linux,aws,azure&theme=dark&perline=8" alt="py, java, go, bash, css, js, fastapi, flask, githubactions, jenkins, docker, kubernetes, git, linux, aws, azure" />
</p>

<p align="center"><a href="mailto:madhunika.danam@belvionus.com"><b>Email</b></a> &nbsp;·&nbsp; <a href="https://github.com/Danammadhunika"><b>GitHub</b></a></p>

## ✦ Projects

- [purgedcv](https://github.com/Danammadhunika/purgedcv) — Purged, embargoed walk-forward cross-validation for time series that reports how much of a model's backtested skill was leakage, using a known-zero-signal…
- [docwhisper](https://github.com/Danammadhunika/docwhisper) — Local semantic search over your own documents. Index a folder of PDFs / Markdown / text, search it in plain English, ask it questions — no cloud, no server, no…
- [keeper](https://github.com/Danammadhunika/keeper) — A Kubernetes operator in Go for scheduled, application-consistent backups of PVC workloads, with CSI snapshot and file-copy drivers, retention policies, S3…
- [metricdiff](https://github.com/Danammadhunika/metricdiff) — Diff two snapshots of your metrics and fail the build when something moves too much.
- [swimring](https://github.com/Danammadhunika/swimring) — A from-scratch Go implementation of SWIM gossip membership with Lifeguard, a consistent-hash ring and a quorum-replicated cache, runnable over UDP or a…
- [minirun](https://github.com/Danammadhunika/minirun) — A minimal OCI-style Linux container runtime in Go that builds containers from namespaces, cgroup v2, overlayfs, pivot_root, capabilities and a self-written…
