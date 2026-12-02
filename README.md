# Multi-Agent AI System for an Industrial Company (Case Study)

> 🇧🇷 *Versão em português no final.*

**Role:** AI Engineer / Full Stack Developer (sole developer) · **Period:** 2026 – present · **Status:** in production, used daily

A production multi-agent system that gives each department of a Brazilian manufacturing company its own AI agent on WhatsApp. Agents query and act on **real business data** (ERP orders, inventory, invoices, finance) through custom tools and MCP servers, and use **RAG** over the company's knowledge base.

This repository is a **case study**: it documents architecture, decisions and results. Source code and company data are private.

---

## Problem

- Every department (finance, production, purchasing/tax, B2B sales, marketplace, HR) depended on manual lookups in the ERP and on a few people who "knew where things were".
- Business rules (price tables, procedures, exceptions) lived in people's heads and scattered documents.
- The team works mostly from mobile phones on the shop floor — a new desktop tool would not be adopted.

## Solution

**7 specialized agents + 1 coordinator**, reachable through WhatsApp, each with a role-specific toolset.

```mermaid
flowchart LR
    U[Employees<br/>WhatsApp] --> G[Gateway<br/>Hermes Agent framework]
    G --> C[Coordinator agent]
    C --> A1[Finance]
    C --> A2[Production / PCP]
    C --> A3[Purchasing & Tax]
    C --> A4[B2B Sales]
    C --> A5[Marketplace]
    C --> A6[HR]
    A1 & A2 & A3 & A4 & A5 & A6 --> T[Custom Python tools<br/>+ MCP servers]
    T --> ERP[(ERP API<br/>Olist / Tiny)]
    T --> DB[(PostgreSQL<br/>Supabase)]
    T --> MK[(Marketplace API<br/>Shopee)]
    A1 & A2 & A3 & A4 & A5 & A6 --> K[RAG<br/>knowledge base]
    K --> V[(Vector index<br/>+ note graph)]
```

| Layer | Technology |
|---|---|
| Orchestration | Hermes Agent framework, coordinator + per-department agents |
| LLMs | Claude and GPT, with provider fallback on rate limits |
| Tools | Custom Python plugins (read + action tools), MCP servers |
| Integrations | Olist/Tiny ERP API v2, Shopee, Supabase/PostgreSQL |
| Knowledge / RAG | Obsidian vault as source of truth, semantic search, long-term memory (mem0) |
| Interface | WhatsApp (agents) + web management dashboard (Python, FastAPI, JavaScript) |
| Ops | Windows Server, watchdog tasks with auto-restart, scheduled routines |

---

## Key engineering decisions

### 1. Tool calling for live data, RAG for knowledge
Transactional data (orders, stock, invoices) changes every minute, so agents fetch it **live through tools** instead of indexing it. RAG is used only for stable knowledge: business rules, price tables, procedures.

### 2. RAG pipeline built for a small, Portuguese, linked knowledge base
- Chunking by **section** (Markdown headings) rather than fixed size, so each chunk is a complete rule.
- **Local multilingual embeddings** (`fastembed`, `paraphrase-multilingual-MiniLM-L12-v2`) — no external embedding cost, works well in Portuguese.
- Vector index in **SQLite** with **incremental re-indexing** (only changed notes).
- **TF-IDF fallback** when the vector search is weak (exact codes, product SKUs).
- **Graph expansion** through note links (`[[links]]`), so a retrieved rule brings its related decisions and results.

### 3. Context engineering
- Business rules are injected per conversation; long rules enter **by title only** to save tokens.
- Each agent has a **fixed toolset per role** instead of discovering tools at runtime.
- Tool results have a **size cap**; truncated results carry an explicit warning (*"incomplete list — do not sum, count or conclude"*) so the model never draws conclusions from partial data.

### 4. Human-in-the-loop for sensitive actions
Agents can read freely, but actions such as issuing/cancelling invoices, deleting records or applying price changes require **explicit human approval**. Batch changes are applied in a single call with a single confirmation.

