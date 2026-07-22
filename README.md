# 📚 SysLore (`syslore`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3%2B-blue)](https://www.typescriptlang.org/)
[![Architecture: Hybrid RAG](https://img.shields.io/badge/Architecture-Hybrid%20RAG-purple)](#-architecture--engine-design)
[![Status: Active Spec](https://img.shields.io/badge/Status-Active%20Spec-green)](#)

> **Zero-Hallucination Engineering Support & System Lore RAG Engine.**
> Instantly indexes, retrieves, and synthesizes deep technical knowledge—codebase semantics, architectural specs, ADRs, postmortems, SOPs, and video walkthroughs—to deliver sub-second, evidence-grounded answers for engineering support & technical sales.

---

## 🎯 Problem Context & Mission

Internal sales engineers, customer success leads, and support engineers frequently require fast, authoritative technical answers while on live calls with enterprise clients or handling high-severity escalations. 

Historically, answering complex technical questions required either:
1. **Pinging On-Call Engineers**: Disrupting core development cycles and creating human bottlenecks.
2. **Fragmented Manual Search**: Manually hunting through scattered repositories (product docs, PRDs, architectural diagrams, contracts, Slack postmortems, and video walkthroughs).

**SysLore** solves this by maintaining a living, queryable **Lore Engine** over your entire engineering ecosystem. It translates natural language questions into precise, multi-vector hybrid retrieval queries and synthesizes structured answers with exact line-level and document citations.

---

## ✨ Core Features & Capabilities

* **⚡ Sub-Second Hybrid Retrieval**: Combines dense vector embeddings with BM25 sparse keyword matching for exact technical term precision (e.g., error codes, API methods, config parameters).
* **📌 Strict Citation & Source Attribution**: Every claim is backed by explicit source metadata (file path, section heading, line range, or video timestamp link).
* **🔒 Zero-Hallucination Guardrails**: Employs deterministic confidence thresholds; if the knowledge base lacks sufficient evidence, SysLore explicitly refuses to guess and highlights missing context.
* **🧠 Multi-Source Artifact Support**: Ingests codebases, Markdown specs, OpenAPI schemas, ADRs, PDF contracts, and video transcript timestamps.
* **🚀 High Concurrency Architecture**: Designed for P95 < 800ms response times under 200 peak RPS.

---

## 🏗️ Architecture & Engine Design

```
                                 [ User Query ]
                                       │
                                       ▼
                       ┌───────────────────────────────┐
                       │    Query Expansion & Intent   │
                       └───────────────┬───────────────┘
                                       │
                ┌──────────────────────┴──────────────────────┐
                ▼                                             ▼
   ┌──────────────────────────┐                  ┌──────────────────────────┐
   │ Dense Vector Retrieval   │                  │ BM25 Sparse Keyword Search│
   │ (Embedding Match)        │                  │ (Code Symbol & Term Match)│
   └────────────┬─────────────┘                  └────────────┬─────────────┘
                └──────────────────────┬──────────────────────┘
                                       │
                                       ▼
                       ┌───────────────────────────────┐
                       │     Cross-Encoder Re-Ranker   │
                       └───────────────┬───────────────┘
                                       │
                                       ▼
                       ┌───────────────────────────────┐
                       │  Grounded LLM Synthesizer     │
                       │  + Citation Extractor         │
                       └───────────────┬───────────────┘
                                       │
                                       ▼
                    [ Grounded Answer + Source Links ]
```

---

## 🎯 Target Audience & Primary Use Cases

| User Persona | Primary Use Case | Target Benefit |
| :--- | :--- | :--- |
| **Sales Engineering & AEs** | Instant technical verification during live prospect calls | Eliminates deal delays & technical ambiguity |
| **Customer Support Leads** | Resolving complex Tier 2/3 technical inquiries | Reduces MTTR without pinging on-call devs |
| **On-Call Developers** | Rapidly searching postmortems, ADRs, and historical context | Faster incident response & root-cause isolation |

---

## 📊 Technical Specifications & SLAs

### Performance Targets

| Metric | SLA Target |
| :--- | :--- |
| **P95 Latency** | $< 800\text{ ms}$ (query-to-grounded-response) |
| **P99 Latency** | $< 1.5\text{ s}$ |
| **Average Throughput** | 50 – 100 requests / sec (RPS) |
| **Peak Throughput** | 200 requests / sec (RPS) |
| **Grounded Accuracy** | $> 98\%$ verifiable correctness (0 ungrounded claims) |

---

## 📋 Functional Requirements

1. **Natural Language Query Interface**
   * Accepts technical queries via CLI, Slack, or REST API.
2. **Contextual Hybrid Retrieval**
   * Performs dual-path semantic & keyword search across internal documentation and codebases.
3. **Evidence Synthesis & Citation**
   * Formats structured Markdown answers with explicit, clickable source references (`doc_title`, `file_path#L10-L25`, `timestamp`).
4. **Strict Refusal Gating**
   * Returns a clean refusal payload if context coverage is below confidence thresholds.

---

## 🚫 Out of Scope for v1

To guarantee low latency and strict execution performance, SysLore v1 intentionally bounds scope to:

$$\text{Single Technical Query} \longrightarrow \text{Single Grounded Response}$$

* **v1 Exclusions**:
  * Multi-turn chat history or stateful conversational memory.
  * Custom LLM fine-tuning or full model pre-training.
  * Real-time speech-to-text / audio processing (queries submitted as text).

---

## 📄 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.
