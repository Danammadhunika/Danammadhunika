<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/source-dark.svg" />
  <img src="./assets/source-light.svg" alt="Madhunika Danam: AI/ML Engineer" width="100%" />
</picture>

I build enterprise-grade AI systems that solve real business problems. Over three years, I've shipped generative AI platforms, retrieval-augmented generation systems, and agentic workflows that reduced information retrieval time by **42%**, improved search accuracy by **37%**, and automated critical processes to cut manual effort by **34%**. I work across the full stack—from prompt engineering and vector retrieval to inference optimization and observability—to deliver AI that's fast, reliable, and grounded in enterprise data.

```ts
const madhunika: Engineer = {
  name: "Madhunika Danam",
  role: "AI/ML Engineer",
  company: "Northern Trust",
  location: "USA",
  yearsShipping: 4,
  languages: ["Python", "SQL", "Java", "Go", "Bash", "Makefile"],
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
<summary><code>agentguard()</code> capability-based permission engine for LLM agent tool calls</summary>

Enforces YAML policies over agent actions with argument constraints, taint tracking, human approvals, and a hash-chained audit log. Built for teams shipping agentic AI who need guardrails without sacrificing agent autonomy.

- Capability-based access control with declarative YAML policy language
- Argument validation and taint tracking across function calls
- Immutable audit log with HMAC chaining for compliance and debugging

</details>

<details>
<summary><code>docwhisper()</code> local semantic search over your own documents</summary>

Index a folder of PDFs, Markdown, or text files and search them in plain English without cloud, server, or API key. Built for privacy-first document retrieval.

- Offline semantic search using local embeddings and vector similarity
- Plain-language queries with no API dependencies
- Instant indexing and search across document collections

</details>

<details>
<summary><code>modelcanary()</code> progressive delivery for ML models</summary>

A FastAPI gateway serving ONNX models through shadow then canary stages, with sequential statistical tests deciding automatic promotion or rollback. Brings safe deployment practices to ML.

- Shadow and canary traffic splitting with automatic rollback
- Confidence-sequence testing for statistically sound decisions
- Prometheus metrics and sequential probability ratio tests

</details>

<details>
<summary><code>judgeaudit()</code> audits LLM judges for bias and label agreement</summary>

Analyzes LLM evaluators for systematic bias, compares them to human labels, and recalculates release win rates with answer lengths equalized. Essential for ML teams shipping LLM-judged evals.

- Bias detection and human-label agreement analysis
- Length-normalized win rate recalculation
- Statistical significance testing with scipy and statsmodels

</details>

<details>
<summary><code>falsehit()</code> semantic caching gateway for LLM API calls</summary>

A FastAPI gateway that caches OpenAI-compatible chat calls with calibrated similarity thresholds, tenant isolation, and measured cost savings. Reduces redundant inference and API spend.

- Semantic similarity matching with configurable thresholds
- Multi-tenant cache isolation and audit trails
- Cost tracking and cache hit rate reporting

</details>

<details>
<summary><code>asofrag()</code> temporal RAG for HR policy questions</summary>

Answers handbook questions using policy clauses in force on a specified date and validates citations against source text. Built for HR teams managing evolving policies.

- Point-in-time policy retrieval with temporal awareness
- Citation validation and grounding checks
- Policy clause matching with semantic search

</details>

## `CHANGELOG.md`

### v2.0 · Northern Trust
*Feb 2025 – Present | USA*

**Shipped** enterprise AI assistants and AI Copilot solutions using OpenAI APIs, LangChain, LangGraph, and FastAPI, reducing information retrieval time by **42%** across business operations.

**Shipped** RAG platforms processing **250,000+** enterprise documents with vector embeddings and semantic search, improving search accuracy by **37%**.

**Shipped** agentic AI workflows with function calling and tool integration, automating critical processes and reducing manual effort by **34%**.

**Shipped** AIO paydown simulator as a chat interface using Python, RAG, AI agents, and n8n, serving **100+** end users.

**Improved** LLM response quality through prompt and context engineering, increasing response consistency by **31%** while minimizing hallucinations.

**Improved** vector retrieval and inference performance, lowering response latency by **36%** and reducing token consumption costs.

**Improved** AI observability and evaluation frameworks measuring retrieval effectiveness and system reliability, reducing operational issues by **27%**.

### v1.0 · Hexaware Technology
*Jan 2022 – June 2023 | India*

**Shipped** backend and AI services for Webex Contact Center agent assist, converting streaming call transcripts into summarization, intent detection, and contextual guidance for **4,000+** agents across **25+** enterprise tenants.

**Shipped** distributed Python and FastAPI services processing **2.5M** conversation events daily with idempotent handlers, bounded retries, and backpressure.

**Improved** p95 inference latency from **920 ms** to **610 ms** (**34%**) through vLLM prefix caching, continuous batching tuning, Triton dynamic batching, and trimming retrieved context from eight chunks to four.

**Improved** agent guidance retrieval using pgvector HNSW search, cross-encoder reranking, and Redis semantic cache with **22%** hit rate, reducing ungrounded responses by **18%**.

**Shipped** offline and online evaluation pipelines gating model and retrieval changes, catching **12+** regressions before production across **1,500+** labeled scenarios.

**Shipped** Kubernetes GPU deployment with vLLM and Triton Inference Server, autoscaling on queue depth and KV cache utilization.

## `npm ls --depth=0`

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,java,go,bash,css,fastapi,flask,githubactions,jenkins,docker,kubernetes,git,linux,aws,azure,gcp&theme=dark&perline=8" alt="py, java, go, bash, css, fastapi, flask, githubactions, jenkins, docker, kubernetes, git, linux, aws, azure, gcp" />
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
- [asofrag](https://github.com/Danammadhunika/asofrag) — A Python RAG tool for HR teams that answers handbook questions using the policy clauses in force on a specified date and validates citations.
- [endstate](https://github.com/Danammadhunika/endstate) — A deterministic evaluation harness for teams testing travel-rebooking agents against booking outcomes, fare-rule violations, and repeated-trial reliability.
- [clauseanchor](https://github.com/Danammadhunika/clauseanchor) — A Python tool for in-house legal teams that reviews contracts against a negotiation playbook and reports only findings anchored to verifiable text.
- [falsehit](https://github.com/Danammadhunika/falsehit) — A FastAPI gateway for LLM teams that caches OpenAI-compatible chat calls with calibrated similarity thresholds, tenant isolation, and measured cost savings.
