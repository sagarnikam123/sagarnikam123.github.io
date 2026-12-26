---
title: "Open-Source LLM Observability: Langfuse, Phoenix, OpenLIT & More"
description: "Compare open-source LLM observability, tracing, evaluation, and gateway tools: Langfuse, Arize Phoenix, OpenLIT, Helicone, DeepEval, RAGAS, and Promptfoo."
author: sagarnikam123
date: 2026-10-08 12:00:00 +0530
categories: [Observability, AI]
tags: [llm-observability, ai-tracing, langfuse, arize-phoenix, opentelemetry-llm]
mermaid: true
toc: true
image:
  path: assets/img/posts/20261008/open-source-llm-observability-tools.webp
  lqip: data:image/webp;base64,UklGRpQAAABXRUJQVlA4IIgAAAAwBQCdASogACAAPzGEuVOuqSYisAwB0CYJYwAD4qd+/h9yHQja+S60IVxvStCxGv5EgAD++qUg3nTjgSX8if6tferPzNpTt+WKKwp3+0fLcUVgagOpCPY+pfTEMyFhGq0Mx6QJokc1peYolMZ1KzY88fA/5i57HGDIk57/Cv2mnC/ZCp1lRQAA
  alt: Open Source LLM Observability Tools Compared
---

Use **Langfuse** for full self-hosted LLM observability and prompt management, **Arize Phoenix** for evaluation-heavy OpenTelemetry workflows, **OpenLIT** for zero-code OTel tracing with GPU monitoring, and **Helicone** if you want an AI gateway first. This guide compares self-hostable LLM observability platforms, instrumentation standards (OpenInference, OpenLLMetry, OTel GenAI), and evaluation frameworks (DeepEval, RAGAS, Promptfoo) across architecture, tracing, cost tracking, and self-hosting.

> Traditional observability (Prometheus, Jaeger, Loki) tells you that your API is slow. LLM observability tells you *why*: which prompt template produced a hallucination, which retrieval step returned irrelevant context, and how much that 4000-token completion cost.

## TL;DR: Quick Recommendations

| Use case | Best fit | Runner-up |
| :--- | :--- | :--- |
| **Full LLM observability platform (self-hosted)** | Langfuse | Arize Phoenix |
| **OTel-native, send to existing backend** | OpenLIT | OpenLLMetry |
| **AI gateway + observability + routing** | Helicone | LiteLLM |
| **Lightweight tracing + prompt management** | Lunary | Langfuse |
| **LLM evaluation in CI/CD (pytest-style)** | DeepEval | Promptfoo |
| **RAG-specific evaluation metrics** | RAGAS | DeepEval |
| **Existing Grafana/Prometheus stack** | OpenLIT | Phoenix (OTel export) |
| **Session replay + user feedback loops** | Langfuse | Phoenix |
| **Apache 2.0 license required** | OpenLIT / Phoenix | Helicone |

