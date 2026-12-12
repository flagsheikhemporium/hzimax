> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# news-mcp

A standalone MCP service for the A-share **news pipeline**, extracted from `internal/data` in [Athena](https://github.com/JingxuanC/Athena) (Bronze→Silver→Gold, roughly 2100 lines of Go).

## Deployment scope (important)

**This service runs on its own and never writes back into athena.db.** Its data lives in its own `news.db`:

```
news-mcp (news.db)  ──JSON──▶  causal-chain-mcp  （由调用方/编排层搬运）
```

Why standalone instead of writing back:
- athena.db's historical Bronze data is full of duplicates (46839 rows hold only 1436 unique keys), so creating a unique index fails and dedup can only fall back to the application layer
- SQLite has a single writer: two processes writing to one database easily trigger `database is locked`
- None of athena's read paths need to change

> If you ever do want to write back, just pass athena.db as `db_path` — the schema is fully compatible, and in testing an existing database needed zero changes (the unique index in `storage.py` was already relaxed to best-effort).

Scheduling: **there is no built-in timer for now**; call the tools manually when needed.

## What gets extracted

```
Bronze  6 个采集源 → RawArticle
        wallstcn / sina / cls / lhb / hot_rank / notice
Silver  SimHash 去重（radius=3，32 位 2-gram + FNV-64a，保留 24h）→ SilverArticle
Gold    规则分类（关键词→事件类型/板块/标的/情感），可选 LLM 优先
        → GoldEvent
```

## Tools (8)

| Tool | Corresponds to in Athena |
|---|---|
| `list_sources` | the 6 Sources in `internal/data` |
| `collect_raw` | `BronzeCollector` (`bronze.go:43`) |
| `silver_dedup` | `SilverPipeline.Process` (`silver.go:100`) |
| `gold_classify` | `RuleClassifier.ClassifyArticles` (`gold.go:526`) / `classifyByKeywords` (`gold.go:541`) |
| `run_pipeline` | the first three stages of `runPipelineTick` (`engine/pipeline.go:101`) |
| `db_stats` | `pipeline_runs` accounting | |
| **`get_events`** | **read side: does not trigger collection** | the main entry point for agents consuming Gold events |
| **`get_articles`** | **read side: does not trigger collection** | look back over Silver-layer articles with sentiment scores |

## Persistence (optional, off by default)

With `persist=true` the data is written to the database, and the schema is **fully compatible** with athena (every field of all 4 tables was checked one by one):

| Table | Layer | Notes |
|---|---|---|
| `news_articles_raw` | Bronze | + `retry_count`; `pub_time` stored as RFC3339 |
| `news_articles` | Silver | has a `raw_id` foreign key; `symbols`/`sectors` stored as CSV |
| `market_events` | Gold | includes `event_time` / `created_at` |
| `pipeline_runs` | accounting | bronze/silver/gold counts + `duration_ms` |
| `news_simhash` | **new** | SimHash fingerprints persisted (athena uses Redis; here they go into a table) |

Database path: the `db_path` argument → otherwise `NEWS_MCP_DB` → otherwise `news.db` in the service directory.
**It deliberately does not default to writing `athena.db`**, so this service can't pollute the production database.

### Two intentional deviations from athena

1. **Bronze dedups by default and is idempotent.** athena's `InsertRawArticle` is a plain INSERT with no dedup — in practice `news_articles_raw` has 46839 rows but only **1436 unique `(source, external_id)`** pairs, and `eastmoney_notice` alone crams 19746 rows onto a single id. Here we dedup by `(source, external_id)` (`dedup=false` restores the original behavior).

2. **SimHash fingerprints go into a table.** athena relies on a Redis `SimHashBackend` for cross-tick dedup, but the Python side of that is broken → the same news item gets written into Silver again every round. Here fingerprints go into a table and those inside the retention window (24h) are loaded automatically, so **dedup really does work across calls**: in testing the second run produced `bronze+0 / silver+0` and the database stopped growing.

> ⚠️ SimHash is unsigned 64-bit while SQLite INTEGER is **signed** 64-bit, so storing it directly raises `OverflowError`. We mask to the low 63 bits on write (equivalent for dedup at radius=3).

## Boundaries with athena

- **No direct database writes**: dedup state is passed in and out as `seen_hashes`, so the service can be deployed statelessly and the caller handles persistence (matching athena's intent of persisting simhash in Redis).
- **LLM classification is optional**: when `llm_base_url` isn't passed, it automatically uses the rule-based classifier, matching the behavior of athena's `FallbackClassifier` (LLM first, fall back to rules on failure).
- Rule-based confidence is fixed at **0.3** (hard-coded in athena as a "rules are less reliable" marker; left unchanged).

## Calling it from other agents

Standard MCP over HTTP — **any MCP client can connect directly** (Claude Desktop / Kimi Code / Cursor / a custom agent / DSH):

```yaml
news:
  url: http://127.0.0.1:50059/mcp
```

```bash
python3 server.py --port 50059
curl http://127.0.0.1:50059/health
```

Typical agent usage (**read first; only collect when you need fresh data**):

| Intent | Call |
|---|---|
| See which events relate to a sector | `get_events {"sector":"AI算力"}` |
| See a class of events (policy / company / trade) | `get_events {"event_type":"MACRO_POLICY"}` |
| See news about a symbol | `get_events {"symbol":"sz000858"}` / `get_articles` |
| Data is too old and you want fresh | `run_pipeline {"sources":[...],"persist":true}` |
| Check database status | `db_stats` |

Each tool's description spells out its `required` parameters, so **an agent can pick the right tool without reading the source** (`tests/test_agent_consumption.py` locks this path down).

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `NEWS_MCP_DB` | `news.db` in the service directory | where data is written; agents can also override it with the `db_path` argument |
| `PORT` | 50059 | listening port |

## Usage

```bash
python3 server.py --port 50059
make serve   # 或直接跑上面的命令
```

## 测试

```bash
python3 tests/test_core.py               # 39 项：SimHash/去重/分类/情感
python3 tests/test_storage.py            # 20 项：schema 兼容/幂等/signed 边界
python3 tests/test_mcp_e2e.py            # 11 项：MCP 协议端到端
python3 tests/test_agent_consumption.py  # 15 项：第三方智能体消费路径
```

## ⚠️ 移植时注意到的语义（已照搬，未"修正"）

`SimHash` 的 Go 实现有个不直观的地方：指纹去重用的是完整 rune，但**写进 FNV
的只有每个 rune 的低 8 位**（`[]byte{byte(runes[i]), byte(runes[i+1])}`）。
中文 rune 的低 8 位会撞，所以这个指纹对中文文本的区分度弱于常规 SimHash。
本服务照搬该语义以保证与 athena 指纹一致；若要提升去重质量需两边同时改。


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
