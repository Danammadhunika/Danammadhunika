<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Madhunika Danam: AI/ML Engineer" width="100%" />
</picture>

## ✦ About

I build enterprise-grade AI assistants, RAG platforms, and agentic workflows that solve real business problems. At Northern Trust, I design generative AI systems.

## ✦ Selected work

| Project | What it does | Impact | Stack |
|---------|-------------|--------|-------|
| **Enterprise AI Assistants & Copilots** | OpenAI-powered conversational interfaces and AI copilots for business operations | **42%** faster retrieval, **34%** reduced manual effort, **100+** users | OpenAI APIs, LangChain, LangGraph, FastAPI, Pinecone |
| **RAG Platform** | Semantic search and retrieval over **250k+** enterprise documents with vector embeddings and contextual retrieval | **37%** improved search accuracy | Pinecone, Embedding models, Hybrid search, Python |
| **Agentic AI Workflows** | Multi-agent systems with function calling, tool integration, and workflow orchestration | **34%** automation of manual processes | LangGraph, AI agents, Tool integration, n8n |
| **Webex Contact Center Agent Assist** | Real-time call transcript processing for summarization, intent detection, and agent guidance for **4,000+** agents | **34%** latency reduction, **18%** fewer ungrounded responses | Apache Spark, Kafka, FastAPI, vLLM, Triton, Kubernetes |
| **docwhisper** | Local semantic search over PDFs, Markdown, and text—no cloud, no server, no API key | Offline document intelligence | Python, FAISS, Embeddings |
| **agentguard** | Capability-based permission engine for LLM agent tool calls with YAML policies and audit logging | Secure agent execution | Python, YAML, Pydantic |

<details><summary>Enterprise AI Assistants & Copilots, in depth</summary>

**The problem**
Business teams needed faster access to information scattered across enterprise systems, and manual financial calculations were slowing loan analysis. Existing search and decision-making workflows were time-consuming and error-prone.

**The approach**
I developed OpenAI-powered conversational interfaces using LangChain, LangGraph, and FastAPI, integrated with Pinecone vector search over enterprise knowledge bases. Built an AIO paydown simulator as a chat interface using Python, RAG, and AI agents, allowing users to model loan repayment scenarios conversationally.

**The result**
Information retrieval time dropped by **42%**, response consistency improved by **31%**, and the paydown simulator serves **100+** end users, eliminating dependency on manual financial calculations.

</details>

<details><summary>Webex Contact Center Agent Assist, in depth</summary>

**The problem**
Contact center agents needed real-time guidance during calls, but processing streaming transcripts at scale while maintaining low latency and high accuracy was challenging. Inference latency and ungrounded responses were limiting adoption.

**The approach**
I engineered distributed Python and FastAPI services processing **2.5M** conversation events daily using Apache Spark and Kafka.

**The result**
Latency dropped **34%**, ungrounded responses fell by **18%**, and the system reliably served **4,000+** agents across **25+** enterprise tenants while catching **12+** regressions before production.

</details>

## ✦ Experience

| Period | Role | Company | Highlights |
|--------|------|---------|-----------|
| *Feb 2025 – Present* | AI Engineer | Northern Trust | Reduced retrieval time by **42%**, built RAG platforms indexing **250k+** documents with **37%** improved accuracy, designed agentic workflows automating **34%** of manual effort, and launched paydown simulator serving **100+** users. |
| *Jan 2022 – Jun 2023* | AI/ML Engineer | Hexaware Technology | Optimized inference latency by **34%** (920ms → 610ms), built evaluation pipelines catching **12+** regressions across **1,500+** scenarios, reduced ungrounded responses by **18%**, and processed **2.5M** conversation events daily for **4,000+** agents. |

## ✦ Credentials

- **M.S. Computer Science and Information Technology**, Sacred Heart University, Dec 2024
- **B.Sc. Mathematics, Statistics and Computer Science**, Osmania University, July 2023

## ✦ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,java,go,bash,css,js,html,fastapi,flask,githubactions,jenkins,docker,kubernetes,git,linux,aws&theme=dark&perline=8" alt="py, java, go, bash, css, js, html, fastapi, flask, githubactions, jenkins, docker, kubernetes, git, linux, aws" />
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
- [endstate](https://github.com/Danammadhunika/endstate) — A deterministic evaluation harness for teams testing travel-rebooking agents against booking outcomes, fare-rule violations, and repeated-trial reliability.
