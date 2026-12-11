<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/source-dark.svg" />
  <img src="./assets/source-light.svg" alt="Madhunika Danam: AI/ML Engineer" width="100%" />
</picture>

I build production AI systems that solve real enterprise problems. Over three years, I've shipped generative AI platforms, RAG systems processing hundreds of thousands of documents, and agentic workflows that automate critical business processes. I work across the full stack—from prompt engineering and retrieval optimization to inference serving, observability, and cost reduction—turning LLM capability into measurable business impact.

```ts
const madhunika: Engineer = {
  name: "Madhunika Danam",
  role: "AI/ML Engineer",
  company: "Northern Trust",
  location: "USA",
  yearsShipping: 4,
  languages: ["Python", "SQL", "Java", "Go", "Bash", "Jupyter Notebook"],
  stack: ["FastAPI", "Flask", "LangChain", "LangGraph", "MLflow", "Kubeflow", "Airflow", "AWS Step Functions"],
  focus: "Generative AI, LLM platforms, and AI agents at Northern Trust",
  career: [
    { at: "Northern Trust", role: "AI Engineer", when: "Feb 2025 – Present" },
    { at: "Hexaware Technology", role: "AI/ML Engineer", when: "Jan 2022" },
  ],
  education: "M.S. in Computer Science and Information Technology, Sacred Heart University",
};
```

## `projects.map(explain)`

<details>
<summary><code>docwhisper()</code> Local semantic search over your own documents</summary>

Index a folder of PDFs, Markdown, or text files and search them in plain English with no cloud, server, or API key required.

</details>

<details>
<summary><code>agentguard()</code> Permission engine for LLM agent tool calls</summary>

Capability-based access control for agents with YAML policies, argument constraints, taint tracking, human approvals, and a hash-chained audit log. Prevents unauthorized or dangerous tool execution.

</details>

<details>
<summary><code>modelcanary()</code> Progressive delivery for ML models</summary>

A FastAPI gateway serving ONNX models in shadow then canary, with sequential statistical tests deciding automatic promotion or rollback.

</details>

<details>
<summary><code>judgeaudit()</code> Audit LLM judges for bias and agreement</summary>

Analyzes LLM judges for systematic bias and human-label agreement, then recalculates release win rates with answer lengths equalized.

</details>

<details>
<summary><code>manifestfix()</code> Extract and repair freight manifest data</summary>

Uses an LLM to extract manifest data from documents, validates it against business rules, and repairs violations before human review.

</details>

<details>
<summary><code>stalefact()</code> Evaluate LLM conversation-memory strategies</summary>

A Python evaluation toolkit comparing how different conversation-memory approaches retain facts and avoid stale answers in synthetic insurance claims scenarios.

</details>

## `CHANGELOG.md`

### v2.0 · Northern Trust
*Feb 2025 – Present*

**Shipped** enterprise-grade AI assistants and AI Copilot solutions using OpenAI APIs, LangChain, LangGraph, and FastAPI, reducing information retrieval time by **42%** across business operations.

**Built** RAG platforms processing **250,000+** enterprise documents with vector embeddings, semantic search, and contextual retrieval, improving search accuracy by **37%**.

**Designed** agentic AI workflows with AI agents, function calling, and tool integration, automating critical processes and reducing manual effort by **34%**.

**Launched** an AIO paydown simulator chat interface using Python, RAG, and AI agents, serving **100+** end users.

**Implemented** prompt and context engineering frameworks improving LLM response consistency by **31%** while minimizing hallucinations.

**Optimized** vector retrieval and inference performance, lowering response latency by **36%** and reducing token consumption costs.

**Established** AI observability and evaluation frameworks measuring retrieval effectiveness, response quality, and system reliability, reducing recurring operational issues by **27%**.

### v1.0 · Hexaware Technology
*Jan 2022 – June 2023*

**Built** backend and AI services for the Webex Contact Center agent assist platform, converting streaming call transcripts into summarization, intent detection, topic classification, and contextual guidance for **4,000+** agents across **25+** enterprise tenants.

**Engineered** distributed Python and FastAPI services processing **2.5M** conversation and workflow events daily with idempotent handlers, bounded retries, and backpressure.

**Reduced** p95 inference latency from **920 ms to 610 ms** (**34%**).

**Built** offline and online evaluation pipelines catching **12+** regressions before production across **1,500+** labeled scenarios.

**Designed** agent guidance retrieval using pgvector HNSW search, cross-encoder reranking, and per-tenant Redis semantic cache with **22%** hit rate, reducing ungrounded responses by **18%**.

**Deployed** vLLM and Triton Inference Server on Kubernetes GPU node pools with autoscaling and comprehensive alerting on latency, retrieval failures, and consumer lag.

## `npm ls --depth=0`

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,java,go,bash,css,js,powershell,fastapi,flask,githubactions,jenkins,docker,kubernetes,git,linux,aws&theme=dark&perline=8" alt="py, java, go, bash, css, js, powershell, fastapi, flask, githubactions, jenkins, docker, kubernetes, git, linux, aws" />
</p>

## `contact()`

[`email`](mailto:madhunika.danam@belvionus.com) · [`github`](https://github.com/Danammadhunika)

## Projects

- [docwhisper](https://github.com/Danammadhunika/docwhisper) — Local semantic search over your own documents. Index a folder of PDFs / Markdown / text, search it in plain English, ask it questions — no cloud, no server, no…
- [judgeaudit](https://github.com/Danammadhunika/judgeaudit) — A Python tool for ML teams that audits LLM judges for bias and human-label agreement, then recalculates release win rates with answer lengths equalised.
- [agentguard](https://github.com/Danammadhunika/agentguard) — Capability-based permission engine for LLM agent tool calls, with YAML policies, argument constraints, taint tracking, human approvals, and a hash-chained…
- [modelcanary](https://github.com/Danammadhunika/modelcanary) — Progressive delivery for ML models: a FastAPI gateway serving ONNX models in shadow then canary, with sequential tests deciding automatic promotion or rollback.
- [manifestfix](https://github.com/Danammadhunika/manifestfix) — A Python tool for freight forwarders that extracts manifest data with an LLM, validates it, and repairs rule violations before review.
- [stalefact](https://github.com/Danammadhunika/stalefact) — A Python evaluation toolkit for researchers and claims teams comparing LLM conversation-memory strategies on fact retention and stale answers in synthetic…
