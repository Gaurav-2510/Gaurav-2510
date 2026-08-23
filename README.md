<h1 align="center">Hi, I'm Gaurav 👋</h1>

<p align="center">
  <b>Lead Software Engineer → AI/ML Architect</b><br>
  11+ years building production software · Now designing agentic AI &amp; RAG systems at enterprise scale
</p>

<p align="center">
  <a href="https://gaurav-2510.github.io/"><img src="https://img.shields.io/badge/Portfolio-0b0f14?style=for-the-badge&logo=github&logoColor=4cc2ff" alt="Portfolio" /></a>
  <a href="https://gaurav-2510.github.io/resume.html"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-4cc2ff?style=for-the-badge&logo=readdotcv&logoColor=04121b" alt="Résumé" /></a>
  <a href="https://www.linkedin.com/in/gaurav2510/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:Gkumar25101994@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Gaurav-2510&color=4cc2ff&style=flat&label=profile+views" alt="profile views" />
</p>

> **📐 [Full case studies, architecture diagrams and résumé → gaurav-2510.github.io](https://gaurav-2510.github.io/)**
> Six systems across industrial AI, supply planning, document intelligence and voice — each with the
> architecture and the decisions that actually mattered.

---

## About

I'm a Lead Software Engineer with **11+ years** of experience delivering backend and platform systems, currently focused on **agentic AI architecture** — designing LLM systems that are secure, observable, and actually evaluable in production.

My work sits at the intersection of three things most teams treat separately:

- **Agent orchestration** — multi-agent pipelines, tool/MCP integration, and the plumbing that makes agents reliable rather than demo-ware
- **Retrieval quality** — vector search, chunking strategy, and measuring whether retrieval is actually improving answers
- **Production readiness** — tracing, evaluation harnesses, and enterprise security/network architecture

I care a lot about the unglamorous half of AI engineering: **if you can't trace it and score it, you can't ship it.**

---

## Featured Projects

### 🔍 [Document Search Platform](https://github.com/Gaurav-2510/Doc-Search-platform)

An **Agentic RAG** backend that ingests PDFs, indexes them in PostgreSQL + PGVector, and answers questions through a contextual multi-agent pipeline. Exposes REST APIs plus an **OpenAI-compatible** `/v1` chat endpoint, so it drops straight into OpenWebUI or any OpenAI client.

| Concern | Technology |
|---------|-----------|
| Document preprocessing | Docling |
| Vector store | PostgreSQL + PGVector |
| Retrieval | Hybrid — vector + full-text, fused with Reciprocal Rank Fusion |
| Multi-agent orchestration | CrewAI |
| LLM / embeddings | Ollama (local or remote, configurable) |
| PromptOps + tracing | Arize Phoenix |
| RAG evaluation | RAGAs |
| API layer | FastAPI (OpenAPI/Swagger) |

**Why it's interesting:** it's a complete loop, not just a retriever. Ingestion, agentic retrieval, OpenAI-compatible serving, distributed tracing, and automated RAG scoring — fully containerized with Docker Compose and a one-command `make up`.

### 🛠️ Predictive Maintenance Platform — Agentic Orchestration

A multi-agent platform that turns industrial maintenance work-order data into **failure predictions** and **grounded repair recommendations**. No public repo — architecture summary only.

**Orchestration.** A **LangGraph** supervisor routes each request to one of six specialized agents (asset, KPI, visualization, reporting, work-order, knowledge search). Agents are discovered through a **registry** and declare the intents they handle, so adding an agent is a registration, not an edit to the router. Simple requests fan out to one agent; complex ones chain or run in parallel and merge.

**The cheapest answer wins.** An **intent classifier + semantic cache** sits *in front of* the orchestrator, so a repeated or near-identical question short-circuits the entire agent pipeline — no planning, no tool calls, no LLM.

**Layered RAG.** The search agent doesn't query every backend indiscriminately. A router picks the layer that fits the question — **vector** search for semantic similarity, **graph** traversal for entity relationships ("which assets share this component?"), **full-text** for exact identifiers like work-order numbers, or a hybrid of vector + graph — then unifies the candidates through a reranker.

**Prediction.** Two subsystems run side by side: a classic ML pipeline (sentence embeddings + temporal/asset features → failure category, time-to-failure, and downtime regression) and a RAG + LLM failure-mode classifier with a three-tier candidate-retrieval fallback (embedding similarity → vector DB → keyword overlap) so it degrades instead of failing.

**Why it's interesting:** the hard part was never the model. It's the routing — deciding which agent, which retrieval layer, and whether the system needs to think at all.

`LangGraph` · `Multi-agent orchestration` · `Vector + Graph + Fulltext RAG` · `Semantic caching` · `Microservices` · `Module-federated micro-frontends`

### 💰 [Personal Finance Advisor](https://github.com/Gaurav-2510/personal-finance-adv)

A Python-based advisory tool applying LLM reasoning to personal financial planning.

### 🔌 MCP & AWS Bedrock AgentCore

Model Context Protocol server integration and enterprise **AWS Bedrock AgentCore** architecture — Gateway, Harness, Runtime, and Memory — including VPC/private-subnet network design, IAM-based auth, and security-control review.

---

## Tech Stack

**AI / ML & LLM Engineering**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langgraph&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-000000?style=flat&logo=chainlink&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-FF5A5F?style=flat&logo=robotframework&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-6E56CF?style=flat&logo=anthropic&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-4B8BBE?style=flat)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![NVIDIA NIM](https://img.shields.io/badge/NVIDIA%20NIM-76B900?style=flat&logo=nvidia&logoColor=white)

**LLMOps & Evaluation**

![Arize Phoenix](https://img.shields.io/badge/Arize%20Phoenix-6C3BF7?style=flat)
![RAGAs](https://img.shields.io/badge/RAGAs-FF6F00?style=flat)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat&logo=opentelemetry&logoColor=white)

**Backend & APIs**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![REST](https://img.shields.io/badge/REST%20APIs-02569B?style=flat)
![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=flat&logo=openapiinitiative&logoColor=white)

**Data & Vector Stores**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![PGVector](https://img.shields.io/badge/PGVector-336791?style=flat&logo=postgresql&logoColor=white)
![Milvus](https://img.shields.io/badge/Milvus-00A1EA?style=flat&logo=milvus&logoColor=white)
![ArangoDB](https://img.shields.io/badge/ArangoDB-DDE072?style=flat&logo=arangodb&logoColor=black)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat&logo=elasticsearch&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)

**Cloud & Infrastructure**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Bedrock](https://img.shields.io/badge/Bedrock%20AgentCore-FF9900?style=flat&logo=amazonaws&logoColor=white)
![ECS Fargate](https://img.shields.io/badge/ECS%20Fargate-FF9900?style=flat&logo=amazonecs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

## Currently

- 🏗️ Architecting enterprise agentic AI on **AWS Bedrock AgentCore** (Gateway, Harness, Memory, Evaluations)
- 🔬 Going deep on **RAG evaluation** — retrieval metrics that correlate with real answer quality
- 🔌 Building **MCP servers** to expose enterprise systems as agent-ready tools
- 💬 Happy to talk about agentic architecture, RAG systems, or LLM observability

---

## Speaking &amp; Technical Review

Architecture is a communication discipline — a design that can't be explained to a security
reviewer and a junior engineer in their own terms isn't finished.

- 🎙️ **Gen AI Center of Excellence** — presented and defended agentic system architecture to the CoE design review board
- 👥 **Engineering demo, 5,000+ engineers** — demonstrated delivered work at an organisation-wide forum
- 🏛️ **Enterprise Architecture Board** — service boundaries, data ownership and technology selection reviewed against enterprise standards
- 🔐 **SecOps security reviews** — IAM boundaries, network topology and data handling for agent workloads

---

## A note on the contribution graph

Most of what I build lives in **private enterprise repositories**, so the green squares here
understate the work considerably. The public repos below are where the engineering practice is
visible — tests, CI, architecture docs and commit history included — and the
**[portfolio](https://gaurav-2510.github.io/)** covers the systems I can't open-source.

---

<p align="center">
  <b>Open to AI/ML Architect and Principal AI Engineering roles.</b><br>
  <a href="https://gaurav-2510.github.io/">Portfolio</a> ·
  <a href="https://gaurav-2510.github.io/resume.html">Résumé</a> ·
  <a href="https://www.linkedin.com/in/gaurav2510/">LinkedIn</a> ·
  <a href="mailto:Gkumar25101994@gmail.com">Email</a>
</p>
