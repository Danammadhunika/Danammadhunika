<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Madhunika Danam: AI/ML Engineer" width="100%" />
</picture>

## ✦ About

I build enterprise-grade AI systems that solve real business problems. At Northern Trust, I design RAG platforms, agentic AI workflows, and LLM applications that integrate seamlessly with existing infrastructure. I'm strongest at reducing latency and hallucinations through prompt engineering, context optimization, and retrieval evaluation—turning raw language models into reliable, observable systems that teams trust in production.

## ✦ Selected work

| Project | What it does | Impact | Stack |
|---------|------------|--------|-------|
| **Webex Contact Center Agent Assist** | Real-time call transcript processing delivering summarization, intent detection, and contextual guidance to 4,000+ agents | Reduced p95 latency **34%** (920→610ms); caught **12+ regressions** before production through offline evaluation | vLLM, Triton, Kubernetes, pgvector, Redis, Python, FastAPI |
| **Northern Trust AI Copilot & RAG** | Enterprise semantic search and agentic workflows over 250,000+ documents; AIO paydown simulator serving 100+ users | Improved retrieval accuracy **37%**; reduced information access time **42%**; automated business processes, cutting manual effort **34%** | LangChain, LangGraph, FastAPI, Pinecone, OpenAI APIs, Python |
| **docwhisper** | Local semantic search over PDFs, Markdown, and text—no cloud, no server, no API key | Enables teams to index and query private documents offline | Python, embeddings, FAISS |
| **agentguard** | Capability-based permission engine for LLM agent tool calls with YAML policies, taint tracking, and audit logs | Secures agent autonomy through fine-grained access control and compliance auditing | Python, YAML, OpenAI-compatible APIs |

<details><summary>Webex Contact Center Agent Assist, in depth</summary>

**The problem**
Agents needed real-time guidance during calls, but inference latency of **920ms p95** made responses feel sluggish. Retrieval also pulled too much context, introducing noise and hallucinations. The system processed **2.5M events daily** and had to stay accurate under bursty call volume.

**The approach**
Enabled vLLM prefix caching and continuous batching to reduce inference time. Added Triton dynamic batching for embeddings and reranking. Evaluated retrieval quality across **1,500+ labeled scenarios** and reduced context from eight chunks to four without losing recall. Built offline evaluation pipelines to gate model, prompt, and retrieval changes before release. Deployed vLLM and Triton on Kubernetes GPU pools with autoscaling on queue depth and KV cache utilization.

**The result**
Reduced p95 latency **34%** to **610ms**. Caught **12+ regressions** before production. Designed agent guidance retrieval using pgvector HNSW search, cross-encoder reranking, and per-tenant Redis semantic cache (22% hit rate), reducing ungrounded responses **18%**.

</details>

<details><summary>Northern Trust AI Copilot & RAG, in depth</summary>

**The problem**
Business teams needed fast access to information scattered across **250,000+ enterprise documents**. Manual retrieval was slow and error-prone. Building agentic workflows required safe tool integration and observability to catch quality issues early.

**The approach**
Built RAG platforms using vector embeddings, semantic search, and contextual retrieval with Pinecone. Designed agentic AI workflows leveraging function calling, tool integration, and workflow orchestration with LangChain and LangGraph. Implemented prompt and context engineering frameworks to improve LLM response quality. Established AI observability and evaluation frameworks measuring retrieval effectiveness, response quality, latency, and system reliability.

**The result**
Improved search accuracy **37%**. Reduced information retrieval time **42%** across business operations. Launched AIO paydown simulator as a chat interface serving **100+ end users** to model loan repayment scenarios conversationally. Increased response consistency **31%** while minimizing hallucinations. Reduced workflow completion time **29%** through FastAPI microservices integration. Lowered response latency **36%** and reduced token consumption costs. Reduced recurring operational issues **27%** through observability.

</details>

## ✦ Experience

| Period | Role | Company | Highlights |
|--------|------|---------|-----------|
| *Feb 2025 – Present* | AI Engineer | Northern Trust | Built RAG platforms processing **250,000+** documents; reduced information retrieval time **42%**; launched AIO paydown simulator serving **100+ users**; automated business processes, cutting manual effort **34%**. |
| *Jan 2022 – Jun 2023* | AI/ML Engineer | Hexaware Technology | Engineered distributed services processing **2.5M** conversation events daily; reduced p95 inference latency **34%** (920→610ms); built evaluation pipelines catching **12+ regressions** before production; designed semantic search reducing ungrounded responses **18%**. |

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
- [clauseanchor](https://github.com/Danammadhunika/clauseanchor) — A Python tool for in-house legal teams that reviews contracts against a negotiation playbook and reports only findings anchored to verifiable text.
