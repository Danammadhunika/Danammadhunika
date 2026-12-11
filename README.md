<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/source-dark.svg" />
  <img src="./assets/source-light.svg" alt="Madhunika Danam: AI/ML Engineer" width="100%" />
</picture>

I build enterprise-grade AI systems that solve real business problems. Over three years, I've shipped generative AI platforms, retrieval-augmented generation systems processing hundreds of thousands of documents, and agentic workflows that automate critical operations. I work across the full stack—from prompt and context engineering to vector retrieval, inference optimization, and cloud-native deployment—turning LLM capability into measurable impact: faster information access, reduced manual effort, and lower operational costs.

```ts
const madhunika: Engineer = {
  name: "Madhunika Danam",
  role: "AI/ML Engineer",
  company: "Northern Trust",
  location: "USA",
  yearsShipping: 4,
  languages: ["Python", "SQL", "Java", "Go", "Bash", "Jupyter Notebook"],
  stack: ["FastAPI", "Flask", "LangChain", "LangGraph", "MLflow", "Kubeflow", "Airflow", "AWS Step Functions"],
  focus: "Generative AI, LLM platforms, agentic workflows, and enterprise RAG at Northern Trust",
  career: [
    { at: "Northern Trust", role: "AI Engineer", when: "Feb 2025 – Present" },
    { at: "Hexaware Technology", role: "AI/ML Engineer", when: "Jan 2022" },
  ],
  education: "M.S. in Computer Science and Information Technology, Sacred Heart University",
};
```

## `projects.map(explain)`

<details>
<summary><code>docwhisper()</code> Local semantic search over your documents, no cloud required</summary>

Index PDFs, Markdown, and text files, then search and query them in plain English entirely offline. No server, no API key, no external dependencies.

</details>

<details>
<summary><code>keeper()</code> Kubernetes operator for application-consistent PVC backups</summary>

A Go-based operator orchestrating scheduled backups of Kubernetes persistent volumes with CSI snapshots and file-copy drivers, retention policies, S3 storage, and restore workflows.

</details>

<details>
<summary><code>minirun()</code> OCI container runtime from scratch in Go</summary>

A minimal Linux container runtime built with namespaces, cgroup v2, overlayfs, pivot_root, capabilities, and a self-written seccomp BPF compiler. Implements the OCI runtime spec without external dependencies.

</details>

<details>
<summary><code>swimring()</code> SWIM gossip membership protocol with consistent hashing</summary>

A from-scratch Go implementation of SWIM with Lifeguard, a consistent-hash ring, and quorum-replicated cache. Runs over UDP or a deterministic network simulator for testing failure scenarios.

</details>

<details>
<summary><code>purgedcv()</code> Walk-forward cross-validation that detects data leakage in time series</summary>

Purged and embargoed cross-validation for time series models that quantifies how much backtested skill came from leakage, using a known-zero-signal control series.

</details>

<details>
<summary><code>ecommerceRevenueIntelligence()</code> Transaction analysis across 38 countries</summary>

Analyzed **541,909** transactions to evaluate revenue trends, geographic performance, and customer behavior. Identified **89.9%** UK revenue concentration and **4.8×** higher average order value in Netherlands, translating findings into business recommendations.

- **Stack:** Python, SQL, SQLite, Pandas, Matplotlib, Seaborn

</details>

## `CHANGELOG.md`

### v2.0 · Northern Trust
*Feb 2025 – Present*

**Shipped** enterprise AI assistants and AI Copilot solutions using OpenAI APIs, LangChain, LangGraph, and FastAPI, reducing information retrieval time by **42%** across business operations. **Shipped** RAG platforms processing **250,000+** enterprise documents with vector embeddings and semantic search, improving search accuracy by **37%**. **Shipped** agentic AI workflows with function calling and tool integration, automating critical processes and reducing manual effort by **34%**. **Shipped** AIO paydown simulator as a chat interface using Python, RAG, AI agents, and n8n, serving **100+** end users. **Improved** LLM response quality through prompt and context engineering, increasing consistency by **31%** while minimizing hallucinations. **Improved** vector retrieval and inference performance, lowering response latency by **36%** and reducing token costs. **Added** AI observability and evaluation frameworks measuring retrieval effectiveness, response quality, and system reliability, reducing operational issues by **27%**.

### v1.0 · Hexaware Technology
*Jan 2022 – June 2023*

**Shipped** backend and AI services for Webex Contact Center agent assist, converting streaming call transcripts into summarization, intent detection, and contextual guidance for **4,000+** agents across **25+** enterprise tenants processing **2.5M** events daily. **Improved** p95 inference latency from **920 ms** to **610 ms** (**34%**) by enabling vLLM prefix caching, tuning continuous batching, adding Triton dynamic batching for embedding and reranking, and trimming retrieved context from eight chunks to four after evaluation confirmed retrieval recall held. **Shipped** offline and online evaluation pipelines gating model and retrieval changes, catching **12+** regressions before production across **1,500+** labeled scenarios. **Improved** agent guidance retrieval using pgvector HNSW search with cross-encoder reranking and Redis semantic cache (**22%** hit rate), reducing ungrounded responses by **18%**. **Shipped** vLLM and Triton Inference Server on Kubernetes GPU pools with autoscaling and alerting on latency, retrieval failures, and consumer lag.

## `npm ls --depth=0`

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,java,go,bash,css,js,fastapi,flask,githubactions,jenkins,docker,kubernetes,git,linux,aws,azure&theme=dark&perline=8" alt="py, java, go, bash, css, js, fastapi, flask, githubactions, jenkins, docker, kubernetes, git, linux, aws, azure" />
</p>

## `contact()`

[`email`](mailto:madhunika.danam@belvionus.com) · [`github`](https://github.com/Danammadhunika)

## Projects

- [purgedcv](https://github.com/Danammadhunika/purgedcv) — Purged, embargoed walk-forward cross-validation for time series that reports how much of a model's backtested skill was leakage, using a known-zero-signal…
- [docwhisper](https://github.com/Danammadhunika/docwhisper) — Local semantic search over your own documents. Index a folder of PDFs / Markdown / text, search it in plain English, ask it questions — no cloud, no server, no…
- [keeper](https://github.com/Danammadhunika/keeper) — A Kubernetes operator in Go for scheduled, application-consistent backups of PVC workloads, with CSI snapshot and file-copy drivers, retention policies, S3…
- [swimring](https://github.com/Danammadhunika/swimring) — A from-scratch Go implementation of SWIM gossip membership with Lifeguard, a consistent-hash ring and a quorum-replicated cache, runnable over UDP or a…
- [minirun](https://github.com/Danammadhunika/minirun) — A minimal OCI-style Linux container runtime in Go that builds containers from namespaces, cgroup v2, overlayfs, pivot_root, capabilities and a self-written…