### 5. Every change is reversible
Each change to agents, prompts or tools has a backup and a log entry with date, what changed and **how to roll it back**. Restarts happen only outside business hours.

---

## Observability & cost: a real investigation

Answers were correct, but cost was high and one agent became slow. There was no dashboard showing *where* tokens went — only a total.

**Approach:** read-only queries on the framework's session database, breaking consumption down **by agent, by tool and by origin** (user conversation vs. scheduled routine).

**Findings (14-day baseline):**

| Metric | Value |
|---|---|
| Input tokens | **118.9 M** |
| Average input per call | **~43 k tokens** |
| Calls spent only on *discovering* which tool to use | **934** |
| Characters of internal manuals re-read by agents | **9.0 M** |
| Largest single tool result | **> 100 k characters** |
| Slow agent root cause | oversized tool results forcing context compaction in a loop |

**Fixes, prioritized by impact:**
1. Fixed toolset per role (removes runtime tool discovery).
2. Size cap on tool results + "incomplete list" warning.
3. Earlier, more aggressive context compaction.
4. Plan to move list-only routines out of the LLM (plain scripts).

The 14-day numbers are kept as the **baseline** to measure before/after every change.

**Lesson:** in agent systems, a correct answer does not mean a healthy system. Without cost and call-level observability, the problem is invisible.

---

## Problems found in production (and fixes)

| Symptom | Root cause | Fix |
|---|---|---|
| Agent slow on large requests | huge tool output → compaction loop | leaner tool responses + result cap |
| ERP `429` errors on batch updates | rate limit | cached IDs, single batched call, one controlled retry |
| Same message sent repeatedly | model re-sending after tool retries | explicit behavioral rule + check |
| Agent claimed it "can't read PDFs" | tool existed but wasn't tried | rule: *try the tool before saying you can't* |
| Multi-day stuck approval flow | prices approved item by item | apply all changes in one call, one confirmation |

---

## A decision backed by testing

Running a **local model** on the company server (for document OCR and to reduce API costs) looked attractive: open source, free. Before adopting it I ran a controlled test in an isolated environment with a real 26-page document:

- ~2 s/page, good text on plain pages, but **failed on screenshots and photos** — a large share of real documents;
- the server (2012 CPU, no GPU, no AVX2) could not run models fast enough;
- the license limited free commercial use by company revenue.

**Decision:** not adopted. Cost was attacked at the root instead (the token audit above).

---

## Results

- 7 department agents + coordinator **in daily production use**, by non-technical staff, on WhatsApp.
- Live access to ERP data without opening the ERP.
- Company knowledge centralized and retrievable via RAG.
- Cost visibility and a measurement baseline for every change.

## Skills demonstrated

`AI Agents` · `Multi-agent orchestration` · `Tool use` · `MCP` · `RAG` · `Embeddings` · `Vector search` · `Context engineering` · `LLM observability` · `Token/cost optimization` · `Guardrails` · `Human-in-the-loop` · `Python` · `FastAPI` · `PostgreSQL` · `API integration`

---

## 🇧🇷 Resumo em português

Sistema multiagente em produção numa indústria: **7 agentes de IA por setor + 1 coordenador**, atendendo a equipe pelo WhatsApp. Os agentes consultam e agem sobre dados reais do ERP (Olist/Tiny) por meio de ferramentas próprias em Python e servidores MCP, e usam **RAG** sobre a base de conhecimento da empresa (embeddings multilíngues locais, índice vetorial com reindexação incremental, fallback TF-IDF e expansão por grafo de notas).

Destaques: engenharia de contexto, aprovação humana em ações sensíveis, todas as mudanças com backup e plano de rollback, e uma **auditoria de custo** (118,9 M tokens em 14 dias como linha de base) que levou a ferramentas fixas por função, teto no tamanho dos resultados e ajuste da compactação de contexto.

---

**Rychard Fernandes** · [LinkedIn](https://www.linkedin.com/in/rychard-fernandes-dev/) · Software Engineering student at UMC (Brazil)
