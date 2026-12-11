<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Madhunika Danam: AI/ML Engineer" width="100%" />
</picture>

## ✦ About

I build enterprise-grade AI systems that solve real business problems. At Northern Trust, I design RAG platforms, agentic AI workflows, and LLM copilots that reduce manual effort and accelerate decision-making. My focus is on retrieval accuracy, inference performance, and production reliability—shipping systems that work at scale with measurable impact. I'm strongest at end-to-end AI application architecture, from prompt and context engineering through vector retrieval optimization, observability, and cost control.

## ✦ Selected work

| Project | What it does | Impact | Stack |
|---------|-------------|--------|-------|
| **Enterprise AI Copilot Platform** | Conversational AI assistants and copilots for business operations | **42%** faster information retrieval; **37%** improved search accuracy | OpenAI APIs, LangChain, LangGraph, FastAPI, Pinecone |
| **RAG Document Intelligence** | Semantic search and retrieval over 250k+ enterprise documents | **37%** higher accuracy; **36%** lower latency | Pinecone, Embedding models, Hybrid search, Semantic retrieval |
| **Agentic AI Workflow Engine** | Multi-agent systems with function calling and tool orchestration | **34%** reduction in manual effort; **29%** faster workflow completion | LangGraph, AI agents, Function calling, Tool integration |
| **Webex Contact Center Agent Assist** | Real-time call transcription, summarization, intent detection, and agent guidance | Served **4,000+** agents across **25+** enterprise tenants; **34%** latency reduction | vLLM, Triton, Kafka, PySpark, Kubernetes, pgvector |

<details><summary>Enterprise AI Copilot Platform, in depth</summary>

**The problem**
Enterprise teams needed faster access to business-critical information scattered across documents, systems, and knowledge bases. Manual information retrieval and repetitive queries consumed significant time; search accuracy was inconsistent.

**The approach**
Built a RAG platform processing **250,000+** documents with vector embeddings, semantic search, and contextual retrieval. Implemented prompt and context engineering frameworks to improve LLM response quality. Designed FastAPI microservices for enterprise system integration. Established AI observability frameworks measuring retrieval effectiveness and response quality.

**The result**
Reduced information retrieval time by **42%**. Improved search accuracy by **37%** through hybrid search and embedding optimization. Increased response consistency by **31%** while minimizing hallucinations. Lowered response latency by **36%** and reduced token consumption costs through pipeline optimization. Deployed AIO paydown simulator as chat interface serving **100+** end users.

</details>

<details><summary>Webex Contact Center Agent Assist, in depth</summary>

**The problem**
Contact center agents needed real-time guidance during calls: summarization of ongoing conversations, intent detection, topic classification, and contextual recommendations. Inference latency was high (**920ms p95**), and ungrounded responses undermined agent confidence.

**The approach**
Engineered distributed Python and FastAPI services processing **2.5M** conversation events daily with idempotent handlers, bounded retries, and backpressure. Deployed vLLM with prefix caching and Triton dynamic batching for embeddings and reranking. Built offline evaluation pipelines gating model and retrieval changes across **1,500+** labeled scenarios. Designed agent guidance retrieval using pgvector HNSW search over approved knowledge with cross-encoder reranking and Redis semantic cache (**22%** hit rate).

**The result**
Reduced p95 inference latency from **920ms to 610ms** (**34%** improvement) through prefix caching, continuous batching tuning, and context trimming validated by retrieval evaluation. Caught **12+** regressions before production through offline evaluation. Reduced ungrounded responses by **18%** using reranked retrieval and knowledge constraints. Deployed vLLM and Triton on Kubernetes GPU pools with autoscaling and comprehensive alerting.

</details>

## ✦ Experience

| Period | Role | Company | Highlights |
|--------|------|---------|-----------|
| *Feb 2025 – Present* | AI Engineer | Northern Trust | Built RAG platforms processing **250,000+** documents; reduced retrieval time by **42%** and latency by **36%**; launched AIO simulator serving **100+** users. |
| *Jan 2022 – Jun 2023* | AI/ML Engineer | Hexaware Technology | Engineered services processing **2.5M** daily events for Webex Contact Center; reduced p95 latency **34%**; caught **12+** regressions through evaluation pipelines. |

## ✦ Credentials

- **M.S. Computer Science and Information Technology**, Sacred Heart University, Dec 2024
- **B.Sc. Mathematics, Statistics and Computer Science**, Osmania University, July 2023

## ✦ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,java,go,bash,css,js,powershell,fastapi,flask,githubactions,jenkins,docker,kubernetes,git,linux,aws&theme=dark&perline=8" alt="py, java, go, bash, css, js, powershell, fastapi, flask, githubactions, jenkins, docker, kubernetes, git, linux, aws" />
</p>

<p align="center"><a href="mailto:madhunika.danam@belvionus.com"><b>Email</b></a> &nbsp;·&nbsp; <a href="https://github.com/Danammadhunika"><b>GitHub</b></a></p>

## ✦ Projects

- [docwhisper](https://github.com/Danammadhunika/docwhisper) — Local semantic search over your own documents. Index a folder of PDFs / Markdown / text, search it in plain English, ask it questions — no cloud, no server, no…
- [judgeaudit](https://github.com/Danammadhunika/judgeaudit) — A Python tool for ML teams that audits LLM judges for bias and human-label agreement, then recalculates release win rates with answer lengths equalised.
- [agentguard](https://github.com/Danammadhunika/agentguard) — Capability-based permission engine for LLM agent tool calls, with YAML policies, argument constraints, taint tracking, human approvals, and a hash-chained…
- [modelcanary](https://github.com/Danammadhunika/modelcanary) — Progressive delivery for ML models: a FastAPI gateway serving ONNX models in shadow then canary, with sequential tests deciding automatic promotion or rollback.
- [manifestfix](https://github.com/Danammadhunika/manifestfix) — A Python tool for freight forwarders that extracts manifest data with an LLM, validates it, and repairs rule violations before review.
- [stalefact](https://github.com/Danammadhunika/stalefact) — A Python evaluation toolkit for researchers and claims teams comparing LLM conversation-memory strategies on fact retention and stale answers in synthetic…
- [asofrag](https://github.com/Danammadhunika/asofrag) — A Python RAG tool for HR teams that answers handbook questions using the policy clauses in force on a specified date and validates citations.
