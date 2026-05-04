# VietLex

> 🇻🇳 [Đọc bằng tiếng Việt](README.vi.md)

> ⚠️ **Not a substitute for legal advice.**

**Vietnamese Legal Knowledge System**

An end-to-end system for collecting, structuring, and querying Vietnamese legal documents — from raw crawl data to a graph database and an AI-powered knowledge base that legal teams can use directly.

---

## Dataset

Vietnamese legal documents are **public domain** under the [Law on Access to Information (No. 104/2016/QH13)](https://chinhphu.vn/default.aspx?pageid=27160&docid=184568) and the [Law on Promulgation of Legal Documents (No. 64/2025/QH15)](https://chinhphu.vn/?pageid=27160&docid=213327&classid=1&typegroupid=3).

The compiled dataset and tooling are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The `crawler/` and `data/` directories are cloned from [th1nhng0/vietnamese-legal-documents](https://huggingface.co/datasets/th1nhng0/vietnamese-legal-documents) — a comprehensive collection of Vietnamese legal documents scraped from [vbpl.vn](https://vbpl.vn) (Ministry of Justice portal). VietLex uses this data as input for both approaches described below.

| Config | Rows | Description |
|--------|------|-------------|
| `metadata` | 153,420 | Document metadata (16 fields) |
| `content` | 178,665 | Raw HTML full-text |
| `relationships` | 897,890 | Cross-document citation edges |

---

## Architecture

The project has **two approaches**, both starting from the same Parquet dataset:

```
                    ┌──────────────────────────────┐
                    │         data/*.parquet       │
                    │  (cloned from th1nhng0/...)  │
                    └──────────────┬───────────────┘
                                   │
                    ┌──────────────┴───────────────┐
                    ▼                              ▼
  ┌─ APPROACH 1: MCP + Neo4j ─────┐  ┌─ APPROACH 2: Knowledge Tree ──┐
  │                               │  │                               │
  │  pipeline/ → load into Neo4j  │  │  kb/ → extract to Markdown    │
  │  deploy/   → Docker Neo4j     │  │  knowledge/ → directory tree  │
  │  mcp_server/ → tools+prompts  │  │  _tools/ → PDF ingest         │
  │                               │  │                               │
  │  ↓                            │  │  ↓                            │
  │  LLM queries the graph        │  │  Agent reads files directly   │
  │  (Claude, Copilot, Cursor)    │  │  (Cowork, OpenCowork, ...)    │
  │                               │  │                               │
  │  • Full 153k documents        │  │  • ~32k documents (Markdown)  │
  │  • Complex relationship query │  │  • No database required       │
  │  • Requires Neo4j + Docker    │  │  • Non-tech friendly          │
  │  • Analysis, comparison, risk │  │  • Daily lookup & reference   │
  └───────────────────────────────┘  └───────────────────────────────┘
```

### Approach 1: MCP + Neo4j — Graph queries via LLM

Parquet data is loaded into **Neo4j** as a graph with full document hierarchy (Part → Chapter → Section → Article → Clause → Point) and 898k citation edges. The **MCP server** provides tools for LLM agents (Claude, Copilot, Cursor) to search, browse documents, look up articles, analyze legal risks, and track legal news.

Best for: complex relationship queries, cross-reference analysis, document comparison.

### Approach 2: Knowledge Tree — Markdown directory for collaborative workspace

Data is extracted into a **Markdown directory tree** (~32k HR/Labor-related documents) that agents can read directly using glob/grep/view — no database, no query language. The knowledge base includes original legal texts (`documents/`), practical scenarios with handling variants (`scenarios/`), and curated reading lists by topic (`topics/`).

Best for: daily lookup on collaborative workspaces (Cowork, OpenCowork, ...), non-tech users, environments without Docker/Neo4j.

---

## Project Structure

```
vietlex/
├── crawler/        # Web spider
├── data/           # Raw dataset (Parquet)
├── pipeline/       # Graph ingestion pipeline
├── deploy/         # Infrastructure (Docker)
├── kb/             # Knowledge base builder
├── knowledge/      # Markdown knowledge base
└── mcp_server/     # AI agent server
```

| Folder | Description |
|--------|-------------|
| **`crawler/`** | Scrapy spider that crawls [vbpl.vn](https://vbpl.vn) (Ministry of Justice portal). Cloned from [th1nhng0/vietnamese-legal-documents](https://huggingface.co/datasets/th1nhng0/vietnamese-legal-documents). |
| **`data/`** | Three Parquet files: `metadata.parquet` (153k docs), `content.parquet` (178k HTML bodies), `relationships.parquet` (898k edges). Cloned from [th1nhng0/vietnamese-legal-documents](https://huggingface.co/datasets/th1nhng0/vietnamese-legal-documents). |
| **`pipeline/`** | *(Approach 1)* Reads Parquet files and loads them into a Neo4j graph database with full document hierarchy (Part → Chapter → Section → Article → Clause → Point) and citation edges. |
| **`deploy/`** | *(Approach 1)* Docker Compose setup for Neo4j 5.x Community + APOC plugin. Includes sample Cypher queries. |
| **`mcp_server/`** | *(Approach 1)* [MCP](https://modelcontextprotocol.io/) server that connects LLM agents (Claude, Copilot, Cursor) to the Neo4j graph. Provides tools for search, document browsing, article lookup, legal analysis, risk assessment, and legal news. |
| **`kb/`** | *(Approach 2)* Extract pipeline that filters ~32k HR/Labor-related documents from Parquet, parses HTML → Markdown, and outputs a structured directory tree under `knowledge/`. |
| **`knowledge/`** | *(Approach 2)* Markdown knowledge base organized into `documents/` (legal texts by type), `scenarios/` (practical situations with variants), and `topics/` (curated reading lists). Includes `_schema.md` for agent navigation and `_catalog.yaml` as a master index. Used on collaborative workspaces (Cowork, OpenCowork, ...). |

---

## Quick Start

### Prerequisites

- Python 3.11+
- Docker (for Neo4j)

### 1. Setup environment

```bash
cp .env.example .env
# Edit .env: set NEO4J_AUTH, NEO4J_PASSWORD
```

### 2. Start Neo4j

```bash
docker compose -f deploy/docker-compose.yml up -d
```

### 3. Run graph pipeline

```bash
pip install -r pipeline/requirements.txt
python -m pipeline ingest --data-dir ./data          
python -m pipeline ingest --data-dir ./data --limit 100  # quick test
```

### 4. Build knowledge base

```bash
pip install -r kb/requirements.txt
python -m kb extract              # full (~32k docs)
python -m kb extract --limit 50   # quick test
python -m kb catalog              # rebuild index
```

### 5. Run MCP server

```bash
pip install -r mcp_server/requirements.txt
python -m mcp_server
```

See module-level READMEs for details:
- [`pipeline/README.md`](pipeline/README.md)
- [`kb/README.md`](kb/README.md)
- [`deploy/README.md`](deploy/README.md)
- [`mcp_server/README.md`](mcp_server/README.md)

---





