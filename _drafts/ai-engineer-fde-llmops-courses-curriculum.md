---
title: "AI Engineer, FDE & LLMOps Courses: 2026 Curriculum & Stack"
description: "Compare top AI engineering roles (AI Engineer, FDE, LLMOps) with 6–10 week course outlines, open-source stacks, code templates, and capstone projects."
author: sagarnikam123
date: 2026-11-29 12:00:00 +0530
categories: [AI, Career]
tags: [ai-engineer, forward-deployed-engineer, fde, llmops, ai-curriculum]
mermaid: true
image:
  path: assets/img/posts/20261129/ai-engineer-fde-role-course.webp
  alt: AI Engineer, Forward Deployed Engineer (FDE), and LLMOps Courses Curriculum Guide
---

Production AI hiring has split into three high-demand engineering tracks: **AI / GenAI Application Engineers**, **Forward Deployed AI Engineers (FDEs)**, and **[MLOps](https://en.wikipedia.org/wiki/MLOps) / LLMOps Engineers**. This guide maps 13 AI market roles, lays out complete **course blueprints** (timeline, components, terminology, and open-source stack) for the top 3 tracks, and provides a **6-module FDE curriculum** with code templates, labs, and capstones.

> A traditional ML engineer optimizes a model on a clean benchmark. An AI Forward Deployed Engineer embeds with a customer, untangles three legacy [SQL](https://en.wikipedia.org/wiki/SQL) databases and a folder of scanned PDFs, ships a reliable agentic workflow in two weeks, and proves [ROI](https://en.wikipedia.org/wiki/Return_on_investment) with automated evaluations. (See [LLM](https://en.wikipedia.org/wiki/Large_language_model) basics if you are new to foundation models.)

### TL;DR — Course Curriculum at a Glance

| Module       | Focus Area                           | Core Deliverable                       | Key Tools                                |
| :----------- | :----------------------------------- | :------------------------------------- | :--------------------------------------- |
| **Module 1** | Discovery, Scoping & ROI Modeling    | Technical spec & feasibility brief     | Cost/latency calculators, [Mermaid](https://mermaid.js.org/) |
| **Module 2** | LLM Engineering & Agentic Workflows  | Tool-calling agent with structured I/O | [OpenAI](https://openai.com/)/[Anthropic](https://www.anthropic.com/) SDKs, [Pydantic](https://docs.pydantic.dev/), [MCP](https://modelcontextprotocol.io/) |
| **Module 3** | Enterprise [RAG](https://en.wikipedia.org/wiki/Retrieval-augmented_generation) & Legacy Integration  | [ACL](https://en.wikipedia.org/wiki/Access-control_list)-aware hybrid retrieval pipeline    | [Qdrant](https://qdrant.tech/)/[pgvector](https://github.com/pgvector/pgvector), [Unstructured](https://github.com/Unstructured-IO/unstructured), SQL/[REST](https://en.wikipedia.org/wiki/REST) |
| **Module 4** | Evaluation, Guardrails & Reliability | Automated [CI/CD](https://en.wikipedia.org/wiki/CI/CD) eval suite             | [DeepEval](https://github.com/confident-ai/deepeval), [Promptfoo](https://github.com/promptfoo/promptfoo), [RAGAS](https://github.com/explodinggradients/ragas) |
| **Module 5** | Deployment, Observability & LLMOps   | Traced, containerized [VPC](https://en.wikipedia.org/wiki/Virtual_private_cloud) service      | [Langfuse](https://langfuse.com/docs), [Phoenix](https://docs.arize.com/phoenix/), [OpenTelemetry](https://opentelemetry.io/), [Docker](https://www.docker.com/) |
| **Module 6** | Handoff, Adoption & Productization   | Runbook, [SLAs](https://en.wikipedia.org/wiki/Service-level_agreement) & reusable templates     | [Grafana](https://grafana.com/), [Prometheus](https://prometheus.io/), [Terraform](https://www.terraform.io/) |

> Jump to [AI Market Roles](#ai-market-roles-classified-categories-duties--key-skills) | [Top 3 Course Blueprints](#top-3-ai-role-course-blueprints) | [FDE Deep-Dive (Modules 1–6)](#fde-deep-dive-curriculum-modules-16).

---

## Table of Contents

- [Who These AI Engineering Courses Are For](#who-these-ai-engineering-courses-are-for)
- [AI Market Roles Classified: Categories, Duties & Key Skills](#ai-market-roles-classified-categories-duties--key-skills)
- [Top 3 AI Role Course Blueprints](#top-3-ai-role-course-blueprints)
- [How FDE Differs from Other AI Roles](#how-fde-differs-from-other-ai-roles)
- [The FDE Engagement Lifecycle](#the-fde-engagement-lifecycle)
- [FDE Deep-Dive Curriculum (Modules 1–6)](#fde-deep-dive-curriculum-modules-16)
  - [Module 1: Discovery, Scoping & Enterprise Architecture](#module-1-discovery-scoping--enterprise-architecture)
  - [Module 2: Production LLM Engineering & Agentic Workflows](#module-2-production-llm-engineering--agentic-workflows)
  - [Module 3: Enterprise RAG, Data Pipelines & Legacy Integration](#module-3-enterprise-rag-data-pipelines--legacy-integration)
  - [Module 4: Evaluation, Guardrails & Reliability Engineering](#module-4-evaluation-guardrails--reliability-engineering)
  - [Module 5: Deployment, Observability & LLMOps](#module-5-deployment-observability--llmops)
  - [Module 6: Customer Delivery, Handoff & Productization](#module-6-customer-delivery-handoff--productization)
- [Capstone Projects](#capstone-projects)
- [Interview & Portfolio Preparation](#interview--portfolio-preparation)
- [FAQ](#faq)
- [References](#references)

---

## Who These AI Engineering Courses Are For

These curricula are designed for engineers transitioning into production AI engineering:

- **Backend / Full-Stack Software Engineers** who know [APIs](https://en.wikipedia.org/wiki/API), databases, and cloud deployment, and want to master LLM orchestration, retrieval, and evaluation.
- **Data Scientists / ML Engineers** who know modeling and [Python](https://www.python.org/), and want to learn production systems, API integration, and rapid customer scoping.
- **Solutions Architects / Technical Consultants** who want to move from slide-deck architecture into writing, shipping, and debugging production AI code.

**Prerequisites:** Comfort with Python (or [TypeScript](https://www.typescriptlang.org/)), REST APIs, SQL, [Git](https://git-scm.com/), basic Docker, and reading API documentation.

---

## AI Market Roles Classified: Categories, Duties & Key Skills

The AI job market has split from a single "ML/AI Engineer" title into five distinct functional categories. Understanding where each role sits helps you see how an **FDE** bridges product engineering, customer systems, and reliability.

```mermaid
flowchart TD
    Root["AI Market Roles"] --> C1["1. Application & Agentic AI"]
    Root --> C2["2. Customer-Facing & Integration"]
    Root --> C3["3. Infrastructure & Reliability"]
    Root --> C4["4. Core Data, ML & Research"]
    Root --> C5["5. Product & Governance"]

    C1 --> R1["AI / GenAI App Engineer<br/>Agentic AI Developer<br/>Context / RAG Engineer"]
    C2 --> R2["Forward Deployed Engineer (FDE)<br/>AI Integration Engineer<br/>AI Solutions Architect"]
    C3 --> R3["MLOps / LLMOps / AgentOps<br/>AI Eval & Reliability Engineer"]
    C4 --> R4["AI Data Scientist<br/>ML Engineer<br/>AI Research Scientist"]
    C5 --> R5["AI Product Manager<br/>AI Governance & Safety"]
```

### Full Role Classification Table

| Category                          | Role                                            | What They Do                                                                                                   | Key Skills                                                                                     |
| :-------------------------------- | :---------------------------------------------- | :------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------- |
| **Application & Agentic AI**      | **AI / GenAI Application Engineer**             | Builds application-layer intelligence on top of foundation models, turning LLMs into reliable product features | Python/TypeScript, LLM APIs, structured outputs, RAG, evals, latency/cost tuning               |
| **Application & Agentic AI**      | **Agentic AI Developer**                        | Designs multi-step autonomous agents that plan, call tools/APIs, and execute workflows with human checkpoints  | Tool/function calling, MCP, [LangGraph](https://github.com/langchain-ai/langgraph)/[AutoGen](https://github.com/microsoft/autogen), state machines, error recovery                  |
| **Application & Agentic AI**      | **Context / RAG Engineer**                      | Architects retrieval pipelines so models receive accurate, permission-scoped enterprise context                | Document parsing/chunking, [vector DBs](https://en.wikipedia.org/wiki/Vector_database), hybrid search (dense + [BM25](https://en.wikipedia.org/wiki/Okapi_BM25)), reranking, ACLs           |
| **Customer-Facing & Integration** | **Forward Deployed AI Engineer (FDE)**          | Embeds with customers to scope ambiguous problems, integrate legacy systems, and ship production AI            | Full-stack/backend (Python, TS, [Go](https://go.dev/)), cloud/VPC, rapid prototyping, evals, client communication |
| **Customer-Facing & Integration** | **AI Orchestration / Integration Engineer**     | Connects AI workflows and agents into existing CRMs, ERPs, ticketing tools, and internal APIs                  | REST/[GraphQL](https://graphql.org/) APIs, [ETL](https://en.wikipedia.org/wiki/Extract,_transform,_load)/ELT, event-driven queues, [idempotency](https://en.wikipedia.org/wiki/Idempotence), auth/[RBAC](https://en.wikipedia.org/wiki/Role-based_access_control)                        |
| **Customer-Facing & Integration** | **AI Solutions Architect**                      | Leads pre-sales and enterprise system design, mapping business needs to compliant architectures and ROI        | AWS/GCP/Azure, security/compliance, cost modeling, stakeholder alignment                       |
| **Infrastructure & Reliability**  | **MLOps / LLMOps / AgentOps Engineer**          | Keeps models and agents reliable in production — monitoring drift, traces, GPU throughput, and token spend     | Docker, [Kubernetes](https://kubernetes.io/), CI/CD, Langfuse/Phoenix/OTel, [vLLM](https://github.com/vllm-project/vllm), [quantization](https://en.wikipedia.org/wiki/Quantization_(signal_processing))                           |
| **Infrastructure & Reliability**  | **AI Evaluation & Reliability Engineer**        | Builds golden datasets, automated LLM-as-a-judge suites, red-teaming tests, and CI/CD regression gates         | DeepEval, Promptfoo, RAGAS, statistical testing, adversarial/injection testing                 |
| **Core Data, ML & Research**      | **AI Data Scientist**                           | Prepares enterprise data for AI, designs experimentation, and defines business and evaluation metrics          | Statistics, SQL, Python, [A/B testing](https://en.wikipedia.org/wiki/A/B_testing), data pipelines, eval metric design                       |
| **Core Data, ML & Research**      | **Machine Learning (ML) Engineer**              | Fine-tunes open-weight models, runs post-training ([LoRA](https://en.wikipedia.org/wiki/Fine-tuning_(deep_learning)#Low-rank_adaptation)/[RLHF](https://en.wikipedia.org/wiki/Reinforcement_learning_from_human_feedback)/DPO), and optimizes inference serving             | [PyTorch](https://pytorch.org/), distributed training, fine-tuning, GPU optimization, serving stacks                   |
| **Core Data, ML & Research**      | **AI Research Scientist**                       | Advances core model capabilities (reasoning, multimodality, alignment) mostly at frontier labs                 | Deep learning theory, large-scale pretraining, novel architectures, math                       |
| **Product & Governance**          | **AI Product Manager**                          | Scopes probabilistic products, defines eval-driven acceptance criteria, and drives user adoption/ROI           | Product discovery, eval criteria, agent/copilot UX, business metrics                           |
| **Product & Governance**          | **AI Governance, Security & Safety Specialist** | Enforces data privacy ([PII](https://en.wikipedia.org/wiki/Personal_data)/[PHI](https://en.wikipedia.org/wiki/Protected_health_information)), compliance, bias audits, and guardrails against [prompt injection](https://en.wikipedia.org/wiki/Prompt_injection)              | AI risk frameworks, PII redaction, red-teaming, regulatory compliance                          |

> **Top 3 in-demand roles covering most of modern AI work:** **AI / GenAI Application Engineer** (product features, RAG, agents), **Forward Deployed AI Engineer (FDE)** (end-to-end customer scoping, integration, and shipping), and **MLOps / LLMOps Engineer** (production serving, observability, evals, and cost/latency reliability).

---

## Top 3 AI Role Course Blueprints

Below are the complete course blueprints — **outline, timeline, components, processes & terminology, and open-source software stack** — for all three top-demand AI roles.

### Course 1: AI / GenAI Application Engineer

- **Timeline:** 6–8 Weeks (10–12 hours/week)

| Dimension                   | Details                                                                                                                                                                                                                                                                                                         |
| :-------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Course Outline**          | **W1–2:** LLM APIs, structured outputs, prompt/context engineering<br>**W3–4:** Document parsing, chunking, hybrid RAG & reranking<br>**W5:** Tool calling, MCP, multi-step agent state machines<br>**W6:** Automated evals (RAG + agentic) & guardrails<br>**W7–8:** FastAPI backend + streaming UI + capstone |
| **Components Involved**     | LLM client/gateway, prompt registry, document parser & chunker, vector + BM25 index, cross-encoder reranker, agent state machine, eval runner                                                                                                                                                                   |
| **Processes & Terminology** | Context engineering, [JSON Schema](https://json-schema.org/) / structured outputs, semantic chunking, [embeddings](https://en.wikipedia.org/wiki/Word_embedding), hybrid search (dense + BM25 + RRF), reranking, tool/function calling, MCP, A2A (Agent-to-Agent), agent memory, faithfulness, groundedness, LLM-as-a-judge                                                                 |
| **Open-Source Software**    | **Core:** Python, [FastAPI](https://fastapi.tiangolo.com/), Pydantic, [LiteLLM](https://github.com/BerriAI/litellm)<br>**Agents/RAG:** LangGraph, [Google ADK](https://adk.dev/), [Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/overview/), [PydanticAI](https://ai.pydantic.dev/), [CrewAI](https://github.com/crewAIInc/crewAI), [LlamaIndex](https://github.com/run-llama/llama_index), [Docling](https://github.com/docling-project/docling), Unstructured, Qdrant, pgvector<br>**Evals & Tracing:** DeepEval, Promptfoo, RAGAS, Langfuse, Arize Phoenix, [Ollama](https://ollama.com/)                                             |

---

### Course 2: Forward Deployed AI Engineer (FDE)

- **Timeline:** 8–10 Weeks (10–15 hours/week) — _covered module-by-module in the [FDE Deep-Dive Curriculum](#fde-deep-dive-curriculum-modules-16) below_

| Dimension                   | Details                                                                                                                                                                                                                                                                                                                                                                                                                              |
| :-------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Course Outline**          | **W1:** Customer discovery, ROI/latency modeling, security triage<br>**W2–3:** Rapid prototyping, structured I/O, bounded tool-calling agents<br>**W4–5:** Enterprise RAG with ACLs & legacy SQL/ERP/API connectors<br>**W6:** Golden datasets, CI/CD evals, PII & prompt-injection guardrails<br>**W7–8:** VPC / air-gapped Docker & K8s deployment, OTel tracing<br>**W9–10:** Runbooks, SLA handoff, productization & 2 capstones |
| **Components Involved**     | Scoping & unit-economics sheet, legacy ETL/API adapters, ACL-filtered retriever, human-in-the-loop (HITL) approval queue, guardrail proxy, trace collector, containerized VPC stack                                                                                                                                                                                                                                                  |
| **Processes & Terminology** | Discovery & feasibility triage, unit economics (tokens/req, p95 latency), ACL-aware retrieval, idempotency & [dead-letter queues](https://en.wikipedia.org/wiki/Dead_letter_queue) (DLQ), [human-in-the-loop](https://en.wikipedia.org/wiki/Human-in-the-loop) (HITL), Zero-Data-Retention (ZDR), air-gapped deployment, runbooks & productization                                                                                                                                                                                         |
| **Open-Source Software**    | **Core:** Python, TypeScript, [C#](https://en.wikipedia.org/wiki/C_Sharp_(programming_language))/[.NET](https://dotnet.microsoft.com/), FastAPI, Pydantic, [PostgreSQL](https://www.postgresql.org/) + pgvector<br>**Orchestration & Data:** LangGraph, Google ADK, Microsoft Semantic Kernel, PydanticAI, Qdrant, Docling, [Dagster](https://dagster.io/)/[Airflow](https://airflow.apache.org/) (ETL)<br>**Security, Evals & Ops:** [Microsoft Presidio](https://github.com/microsoft/presidio) (PII), DeepEval, Promptfoo, Langfuse, OpenTelemetry, Docker, Kubernetes ([`k3s`](https://k3s.io/)), Terraform, vLLM, Ollama                                                          |

---

### Course 3: MLOps / LLMOps (AgentOps) Engineer

- **Timeline:** 6–8 Weeks (10–12 hours/week)

| Dimension                   | Details                                                                                                                                                                                                                                                                                                                                                  |
| :-------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Course Outline**          | **W1–2:** High-throughput open-weight model serving & quantization<br>**W3:** AI gateway, fallback routing, rate limiting & semantic caching<br>**W4–5:** Distributed tracing, token/cost accounting & infra monitoring<br>**W6:** CI/CD eval gates, red-teaming & guardrail enforcement<br>**W7–8:** Kubernetes autoscaling, canary rollouts & capstone |
| **Components Involved**     | GPU inference server, AI gateway/proxy, semantic cache, OTel collector & trace DB, metrics & alerting stack, CI/CD eval runner, policy/guardrail engine                                                                                                                                                                                                  |
| **Processes & Terminology** | Quantization (AWQ, GGUF, FP8), continuous batching & KV cache, TTFT (Time to First Token), TPOT (Time Per Output Token), model routing & fallbacks, semantic caching, prompt/model drift, red-teaming, canary rollouts, token budgeting                                                                                                                  |
| **Open-Source Software**    | **Serving & Gateways:** vLLM, Ollama, [Hugging Face TGI](https://github.com/huggingface/text-generation-inference), LiteLLM Proxy<br>**Observability:** OpenTelemetry, [OpenLIT](https://github.com/openlit/openlit), [OpenLLMetry](https://github.com/traceloop/openllmetry), Langfuse, Arize Phoenix, Prometheus, Grafana, [Loki](https://grafana.com/oss/loki/)<br>**Infra, CI & Security:** Docker, Kubernetes, [Helm](https://helm.sh/), [GitHub Actions](https://github.com/features/actions), Promptfoo, [Garak](https://github.com/NVIDIA/garak) (LLM vulnerability scanner)                                                  |

#### Where Classic MLOps Tools Fit (Feast, Kubeflow, MLflow & vLLM)

When an organization also trains or fine-tunes custom models (or combines predictive ML with LLMs), classic MLOps tools plug directly into the upstream half of the pipeline:

```mermaid
flowchart LR
    D["Raw Data / Events"] --> F["Feast<br/>(Feature Store)"]
    F --> K["Kubeflow<br/>(K8s Training & Fine-Tuning)"]
    K --> M["MLflow<br/>(Tracking & Model Registry)"]
    M --> V["vLLM / KServe<br/>(Inference Serving)"]
    V --> G["LiteLLM Gateway & App"]
```

- **[Feast](https://feast.dev/):** Supplies consistent offline/online features for ML models and real-time user/entity context for agents.
- **[Kubeflow](https://www.kubeflow.org/):** Orchestrates distributed training and LoRA/DPO fine-tuning pipelines on Kubernetes.
- **[MLflow](https://mlflow.org/):** Tracks experiments, versions models in a central registry, and logs GenAI prompts/evals.
- **[vLLM](https://github.com/vllm-project/vllm):** Serves the resulting open-weight or fine-tuned models at high throughput behind your AI gateway.

> **AIOps (AI-for-SRE) vs. LLMOps:** **LLMOps** (this track) focuses on *operating AI/LLM systems* reliably—serving, tracing, evals, and cost control. **AIOps** is the reverse: *using AI/ML to automate IT and SRE operations* (log anomaly detection, alert correlation, and Kubernetes incident triage with tools like **[K8sGPT](https://k8sgpt.ai/)** and **[HolmesGPT](https://github.com/robusta-dev/holmesgpt)**).

---

## How FDE Differs from Other AI Roles

Companies often confuse Forward Deployed Engineers with Solutions Architects or ML Engineers. In practice, an FDE owns **end-to-end production code** inside the customer's real environment.

| Dimension                   | AI Research / ML Engineer            | Solutions Architect                        | AI Forward Deployed Engineer (FDE)                  |
| :-------------------------- | :----------------------------------- | :----------------------------------------- | :-------------------------------------------------- |
| **Primary goal**            | Train, fine-tune, and improve models | Design reference architectures & pre-sales | Ship working, integrated AI systems for a customer  |
| **Writes production code?** | Model training/serving code          | Rarely (mostly POCs & diagrams)            | **Yes — daily** (pipelines, APIs, UIs, evals)       |
| **Customer interaction**    | Minimal / internal stakeholders      | High (pre-sales & workshops)               | **Very high** (embedded with customer teams)        |
| **Success metric**          | Benchmark accuracy, latency          | Deal closure, technical sign-off           | **Production adoption, ROI, reliability**           |
| **Ambiguity tolerance**     | Medium (defined datasets)            | High (business requirements)               | **Extreme** (messy data, shifting goals, legacy IT) |

---

## The FDE Engagement Lifecycle

Every FDE engagement runs in tight loops that tie discovery, prototyping, and evaluation directly to customer data.

```mermaid
flowchart LR
    A[1. Discovery & Scoping] --> B[2. Rapid Prototype]
    B --> C[3. Data & Legacy Integration]
    C --> D[4. Evals & Guardrails]
    D --> E[5. Production & Observability]
    E --> F[6. Handoff & Productization]
    D -.->|Fails eval threshold| B
    F -.->|Reusable patterns| A
```

---

## FDE Deep-Dive Curriculum (Modules 1–6)

The six modules below break down **Course 2 (Forward Deployed AI Engineer)** into week-by-week learning objectives, architecture patterns, code/config templates, and hands-on labs.

### Module 1: Discovery, Scoping & Enterprise Architecture

**Goal:** Turn a vague executive request (_"We want an AI copilot for our operations team"_) into a bounded engineering specification with measurable success criteria.

#### What You Will Learn

1. **Problem Qualification:** Distinguishing problems that actually need an LLM/agent from problems better solved with deterministic rules, SQL queries, or classic classification.
2. **Build vs. Prompt vs. Fine-Tune Decision Matrix:** Knowing when to use zero-shot/few-shot prompting, RAG, tool-calling agents, or fine-tuning.
3. **Unit Economics & Latency Budgeting:** Estimating tokens per request, cache hit rates, p95 latency budgets, and monthly API/GPU costs before writing code.
4. **Security & Compliance Triage:** Identifying PII/PHI boundaries, VPC vs. SaaS API constraints, data residency, and RBAC requirements on day one.

#### Approach Decision Matrix

| Need                                        | Recommended Approach                   | Why                                                              |
| :------------------------------------------ | :------------------------------------- | :--------------------------------------------------------------- |
| Domain knowledge changes daily              | **RAG + Hybrid Search**                | Avoids stale weights; easy to update & cite sources              |
| Strict JSON schema / classification         | **Structured Outputs + Few-Shot**      | Fast, cheap, deterministic schema enforcement                    |
| Multi-step actions across APIs              | **Tool-Calling Agent (State Machine)** | Bounded control flow with human-in-the-loop checkpoints          |
| Specific tone, format, or ultra-low latency | **Fine-Tuned Small Model**             | Cuts prompt tokens and reduces p95 latency after evals stabilize |

#### Module 1 Lab

Write a 2-page **Technical Scoping Document** for a fictional insurance claims triage assistant: define inputs/outputs, failure modes, latency SLA (< 3s), cost-per-claim ceiling, and human-in-the-loop escalation rules.

#### Top 3 Open-Source Tools (Discovery, Diagramming & Rapid Demos)

1. **[Excalidraw](https://excalidraw.com/)** — Interactive architecture whiteboarding with customer engineering teams.
2. **[Mermaid](https://mermaid.js.org/)** — Version-controlled architecture & sequence diagrams directly in Markdown/Git.
3. **[Open WebUI](https://github.com/open-webui/open-webui)** (or **[Gradio](https://www.gradio.app/)**) — Spin up stakeholder-facing chat/workflow prototypes in minutes.

---

### Module 2: Production LLM Engineering & Agentic Workflows

**Goal:** Build deterministic, debuggable LLM workflows and agents with explicit state and schema validation.

#### What You Will Learn

1. **Structured Outputs & Validation:** Enforcing strict schemas using Pydantic / JSON Schema, automatic retries with validation error feedback, and fallback parsing.
2. **Context Engineering:** Managing system prompts, dynamic few-shot example injection, context window budgets, and prompt caching.
3. **Tool Calling & MCP (Model Context Protocol):** Designing clean, idempotent tool interfaces with clear parameter descriptions and explicit error messages that the model can recover from.
4. **Bounded Agent Control Flow & Agent-Making Mechanics:** Designing complete agents—system instructions, tool/MCP bindings, short- and long-term memory, sub-agent delegation, **A2A (Agent-to-Agent)** interoperability, session state, max-step limits, and human approval gates for destructive actions.
5. **Prompt Versioning:** Separating prompts from application code so iterations can be A/B tested and rolled back safely.

#### Key Pattern: Safe Tool Execution Wrapper

Every tool exposed to an LLM in an enterprise environment should enforce:

- **Read vs. Write separation** (read tools auto-execute; write/delete tools require confirmation or dry-run).
- **Schema validation** before hitting downstream APIs.
- **Structured error returns** (return actionable error strings to the model instead of crashing the agent loop).

```python
from pydantic import BaseModel, Field

class RefundRequest(BaseModel):
    order_id: str = Field(..., pattern=r"^ORD-\d{6}$")
    amount_usd: float = Field(..., gt=0, le=5000)
    reason: str = Field(..., min_length=5)

def execute_refund_tool(payload: dict) -> dict:
    try:
        req = RefundRequest(**payload)
    except Exception as e:
        return {"status": "validation_error", "message": str(e)}

    if req.amount_usd > 100:
        return {"status": "requires_human_approval", "order_id": req.order_id}

    # Execute idempotent refund API call here
    return {"status": "approved", "order_id": req.order_id}
```

#### Module 2 Lab

Build a **Customer Support Triage Agent** that classifies incoming tickets, queries a mock order database via a read-only tool, drafts a response matching a strict JSON schema, and routes refunds above USD 100 to a human-approval queue.

#### Top 3 Open-Source Agent-Making Frameworks & Enterprise SDKs

- **Top 3 Free / Open-Source Agent Frameworks:**
  1. **[LangGraph](https://github.com/langchain-ai/langgraph)** — Directed state graphs with durable checkpointing, human-in-the-loop pause/resume, and cyclic multi-agent control.
  2. **[CrewAI](https://github.com/crewAIInc/crewAI)** — Role-based multi-agent orchestration (_Crews_ + event-driven _Flows_) for rapid hierarchical task delegation.
  3. **[PydanticAI](https://ai.pydantic.dev/)** — Type-safe, lightweight Python agent framework guaranteeing validated Pydantic outputs and durable execution (Temporal/DBOS/Prefect). _(Also notable: **[AutoGen](https://github.com/microsoft/autogen)** for conversational multi-agent messaging, transitioning into the Microsoft Agent Framework, and **[LlamaIndex (`AgentWorkflow`)](https://github.com/run-llama/llama_index)** for data-centric RAG agents.)_
- **Enterprise & Cloud-Native Agent SDKs:**
  1. **[Google Agent Development Kit (ADK)](https://adk.dev/)** — Open-source, code-first framework (Python, Java, Go, TypeScript) with native multimodality, **MCP** & **A2A** support, built-in local dev UI, and trajectory evaluation.
  2. **[Microsoft Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/overview/)** — Open-source enterprise SDK (C#/.NET, Java, Python) for integrating plugins, planners, memory connectors, and multi-agent orchestration into corporate backends.

---

### Module 3: Enterprise RAG, Data Pipelines & Legacy Integration

**Goal:** Connect AI systems to real enterprise data: messy PDFs, spreadsheets, legacy ERPs, and permissioned internal wikis. Most enterprise RAG prototypes stall in week two when a multi-column PDF table breaks naive chunking or an employee sees restricted HR chunks—both issues this module solves upfront.

#### What You Will Learn

1. **Document Ingestion & Parsing:** Handling multi-column PDFs, tables, scanned [OCR](https://en.wikipedia.org/wiki/Optical_character_recognition) documents, and HTML/Markdown without losing structural context.
2. **Chunking & Metadata Strategy:** Semantic and structural chunking (preserving section headers, document IDs, timestamps, and source URLs).
3. **Hybrid Retrieval & Reranking:** Combining dense vector search with BM25 lexical search (Reciprocal Rank Fusion) followed by a cross-encoder reranker.
4. **Permission-Aware Retrieval (ACLs):** Filtering retrieved chunks by user roles and document permissions _at query time_ so users never see data they cannot access.
5. **Legacy System Connectors:** Writing resilient ETL/API adapters with rate-limiting, pagination, idempotency keys, and dead-letter queues.

#### Retrieval Pipeline Blueprint

```mermaid
flowchart TD
    Q[User Query + User ACLs] --> E[Query Rewrite / Expansion]
    E --> V[Dense Vector Search + ACL Filter]
    E --> B[BM25 Keyword Search + ACL Filter]
    V --> F[Reciprocal Rank Fusion]
    B --> F
    F --> R[Cross-Encoder Reranker]
    R --> C[Top-K Cited Context]
    C --> G[LLM Generation with Citations]
```

#### Module 3 Lab

Ingest a mixed corpus (50+ technical PDFs with tables + Markdown docs + a [SQLite](https://www.sqlite.org/) product catalog), implement hybrid search with metadata/ACL filtering (`department = "engineering"` vs. `"finance"`), and enforce inline source citations in every generated answer.

#### Top 3 Open-Source Tools (Parsing & Vector Databases)

- **Document Parsing:** **[Unstructured](https://github.com/Unstructured-IO/unstructured)** (65+ file formats), **[Docling](https://github.com/docling-project/docling)** (layout & table extraction), **[Marker](https://github.com/VikParuchuri/marker)** (fast PDF-to-Markdown).
- **Vector Databases:** **[Qdrant](https://qdrant.tech/)** (Rust-based hybrid search & payload ACL filtering), **[pgvector](https://github.com/pgvector/pgvector)** (PostgreSQL-native vectors + relational ACLs), **[Milvus](https://milvus.io/)** (distributed billion-scale vector store). _(All-in-one self-hosted alternative: **[RAGFlow](https://github.com/infiniflow/ragflow)**.)_

---

### Module 4: Evaluation, Guardrails & Reliability Engineering

**Goal:** Replace _"looks good to me"_ vibe-checking with automated, quantitative quality gates.

#### What You Will Learn

1. **Building Golden Datasets:** Curating 50–200 representative test cases with customer SMEs, covering happy paths, edge cases, and adversarial inputs.
2. **Deterministic + LLM-as-a-Judge Evals:**
   - **Deterministic:** JSON validity, regex/format checks, tool-call argument matching, latency, and cost thresholds.
   - **LLM-as-a-Judge:** Faithfulness (grounded in context), answer relevance, tone, and policy compliance.
3. **RAG-Specific Metrics:** Measuring retrieval precision/recall separately from generation faithfulness so you know whether to fix the retriever or the prompt.
4. **Guardrails & Security:** PII detection/redaction before external API calls, prompt-injection resilience, and output toxicity/policy checks.
5. **CI/CD Eval Gates:** Running regression suites automatically on every prompt or model change.

```yaml
# promptfooconfig.yaml — Minimal CI/CD regression gate
prompts:
  - file://prompts/triage_v2.txt
providers:
  - openai:gpt-4o-mini
tests:
  - vars:
      ticket: "Refund order ORD-123456 for USD 45 — damaged item"
    assert:
      - type: is-json
      - type: llm-rubric
        value: "Response cites policy section and routes to auto-approve"
```

#### Module 4 Lab

Create a 50-case evaluation dataset for your Module 3 RAG pipeline using **Promptfoo** or **DeepEval**. Measure baseline faithfulness and retrieval recall, change chunking/reranking, and prove the improvement quantitatively in a markdown report.

#### Top 3 Open-Source Tools (Evaluation & Guardrails)

- **Evaluation:** **[DeepEval](https://github.com/confident-ai/deepeval)** (pytest-style LLM/agent unit tests), **[RAGAS](https://github.com/explodinggradients/ragas)** (RAG triad: context precision, recall, faithfulness), **[Promptfoo](https://github.com/promptfoo/promptfoo)** (CLI-first CI/CD regression & red-teaming).
- **Guardrails & Security:** **[Microsoft Presidio](https://github.com/microsoft/presidio)** (PII detection/redaction), **[NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)** (programmable input/output rails), **[Garak](https://github.com/NVIDIA/garak)** (automated LLM vulnerability & prompt-injection scanner).

---

### Module 5: Deployment, Observability & LLMOps

**Goal:** Run AI services reliably in customer cloud/VPC environments with full visibility into cost, latency, and failures.

#### What You Will Learn

1. **LLM Tracing & Observability:** Instrumenting every LLM call, tool invocation, and retrieval step with OpenTelemetry, Langfuse, or Arize Phoenix.
2. **Cost & Rate-Limit Management:** Token accounting per tenant/user, semantic or exact-match caching, and fallback routing across model providers.
3. **Enterprise Deployment Topologies:**
   - **SaaS with Private Link / Zero-Data-Retention (ZDR)**
   - **Customer VPC (AWS/GCP/Azure)** via Docker, Kubernetes, and Terraform
   - **Air-Gapped / On-Prem** serving open-weight models via vLLM or Ollama
4. **Feedback Loops:** Capturing explicit user thumbs-up/down and implicit signals (edits, copy-paste, escalations) directly linked to trace IDs.

> **Related reading:** For a detailed comparison of self-hosted tracing platforms, see _Open-Source LLM Observability Tools Compared_ (companion draft in this series).

```yaml
# docker-compose.yml — Local / VPC starter (Gateway + Vector DB + Local LLM)
services:
  litellm:
    image: ghcr.io/berriai/litellm:main-latest
    ports: ["4000:4000"]
    volumes: ["./litellm_config.yaml:/app/config.yaml"]
    command: ["--config", "/app/config.yaml"]
  qdrant:
    image: qdrant/qdrant:latest
    ports: ["6333:6333"]
  ollama:
    image: ollama/ollama:latest
    ports: ["11434:11434"]
```

For production GPU clusters (Course 2 W7–8 & Course 3), deploy open-weight models on **Kubernetes** with **vLLM** behind your AI gateway:

```yaml
# k8s-vllm.yaml — Open-weight model serving on Kubernetes (GPU node)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm-llama
spec:
  replicas: 1
  selector:
    matchLabels: { app: vllm-llama }
  template:
    metadata:
      labels: { app: vllm-llama }
    spec:
      containers:
        - name: vllm
          image: vllm/vllm-openai:latest
          args:
            [
              "--model",
              "meta-llama/Llama-3.1-8B-Instruct",
              "--max-model-len",
              "8192"
            ]
          ports: [{ containerPort: 8000 }]
          resources:
            limits:
              nvidia.com/gpu: "1"
---
apiVersion: v1
kind: Service
metadata:
  name: vllm-llama
spec:
  selector: { app: vllm-llama }
  ports:
    - port: 8000
      targetPort: 8000
```

#### Module 5 Lab

Containerize your Module 2–4 application with Docker Compose, wire up **Langfuse** or **Arize Phoenix** for full trace inspection (prompts, retrieved chunks, token cost, latency), and configure a fallback model route when the primary provider returns a 429/5xx error.

#### Top 3 Open-Source Tools (Serving & Observability)

- **Model Serving:** **[vLLM](https://github.com/vllm-project/vllm)** (PagedAttention high-throughput serving), **[SGLang](https://github.com/sgl-project/sglang)** (fast structured/JSON & prefix-cached serving), **[Ollama](https://ollama.com/)** (`llama.cpp`-based local/air-gapped serving).
- **Observability & Tracing:** **[Langfuse](https://langfuse.com/docs)** (traces, prompt versioning, evals, cost), **[Arize Phoenix](https://docs.arize.com/phoenix/)** (OTel/OpenInference tracing & RAG debugging), **[OpenLIT](https://github.com/openlit/openlit)** (OTel-native LLM + GPU metrics). _(Plus **[LiteLLM Proxy](https://github.com/BerriAI/litellm)** for multi-provider routing.)_

---

### Module 6: Customer Delivery, Handoff & Productization

**Goal:** Ensure the customer team can operate the system without you — and feed lessons back into your company's core platform.

#### What You Will Learn

1. **Operational Runbooks & SLAs:** Documenting failure modes, model-deprecation procedures, key rotation, and alert thresholds.
2. **Change Management & User Training:** Running pilot cohorts, collecting structured SME feedback, and setting realistic expectations around probabilistic outputs.
3. **Productization:** Identifying when a custom customer script should be abstracted into a reusable connector, eval template, or platform feature.

#### Module 6 Lab

Write a **Production Handoff Package** for your capstone system: architecture diagram, incident runbook, eval regression checklist, and a 1-page proposal extracting two reusable platform components from the engagement.

#### Top 3 Open-Source Tools (Infra Handoff & Monitoring)

1. **[Terraform](https://www.terraform.io/)** / **[OpenTofu](https://opentofu.org/)** — Reproducible VPC, Kubernetes, and secret provisioning for customer environments.
2. **[Kubernetes](https://kubernetes.io/)** (**[k3s](https://k3s.io/)** / **[Helm](https://helm.sh/)**) — Portable container orchestration across cloud VPCs and on-prem clusters.
3. **[Prometheus](https://prometheus.io/)** + **[Grafana](https://grafana.com/)** — Production SLA alerting, latency/error dashboards, and infrastructure health monitoring.

---

## Capstone Projects

To prove FDE readiness, build **at least two** end-to-end systems from scratch and document their architecture and eval results:

1. **Enterprise Policy & Compliance Copilot (RAG + ACLs):**
   - Multi-format ingestion (PDFs with tables + DOCX)
   - Role-based access control enforced at retrieval time
   - Automated citation verification + 50-question eval suite
2. **Legacy Operations Triage Agent (Tool Calling + Human-in-the-Loop):**
   - Connects to a mock ticketing API + SQL inventory DB
   - Enforces read/write tool boundaries and approval queues
   - Full OpenTelemetry/Langfuse trace dashboard + cost-per-ticket report
3. **Air-Gapped Document Extraction Pipeline (Local Models + Structured Output):**
   - Runs locally via vLLM/Ollama with zero external API calls
   - Extracts structured JSON from messy invoices/contracts with Pydantic validation and confidence scoring

---

## Interview & Portfolio Preparation

FDE interviews test **speed, judgment, and communication** as much as coding:

| Interview Round                | What They Test                                                             | How to Prepare                                                            |
| :----------------------------- | :------------------------------------------------------------------------- | :------------------------------------------------------------------------ |
| **System Design (AI)**         | Scoping ambiguity, RAG vs. fine-tuning, latency/cost math, evals           | Practice whiteboarding the 6-stage FDE lifecycle in 35 minutes            |
| **Live Build / Debugging**     | Shipping a working API/agent quickly under shifting requirements           | Build 2–3 FastAPI + LLM + eval projects from scratch under a 90-min timer |
| **Customer Simulation**        | Handling pushback, unclear goals, security objections, non-technical execs | Practice translating technical trade-offs into business risk and ROI      |
| **Code & Architecture Review** | Clean abstractions, error handling, observability                          | Publish your capstones on GitHub with READMEs, diagrams, and eval reports |

---

## FAQ

**Which should I choose: AI Engineer, FDE, or LLMOps?**
Choose **AI / GenAI Application Engineer** if you want to build core AI product features (RAG, agents, APIs). Choose **Forward Deployed AI Engineer (FDE)** if you want end-to-end ownership spanning customer discovery, legacy integration, and production shipping. Choose **MLOps / LLMOps Engineer** if you prefer infrastructure, model serving, observability, and cost/latency optimization.

**Can I complete these courses using only free, open-source tools?**
Yes. Every track can be built 100% with open-source software—using **Ollama** or **vLLM** for local/open-weight models, **Qdrant** or **pgvector** for retrieval, **Promptfoo** / **DeepEval** for evals, and **Langfuse** / **Arize Phoenix** for tracing.

**Do I need a PhD or deep ML research background to become an AI FDE?**
No. FDE roles prioritize strong software engineering fundamentals, systems thinking, data integration, and customer communication over publishing papers or training foundation models from scratch.

**Should I learn Python or TypeScript for AI FDE roles?**
Python is the default for data pipelines, RAG, evals, and ML serving. TypeScript is common for customer-facing web apps and full-stack AI products. Knowing Python well plus enough TypeScript to debug a frontend/API is ideal.

**How long does it take to complete this curriculum?**
If you already have a software engineering or data background, expect **6–10 weeks** at 10–15 hours per week (roughly 1 week per module plus 2–4 weeks for capstones).

**What makes an FDE portfolio stand out to hiring managers?**
Evaluation rigor and operational realism. Anyone can build a chatbot demo in a weekend; showing ACL-aware retrieval, automated eval scores, cost/latency benchmarks, and trace screenshots proves you can ship in production.

---

## References

### Core Standards, Prototyping & Agent Frameworks

- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [Model Context Protocol (MCP) Documentation](https://modelcontextprotocol.io/)
- [Pydantic Documentation](https://docs.pydantic.dev/)
- [LangGraph](https://github.com/langchain-ai/langgraph)
- [LlamaIndex](https://github.com/run-llama/llama_index)
- [CrewAI](https://github.com/crewAIInc/crewAI)
- [PydanticAI](https://ai.pydantic.dev/)
- [AutoGen](https://github.com/microsoft/autogen)
- [Google Agent Development Kit (ADK)](https://adk.dev/)
- [Microsoft Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/overview/)
- [Excalidraw](https://excalidraw.com/)
- [Mermaid](https://mermaid.js.org/)
- [Open WebUI](https://github.com/open-webui/open-webui)
- [Gradio](https://www.gradio.app/)

### Serving, Gateways & Infrastructure

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [Ollama](https://ollama.com/)
- [LiteLLM Proxy](https://github.com/BerriAI/litellm)
- [Feast](https://feast.dev/)
- [Kubeflow](https://www.kubeflow.org/)
- [MLflow](https://mlflow.org/)
- [Terraform](https://www.terraform.io/) / [OpenTofu](https://opentofu.org/)
- [Kubernetes](https://kubernetes.io/) / [k3s](https://k3s.io/) / [Helm](https://helm.sh/)
- [Prometheus](https://prometheus.io/)
- [Grafana](https://grafana.com/)

### RAG, Parsing & Vector Databases

- [Unstructured](https://github.com/Unstructured-IO/unstructured)
- [Docling](https://github.com/docling-project/docling)
- [Marker](https://github.com/VikParuchuri/marker)
- [Qdrant](https://qdrant.tech/)
- [pgvector](https://github.com/pgvector/pgvector)
- [Milvus](https://milvus.io/)
- [RAGFlow](https://github.com/infiniflow/ragflow)

### Evaluation, Security & Observability

- [Langfuse Documentation](https://langfuse.com/docs)
- [Arize Phoenix Documentation](https://docs.arize.com/phoenix/)
- [OpenLIT](https://github.com/openlit/openlit)
- [DeepEval](https://github.com/confident-ai/deepeval)
- [Promptfoo](https://github.com/promptfoo/promptfoo)
- [RAGAS](https://github.com/explodinggradients/ragas)
- [Microsoft Presidio](https://github.com/microsoft/presidio)
- [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)
- [Garak LLM Vulnerability Scanner](https://github.com/NVIDIA/garak)

### Related Posts

- [Open-Source Observability Platforms Compared]({% post_url open-source-observability-platform-comparison %})
- [Distributed Tracing Tools Compared]({% post_url open-source-distributed-tracing-tools-compared %})
- _Open-Source LLM Observability Tools Compared_ (companion draft in `_drafts/open-source-llm-observability-tools-compared.md` — replace with `post_url` once published)

---

_Last verified: December 2026. Focus on durable engineering principles (scoping, clean interfaces, automated evals, and observability) over any single framework._
