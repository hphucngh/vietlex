# VietLex

> 🇬🇧 [Read in English](README.md)

> ⚠️ **Không thay thế tư vấn pháp lý.**

**Hệ thống tri thức pháp luật Việt Nam**

Hệ thống xử lý toàn diện văn bản pháp luật Việt Nam — từ thu thập dữ liệu thô, xây dựng cơ sở dữ liệu đồ thị, đến knowledge base dạng Markdown mà những người không NonTech có thể tra cứu trực tiếp qua AI agent.

---

## Bộ dữ liệu

Thư mục `crawler/` và `data/` được clone từ [th1nhng0/vietnamese-legal-documents](https://huggingface.co/datasets/th1nhng0/vietnamese-legal-documents) — bộ dữ liệu pháp luật Việt Nam thu thập từ [vbpl.vn](https://vbpl.vn) (Cổng thông tin Bộ Tư pháp). VietLex sử dụng dữ liệu này làm nguồn đầu vào cho cả hai hướng tiếp cận bên dưới.

Văn bản pháp luật Việt Nam thuộc **phạm vi công cộng** theo [Luật Tiếp cận thông tin (số 104/2016/QH13)](https://chinhphu.vn/default.aspx?pageid=27160&docid=184568) và [Luật Ban hành văn bản quy phạm pháp luật (số 64/2025/QH15)](https://chinhphu.vn/?pageid=27160&docid=213327&classid=1&typegroupid=3).

Dataset và công cụ được phát hành theo giấy phép [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

| Config | Số dòng | Mô tả |
|--------|---------|-------|
| `metadata` | 153.420 | Metadata văn bản (16 trường) |
| `content` | 178.665 | Nội dung HTML đầy đủ |
| `relationships` | 897.890 | Quan hệ trích dẫn giữa các văn bản |

---

## Kiến trúc

Dự án có **hai hướng tiếp cận** cùng xuất phát từ bộ dữ liệu Parquet:

```
                    ┌──────────────────────────────┐
                    │         data/*.parquet       │
                    │  (clone từ th1nhng0/viet...) │
                    └──────────────┬───────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    ▼                              ▼
  ┌─ HƯỚNG 1: MCP + Neo4j ────────┐  ┌─ HƯỚNG 2: Knowledge Tree ────┐
  │                               │  │                              │
  │  pipeline/ → nạp vào Neo4j    │  │  kb/ → trích xuất Markdown   │
  │  deploy/   → Docker Neo4j     │  │  knowledge/ → cây thư mục    │
  │  mcp_server/ → tools+prompts  │  │  _tools/ → PDF ingest        │
  │                               │  │                              │
  │  ↓                            │  │  ↓                           │
  │  LLM truy vấn graph           │  │  Agent đọc file trực tiếp    │
  │  (Claude, Copilot, Cursor)    │  │  (Cowork, OpenCowork, ...)   │
  │                               │  │                              │
  │  • 153k văn bản đầy đủ        │  │  • ~32k văn bản Markdown     │
  │  • Truy vấn quan hệ phức tạp  │  │  • Không cần database        │
  │  • Cần Neo4j + Docker         │  │  • Non-tech friendly         │
  │  • Phân tích, so sánh, rủi ro │  │  • Tra cứu hàng ngày         │
  └───────────────────────────────┘  └──────────────────────────────┘
```

### Hướng 1: MCP + Neo4j — Truy vấn đồ thị qua LLM

Dữ liệu Parquet được nạp vào **Neo4j** dưới dạng đồ thị với đầy đủ cấu trúc phân cấp (Phần → Chương → Mục → Điều → Khoản → Điểm) và 898k quan hệ trích dẫn giữa các văn bản. **MCP server** cung cấp các tools để LLM agent (Claude, Copilot, Cursor) tìm kiếm, duyệt văn bản, tra điều luật, phân tích pháp lý, đánh giá rủi ro, và theo dõi tin tức pháp luật.

Phù hợp cho: truy vấn quan hệ phức tạp, phân tích cross-reference, so sánh văn bản.

### Hướng 2: Knowledge Tree — Cây thư mục Markdown cho collaborative workspace

Dữ liệu được trích xuất thành **cây thư mục Markdown** (~32k văn bản liên quan Lao động/HR) mà agent có thể đọc trực tiếp bằng glob/grep/view — không cần database, không cần query language. Knowledge base bao gồm văn bản gốc (`documents/`), tình huống tham khảo với biến thể xử lý (`scenarios/`), và danh mục đọc theo chủ đề (`topics/`).

Phù hợp cho: tra cứu hàng ngày trên collaborative workspace (Cowork, OpenCowork, ...), người dùng non-tech, môi trường không cài được Docker/Neo4j.

---

## Cấu trúc dự án

```
vietlex/
├── crawler/        # Thu thập dữ liệu
├── data/           # Dữ liệu thô (Parquet)
├── pipeline/       # Nạp dữ liệu vào đồ thị
├── deploy/         # Hạ tầng (Docker)
├── kb/             # Tạo knowledge base
├── knowledge/      # Knowledge base (Markdown)
└── mcp_server/     # Server cho AI agent
```

| Thư mục | Mô tả |
|---------|-------|
| **`crawler/`** | Spider Scrapy thu thập metadata, nội dung HTML, và quan hệ giữa các văn bản pháp luật từ [vbpl.vn](https://vbpl.vn). Clone từ [th1nhng0/vietnamese-legal-documents](https://huggingface.co/datasets/th1nhng0/vietnamese-legal-documents). |
| **`data/`** | Ba file Parquet: metadata (153k văn bản), content (178k nội dung HTML), relationships (898k quan hệ). Clone từ [th1nhng0/vietnamese-legal-documents](https://huggingface.co/datasets/th1nhng0/vietnamese-legal-documents). |
| **`pipeline/`** | *(Hướng 1)* Đọc file Parquet và nạp vào Neo4j dưới dạng đồ thị với đầy đủ cấu trúc phân cấp (Phần → Chương → Mục → Điều → Khoản → Điểm) và quan hệ trích dẫn. |
| **`deploy/`** | *(Hướng 1)* Cấu hình Docker Compose cho Neo4j 5.x Community + APOC. Kèm các câu truy vấn Cypher mẫu. |
| **`mcp_server/`** | *(Hướng 1)* Server [MCP](https://modelcontextprotocol.io/) kết nối các LLM agent (Claude, Copilot, Cursor) với đồ thị Neo4j. Cung cấp công cụ tìm kiếm, duyệt văn bản, tra điều luật, phân tích pháp lý, đánh giá rủi ro, và tin tức pháp luật. |
| **`kb/`** | *(Hướng 2)* Pipeline trích xuất ~32k văn bản liên quan Lao động/HR từ Parquet, chuyển HTML → Markdown, xuất thành cây thư mục trong `knowledge/`. |
| **`knowledge/`** | *(Hướng 2)* Knowledge base dạng Markdown: `documents/` (văn bản gốc theo loại), `scenarios/` (tình huống thực tế với các biến thể xử lý), `topics/` (danh mục đọc theo chủ đề). Có `_schema.md` hướng dẫn agent và `_catalog.yaml` làm chỉ mục tổng. Sử dụng trên collaborative workspace (Cowork, OpenCowork, ...). |

---

## Bắt đầu nhanh

### Yêu cầu

- Python 3.11+
- Docker (cho Neo4j)

### 1. Cài đặt môi trường

```bash
cp .env.example .env
# Sửa .env: đặt NEO4J_AUTH, NEO4J_PASSWORD
```

### 2. Khởi động Neo4j

```bash
docker compose -f deploy/docker-compose.yml up -d
```

### 3. Chạy pipeline đồ thị

```bash
pip install -r pipeline/requirements.txt
python -m pipeline ingest --data-dir ./data         
python -m pipeline ingest --data-dir ./data --limit 100  # test nhanh
```

### 4. Tạo knowledge base

```bash
pip install -r kb/requirements.txt
python -m kb extract              # toàn bộ (~32k văn bản)
python -m kb extract --limit 50   # test nhanh
python -m kb catalog              # rebuild chỉ mục
```

### 5. Chạy MCP server

```bash
pip install -r mcp_server/requirements.txt
python -m mcp_server
```

Xem README trong từng module để biết chi tiết:
- [`pipeline/README.md`](pipeline/README.md)
- [`kb/README.md`](kb/README.md)
- [`deploy/README.md`](deploy/README.md)
- [`mcp_server/README.md`](mcp_server/README.md)

---