> Jump to [Section 1](#section-1-llm-observability-platforms) for platform comparison or [When to Use What](#when-to-use-what) for the full decision table.

**Excluded:** LangSmith (commercial, not self-hostable), Braintrust (commercial core), Weights & Biases (commercial). For infrastructure observability (metrics, logs, traces for your services), see [Open-Source Observability Platforms Compared]({% post_url 2026-09-07-open-source-observability-platform-comparison %}). For distributed tracing of non-LLM services, see [Distributed Tracing Tools Compared]({% post_url 2026-09-04-open-source-distributed-tracing-tools-compared %}). For reducing token spend directly in prompts and models, see [Reduce AI Token Usage]({% post_url 2026-09-28-reduce-ai-token-usage-part1-techniques %}).

---

## Table of Contents

- [Scope & Why LLM Observability Is Different](#scope--why-llm-observability-is-different)
- [Legend](#legend)
- [Section 1: LLM Observability Platforms](#section-1-llm-observability-platforms)
  - [The Candidates](#the-candidates)
  - [Feature Comparison](#feature-comparison)
  - [Architecture & Self-Hosting](#architecture--self-hosting)
  - [When to Use What](#when-to-use-what)
  - [Known Limitations](#known-limitations)
- [Section 2: LLM Instrumentation Libraries & Standards](#section-2-llm-instrumentation-libraries--standards)
- [Section 3: LLM Evaluation Frameworks](#section-3-llm-evaluation-frameworks)
- [Section 4: AI Gateways with Observability](#section-4-ai-gateways-with-observability)
- [Section 5: How LLM Observability Connects to Infrastructure Observability](#section-5-how-llm-observability-connects-to-infrastructure-observability)
- [FAQ](#faq)
- [References](#references)

---

## Scope & Why LLM Observability Is Different

Traditional observability tracks request latency, error rates, and resource usage. LLM observability adds:

| Dimension | Traditional observability | LLM observability |
| :--- | :--- | :--- |
| **What you trace** | HTTP requests, DB queries, queue messages | LLM calls, tool invocations, retrieval steps, agent reasoning |
| **Key metrics** | Latency, error rate, throughput | Token count, cost, hallucination rate, relevance score |
| **Debugging** | Stack traces, logs | Prompt/completion pairs, retrieval context, chain-of-thought |
| **Evaluation** | Unit tests, integration tests | LLM-as-judge, human feedback, RAG metrics (faithfulness, relevance) |
| **Cost** | Compute + storage | Per-token pricing across providers (USD 0.01–60/M tokens) |

---

## Legend

| Symbol | Meaning |
| :---: | :--- |
| ✅ | Supported / available |
| ◐ | Partial support or requires integration |
| ⭐ | Particular strength or best-in-class |
| — | Not supported |

---

## Section 1: LLM Observability Platforms

These are self-hostable platforms that provide tracing, analytics, and debugging for LLM applications *(GitHub star counts below are approximate snapshots as of December 2026; check each repo for live numbers)*.

### The Candidates

<div style="overflow-x: auto;" markdown="1">

| Platform | GitHub | License | Since | Stars | What it does |
| :--- | :--- | :--- | :--- | ---: | :--- |
| **[Arize Phoenix](https://phoenix.arize.com/)** | [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix) | Elastic License 2.0 (self-host free) | 2023 | ~12.6k | AI observability platform: tracing, evaluation, datasets, prompt experiments |
| **[Langfuse](https://langfuse.com/)** | [langfuse/langfuse](https://github.com/langfuse/langfuse) | MIT (core) / EE features | 2023 | ~38.6k | LLM engineering platform: tracing, prompt management, evaluation, cost tracking, datasets |
| **[OpenLIT](https://openlit.io/)** | [openlit/openlit](https://github.com/openlit/openlit) | Apache 2.0 | 2024 | ~3.1k | OTel-native AI observability: auto-instrumentation for 50+ LLM providers, GPU monitoring, guardrails, vault |
| **[Helicone](https://helicone.ai/)** | [Helicone/helicone](https://github.com/Helicone/helicone) | Apache 2.0 | 2023 | ~6k | AI gateway and observability: proxy-based logging, cost analytics, caching, rate limiting, routing |
| **[Lunary](https://lunary.ai/)** | [lunary-ai/lunary](https://github.com/lunary-ai/lunary) | Apache 2.0 | 2023 | — | LLM observability and prompt management: tracing, analytics, evaluations, user tracking |

</div>

### Feature Comparison

| Capability | Phoenix | Langfuse | OpenLIT | Helicone | Lunary |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **LLM call tracing** | ⭐ | ⭐ | ⭐ | ⭐ | ✅ |
| **Agent/chain tracing** | ⭐ | ⭐ | ✅ | ◐ | ✅ |
| **Token & cost tracking** | ✅ | ⭐ | ✅ | ⭐ | ✅ |
| **Prompt management** | ✅ | ⭐ | ✅ | ◐ | ✅ |
| **Evaluation / scoring** | ⭐ | ⭐ | ✅ | ◐ | ✅ |
| **Datasets & experiments** | ⭐ | ⭐ | ◐ | — | ◐ |
| **User session tracking** | ◐ | ⭐ | ◐ | ✅ | ✅ |
| **Human feedback collection** | ✅ | ⭐ | ◐ | ◐ | ✅ |
| **OpenTelemetry native** | ⭐ | ✅ (ingestion) | ⭐ | ◐ | ◐ |
| **LLM-as-judge evals** | ⭐ | ✅ | ✅ | — | ◐ |
| **Guardrails / safety** | ◐ | ◐ | ⭐ | ◐ | — |
| **GPU monitoring** | — | — | ⭐ | — | — |
| **Multi-provider routing** | — | — | — | ⭐ | — |
| **Caching / rate limiting** | — | — | — | ⭐ | — |
| **API key vault** | — | — | ⭐ | — | — |
| **Built-in playground** | ⭐ | ✅ | ✅ | ◐ | ✅ |
| **Self-hostable** | ✅ | ✅ | ✅ | ✅ | ✅ |

### Architecture & Self-Hosting

| Platform | Language | Storage | Self-host complexity | Docker Compose | External deps |
| :--- | :--- | :--- | :--- | :---: | :--- |
| Phoenix | Python | SQLite (dev) / PostgreSQL (prod) | Low | ✅ | PostgreSQL |
| Langfuse | TypeScript | PostgreSQL + ClickHouse | Medium | ✅ | PostgreSQL, ClickHouse, Redis |
| OpenLIT | Python + TS | ClickHouse | Low-Medium | ✅ | ClickHouse |
| Helicone | TypeScript | ClickHouse + Supabase | Medium | ✅ | PostgreSQL, ClickHouse, Kafka |
| Lunary | TypeScript | PostgreSQL | Low | ✅ | PostgreSQL |

### When to Use What

| If you need... | Best fit | Runner-up |
| :--- | :--- | :--- |
| **Full evaluation + experiments workflow** | Phoenix | Langfuse |
| **Best prompt management + versioning** | Langfuse | Lunary |
| **OTel-native, export to existing Grafana/Prometheus** | OpenLIT | Phoenix |
| **AI gateway (routing, caching, rate limiting) + observability** | Helicone | LiteLLM + OpenLIT |
| **Simplest self-hosted (fewest deps)** | Lunary | Phoenix (SQLite mode) |
| **Team collaboration (annotations, feedback)** | Langfuse | Phoenix |
| **GPU monitoring alongside LLM tracing** | OpenLIT | — |
| **Multi-provider cost optimization** | Helicone | Langfuse (cost tracking) |
| **Apache 2.0 license** | OpenLIT / Helicone / Lunary | — |
| **Largest community / ecosystem integrations** | Langfuse | Phoenix |

### Known Limitations

| Platform | Key limitation |
| :--- | :--- |
| **Phoenix** | Elastic License 2.0 (not OSI-approved); evaluation features are its strength, tracing UI less mature than Langfuse |
| **Langfuse** | MIT core but some features EE-gated; ClickHouse dependency adds self-host complexity; not OTel-native at the core |
| **OpenLIT** | Younger project; evaluation features less mature than Phoenix/Langfuse; smaller community |
| **Helicone** | Proxy-based architecture adds network latency; built primarily as an AI gateway with logging, so prompt and evaluation features are limited |
| **Lunary** | Smaller community; fewer integrations than Langfuse or Phoenix; basic evaluation features |

---

## Section 2: LLM Instrumentation Libraries & Standards

These libraries do not store data; they instrument your LLM calls and emit telemetry to any compatible backend.

| Library | GitHub | License | Stars | Approach | Compatible backends |
| :--- | :--- | :--- | ---: | :--- | :--- |
| **[OpenInference](https://github.com/Arize-ai/openinference)** | [Arize-ai/openinference](https://github.com/Arize-ai/openinference) | Apache 2.0 | ~1.4k | Semantic conventions for AI/LLM spans on OpenTelemetry | Phoenix, any OTel backend |
| **[OpenLLMetry](https://github.com/traceloop/openllmetry)** | [traceloop/openllmetry](https://github.com/traceloop/openllmetry) | Apache 2.0 | ~5k+ | OTel-based auto-instrumentation for LLM providers and vector DBs | Langfuse, Phoenix, Grafana, Datadog, any OTel backend |
| **[OpenTelemetry GenAI SIG](https://github.com/open-telemetry/community/tree/main/projects/gen-ai)** | (OTel community) | Apache 2.0 | — | Official OTel semantic conventions for generative AI | Any OTel backend (emerging standard) |
| **[OpenLIT SDK](https://github.com/openlit/openlit)** | [openlit/openlit](https://github.com/openlit/openlit) | Apache 2.0 | ~3.1k | One-line auto-instrumentation (`openlit.init()`) for 50+ providers | OpenLIT platform, any OTel backend |
| **[LiteLLM](https://github.com/BerriAI/litellm)** | [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIT | ~65k | Unified API for 100+ LLMs with built-in logging callbacks | Langfuse, Helicone, Phoenix, custom |

```python
# Minimal OTel-native auto-instrumentation with OpenLIT
import openlit

openlit.init(otlp_endpoint="http://localhost:4318")
# Subsequent OpenAI, Anthropic, or LangChain calls emit GenAI OTel spans automatically
```

> **Standards convergence:** OpenInference (Arize), OpenLLMetry (Traceloop), and the OTel GenAI SIG are converging toward a unified standard. OpenTelemetry's GenAI semantic conventions are expected to absorb the best of both. For new projects, prefer OTel-native instrumentation.

---

## Section 3: LLM Evaluation Frameworks

Evaluation frameworks test LLM output quality. They complement observability platforms: observability shows *what happened*, while evaluation measures *how good it was*.

| Framework | GitHub | License | Stars | Focus | Runs in CI? |
| :--- | :--- | :--- | ---: | :--- | :---: |
| **[DeepEval](https://github.com/confident-ai/deepeval)** | [confident-ai/deepeval](https://github.com/confident-ai/deepeval) | Apache 2.0 | ~14k+ | Pytest-style LLM unit testing with 50+ metrics for RAG, agents, and safety | ⭐ |
| **[RAGAS](https://github.com/explodinggradients/ragas)** | [explodinggradients/ragas](https://github.com/explodinggradients/ragas) | Apache 2.0 | ~15.5k+ | RAG evaluation framework for faithfulness, relevance, and context precision | ✅ |
| **[Promptfoo](https://github.com/promptfoo/promptfoo)** | [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | MIT | ~28.5k | CLI-first prompt testing, red-teaming, and model grading | ⭐ |
| **[MLflow LLM Evaluate](https://mlflow.org/)** | [mlflow/mlflow](https://github.com/mlflow/mlflow) | Apache 2.0 | ~29.2k | LLM evaluation within MLflow experiment tracking | ✅ |
| **[Giskard](https://github.com/Giskard-AI/giskard)** | [Giskard-AI/giskard](https://github.com/Giskard-AI/giskard) | Apache 2.0 | ~6k | AI quality testing for vulnerability scanning, bias detection, and RAG evals | ✅ |
| **[Garak](https://github.com/NVIDIA/garak)** | [NVIDIA/garak](https://github.com/NVIDIA/garak) | Apache 2.0 | ~10.4k | LLM vulnerability scanner for prompt injection, jailbreaks, toxicity, and data leakage | ✅ |

> **Integration & Runtime Guardrails:** Phoenix and Langfuse can use DeepEval or RAGAS as evaluation backends, so you trace with the platform and evaluate with the framework. For runtime input/output safety and PII redaction alongside observability, pair them with **[NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)** or **[Microsoft Presidio](https://github.com/microsoft/presidio)**.

---

## Section 4: AI Gateways with Observability

These sit between your application and LLM providers, adding observability, routing, and cost control.

| Gateway | GitHub | License | Stars | Key capability |
| :--- | :--- | :--- | ---: | :--- |
| **[Helicone](https://github.com/Helicone/helicone)** | [Helicone/helicone](https://github.com/Helicone/helicone) | Apache 2.0 | ~6k | AI gateway and full observability platform |
| **[LiteLLM Proxy](https://github.com/BerriAI/litellm)** | [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIT | ~65k | Unified OpenAI-compatible proxy for 100+ models with logging callbacks |
| **[Traceloop Hub](https://github.com/traceloop/hub)** | [traceloop/hub](https://github.com/traceloop/hub) | Apache 2.0 | ~230+ | Rust LLM gateway with OTel observability built in |
| **[Portkey AI Gateway](https://github.com/Portkey-AI/gateway)** | [Portkey-AI/gateway](https://github.com/Portkey-AI/gateway) | MIT | ~13k+ | AI gateway with routing, fallbacks, caching, and load balancing |

---

## Section 5: How LLM Observability Connects to Infrastructure Observability

```mermaid
graph TB
    subgraph "Your AI Application"
        APP[LLM App / Agent]
    end

    subgraph "LLM Observability (this article)"
        TRACE_LLM[LLM Traces<br/>Phoenix / Langfuse / OpenLIT]
        EVAL[Evaluation<br/>DeepEval / RAGAS]
        COST[Cost Tracking<br/>Token counts, $/call]
    end

    subgraph "Infrastructure Observability (other articles)"
        METRICS[Metrics<br/>Prometheus / VictoriaMetrics]
        LOGS[Logs<br/>Loki / VictoriaLogs]
        TRACES[Service Traces<br/>Jaeger / Tempo]
    end

    APP -->|OTel + OpenInference| TRACE_LLM
    APP -->|OTel spans| TRACES
    APP -->|Prometheus metrics| METRICS
    APP -->|Structured logs| LOGS
    TRACE_LLM -->|span IDs| TRACES
    TRACE_LLM -->|datasets| EVAL
```

> **Key insight:** LLM observability and infrastructure observability are complementary layers. OpenTelemetry is the bridge, since an LLM call is a span you can correlate with your service trace. Tools like OpenLIT and Phoenix export OTel data that your Grafana/Prometheus stack, or unified OTel backends like **[OpenObserve](https://github.com/openobserve/openobserve)**, can consume.

---

## FAQ

**What is LLM observability?**
LLM observability is the practice of tracing, monitoring, and evaluating LLM and AI agent behavior in production: capturing prompts, completions, retrieved context, token usage, cost, latency, and output quality scores.

**Do I need a separate tool or can I use Jaeger/Grafana?**
You can send LLM spans to Jaeger/Tempo via OpenTelemetry, but you'll lose LLM-specific features (prompt/completion rendering, token cost tracking, evaluation scoring, prompt versioning). Dedicated LLM observability tools understand AI-specific data structures. The recommended approach is both: LLM tool for AI-specific debugging + infrastructure observability for system health.

**Should you choose Phoenix or Langfuse?**
**Langfuse** if you need prompt management, team collaboration (annotations, user feedback), and the largest integration ecosystem (LangChain, LlamaIndex, OpenAI SDK, 20+ frameworks). **Phoenix** if you prioritize evaluation and experimentation workflows, want tighter OTel integration via OpenInference, or prefer Python-first tooling.

**What is OpenInference vs OpenLLMetry?**
Both are OTel-based instrumentation specs for LLM tracing. **OpenInference** (Arize) defines semantic conventions (attribute names for LLM spans). **OpenLLMetry** (Traceloop) provides auto-instrumentation packages that emit OTel spans for specific LLM providers. They're complementary and converging toward OTel's official GenAI semantic conventions.

**Can I self-host all of these?**
Yes: all platforms listed in Section 1 are self-hostable via Docker Compose. Langfuse requires the most external dependencies (PostgreSQL + ClickHouse + Redis). Phoenix and Lunary are simplest (PostgreSQL only, or SQLite for dev).

**How much does LLM observability add to latency?**
Instrumentation overhead is negligible (<1ms per call). Proxy-based tools like Helicone add a 10–50ms network hop. Async logging (Langfuse, Phoenix) adds zero latency to your application's hot path because traces are sent in background batches.

---

## References

### LLM Observability Platforms
- [Arize Phoenix Documentation](https://docs.arize.com/phoenix/)
- [Arize Phoenix GitHub](https://github.com/Arize-ai/phoenix)
- [Langfuse Documentation](https://langfuse.com/docs)
- [Langfuse GitHub](https://github.com/langfuse/langfuse)
- [OpenLIT Documentation](https://docs.openlit.io/)
- [OpenLIT GitHub](https://github.com/openlit/openlit)
- [Helicone Documentation](https://docs.helicone.ai/)
- [Helicone GitHub](https://github.com/Helicone/helicone)
- [Lunary Documentation](https://docs.lunary.ai/)
- [Lunary GitHub](https://github.com/lunary-ai/lunary)
- [OpenObserve](https://github.com/openobserve/openobserve) (Unified OTel backend)

### Instrumentation Standards
- [OpenInference](https://github.com/Arize-ai/openinference)
- [OpenLLMetry](https://github.com/traceloop/openllmetry)
- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [LiteLLM](https://github.com/BerriAI/litellm)

### Evaluation, Guardrails & Security
- [DeepEval](https://github.com/confident-ai/deepeval)
- [RAGAS](https://github.com/explodinggradients/ragas)
- [Promptfoo](https://github.com/promptfoo/promptfoo)
- [MLflow LLM Evaluate](https://mlflow.org/docs/latest/llms/llm-evaluate/)
- [Giskard](https://github.com/Giskard-AI/giskard)
- [Garak](https://github.com/NVIDIA/garak)
- [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)
- [Microsoft Presidio](https://github.com/microsoft/presidio)

### AI Gateways
- [Helicone AI Gateway](https://github.com/Helicone/helicone)
- [LiteLLM Proxy](https://github.com/BerriAI/litellm)
- [Traceloop Hub](https://github.com/traceloop/hub)
- [Portkey AI Gateway](https://github.com/Portkey-AI/gateway)

### Related Articles in This Series
- [Open-Source Observability Platforms Compared]({% post_url 2026-09-07-open-source-observability-platform-comparison %})
- [Distributed Tracing Tools Compared]({% post_url 2026-09-04-open-source-distributed-tracing-tools-compared %})
- [Reduce AI Token Usage: Techniques]({% post_url 2026-09-28-reduce-ai-token-usage-part1-techniques %}) & [Tools]({% post_url 2026-09-28-reduce-ai-token-usage-part2-tools %})
- *CNCF Observability Landscape Guide* (companion draft in `_drafts/cncf-observability-landscape-guide.md` — replace with `post_url` once published)

> ### 🧭 The Complete Observability Guide & Comparison Series
>
> - **Unified Platforms:** [Open-Source Observability Platforms Compared]({% post_url 2026-09-07-open-source-observability-platform-comparison %})
> - **Hands-On Testing:** [Benchmarking Open-Source Observability: Real Hardware & Ingestion Numbers]({% post_url 2026-09-02-open-source-observability-benchmark %})
> - **Cost & Licensing Analysis:** [Paid Observability Platforms & Enterprise Pricing Comparison]({% post_url 2026-09-01-paid-observability-platforms-pricing-comparison %})
> - **Deep-Dive Specialized Signal Guides:**
>   - **Logging:** [Open-Source Log Management Tools Compared (Loki, VictoriaLogs, Parseable, CLP)]({% post_url 2026-09-06-open-source-log-management-tools-compared %})
>   - **Metrics & TSDBs:** [Open-Source Metrics Tools & Time-Series DBs Compared]({% post_url 2026-09-05-open-source-metrics-tools-compared %})
>   - **Distributed Tracing:** [Open-Source Distributed Tracing Tools Compared (Jaeger, Tempo, Zipkin)]({% post_url 2026-09-04-open-source-distributed-tracing-tools-compared %})
>   - **Continuous Profiling:** [Open-Source Continuous Profiling Tools Compared (Pyroscope, Parca, Perforator)]({% post_url 2026-09-03-open-source-continuous-profiling-tools-compared %})
>   - **Uptime & Status:** [10 Best Open-Source Uptime Monitoring Tools Compared]({% post_url 2026-10-07-open-source-uptime-monitoring-tools-compared %})
>   - **Alert Management:** [Open-Source Alert Management Tools Compared]({% post_url 2026-10-07-open-source-alert-management-tools-compared %})
>   - **NMS & Infra Monitoring:** [Open-Source NMS Tools Compared: Checkmk to LibreNMS]({% post_url 2026-10-08-open-source-nms-tools-compared %})
>   - **LLM Observability:** **Open-Source LLM Observability: Langfuse, Phoenix, OpenLIT & More** *(this guide)*
{: .prompt-info }

---

*Last verified: December 2026. Tools, star counts, and OpenTelemetry GenAI conventions evolve rapidly; always check official sources.*
