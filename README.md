<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Madhunika Danam: AI/ML Engineer" width="100%" />
</picture>

## ✦ About

I build production AI systems that solve real enterprise problems. At Northern Trust, I design generative AI assistants, RAG platforms, and agentic workflows that integrate with business operations at scale. I've shipped systems processing millions of events daily and served hundreds of users through conversational interfaces.

## ✦ Selected work

| Project | What it does | Impact | Stack |
|---------|-------------|--------|-------|
| **Webex Contact Center Agent Assist** | Real-time call transcript analysis for 4,000+ agents across 25+ enterprise tenants: summarization, intent detection, topic classification, and contextual guidance | Reduced p95 latency **34%** (920ms → 610ms); caught **12+ regressions** before production; reduced ungrounded responses **18%** | vLLM, Triton, Kubernetes, pgvector, Redis, FastAPI, Kafka, PySpark |
| **Enterprise RAG Platform** | Semantic search and retrieval over 250,000+ enterprise documents with vector embeddings, hybrid search, and knowledge bases | Improved search accuracy **37%**; reduced information retrieval time **42%**; achieved **22%** semantic cache hit rate; reduced ungrounded responses **18%** | Pinecone, LangChain, FastAPI, Python, Embedding models, Cross-encoder reranking |
| **AIO Paydown Simulator** | Chat interface for conversational loan repayment modeling and financial scenario analysis | Serves **100+ end users**; eliminated manual calculation dependency | Python, RAG, AI agents, n8n, LangChain |
| **AI-Powered Resume Analyzer** | Compares resumes with job descriptions; generates ATS match scores, missing keywords, and improvement recommendations | Automated candidate screening workflow | FastAPI, Claude API, Pydantic, Prompt Engineering |

<details><summary>Webex Contact Center Agent Assist, in depth</summary>

**The problem**
Agents needed real-time guidance during calls, but inference latency was **920ms at p95**—too slow for a live conversation. The system processed **2.5M events daily** with bursty call volume, and early models hallucinated or retrieved irrelevant context, confusing agents.

**The approach**
Built offline and online evaluation pipelines scoring groundedness and retrieval relevance across **1,500+ labeled scenarios**. Designed agent guidance retrieval using pgvector HNSW search over approved support knowledge, a cross-encoder reranker, and per-tenant Redis semantic cache with a **22%** hit rate.

**The result**
Reduced p95 latency **34%** (920ms → 610ms). Caught **12+ regressions** before production. Achieved **22%** semantic cache hit rate. Reduced ungrounded responses **18%**.

</details>

<details><summary>Enterprise RAG Platform, in depth</summary>

**The problem**
Business-critical information was scattered across **250,000+ documents**. Employees spent hours searching for answers. Traditional keyword search missed semantic intent. The platform needed to serve **100+ end users** reliably while minimizing hallucinations and irrelevant results.

**The approach**

**The result**
Improved search accuracy **37%**. Reduced information retrieval time **42%** across operations. Achieved **22%** semantic cache hit rate. Reduced ungrounded responses **18%**.

</details>

## ✦ Experience

| Period | Role | Company | Highlights |
|--------|------|---------|-----------|
| *Feb 2025 – Present* | AI Engineer | Northern Trust | Built RAG platforms processing **250,000+** documents; designed agentic workflows automating business processes; reduced inference latency **36%**; improved response consistency **31%** through prompt engineering. |
| *Jan 2022 – Jun 2023* | AI/ML Engineer | Hexaware Technology | Operated agent assist platform for **4,000+ agents** across **25+ tenants**; reduced p95 latency **34%**; built evaluation pipelines catching **12+ regressions** before production; processed **2.5M** daily events. |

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
- [plait](https://github.com/Danammadhunika/plait) — A compact declarative infrastructure-as-code engine in Go with an HCL-subset parser, dependency DAG, plan and apply, state locking, crash-safe recovery and…
- [swimring](https://github.com/Danammadhunika/swimring) — A from-scratch Go implementation of SWIM gossip membership with Lifeguard, a consistent-hash ring and a quorum-replicated cache, runnable over UDP or a…
- [minirun](https://github.com/Danammadhunika/minirun) — A minimal OCI-style Linux container runtime in Go that builds containers from namespaces, cgroup v2, overlayfs, pivot_root, capabilities and a self-written…
