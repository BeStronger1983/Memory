# 跨 Agent、跨 Session 記憶系統提案

## 最終建議

採用 **Python 3.11+** 實作單一「記憶中樞服務（Memory Hub）」：以本專案內的 **SQLite + FTS5** 作為 v1 主儲存與檢索核心，v2 再加上 **sqlite-vec** 做混合檢索；整體整合策略採 **MCP-first**，技能（skill）只做薄封裝與相容層。  
系統每次啟動時都會自動掃描 `~/.copilot`、`~/.gemini`、`~/.claude`、`~/.codex` 並做增量同步，另將 **Telegram / reference/Fairy** 納入同一記憶入口，確保跨工具、跨 session、跨通道的記憶可被統一儲存、搜尋、排序、遺忘。  
此方案優先滿足：可落地、低維運成本、可解釋、可漸進升級，並支援從 Heptabase / Telegram Saved Messages 遷移使用習慣。

---

## 1) 目標與邊界

### 目標
- 跨 Agent（GitHub Copilot CLI、GitHub Copilot CLI SDK、Gemini CLI、Claude Code、Codex CLI）共用同一記憶庫。
- 每次啟動自動同步 session 記錄到本專案記憶 DB。
- 跨通道（CLI + Telegram/Fairy）共用記憶，Fairy 可直接存取與回寫。
- 支援模糊搜尋、重要/近期優先、舊且不重要優先遺忘。
- 提供低 token 檢索封包，直接給 Agent 與 Fairy 使用。
- 支援使用者以 Telegram 對 Fairy 儲存/查詢記憶，承接 Heptabase 與 Telegram Saved Messages 的遷移需求。

### 非目標（v1 不做）
- 不先做複雜分散式叢集（先本地單機穩定）。
- 不強依賴雲端向量資料庫（先離線可用）。
- 不把 skill 當主協定（避免每家 Agent 重複實作）。

---

## 2) 實作級架構（Components + Startup Sync Pipeline + APIs）

## 2.1 核心元件

1. **Ingestion Orchestrator（啟動同步協調器）**  
   - 程式啟動即觸發 `startup_sync()`
   - 讀取檔案來源 cursor + 通道來源 cursor，僅處理增量

2. **CLI Source Connectors（CLI 來源連接器）**  
   - `CopilotConnector`：掃描 `~/.copilot`
   - `GeminiConnector`：掃描 `~/.gemini`（Gemini CLI 記錄來源）
   - `ClaudeConnector`：掃描 `~/.claude`（Claude Code 記錄來源）
   - `CodexConnector`：掃描 `~/.codex`
   - 以「可插拔 parser」處理不同 JSON/JSONL 結構

3. **Fairy Channel Gateway（Telegram/Fairy 通道路由）**  
   - Fairy 透過 Telegram webhook/polling 收到使用者輸入
   - 支援輸入型別：Facebook/GitHub/x.com 連結、任意 URL、圖片、文字片段、todo
   - 事件去重（`chat_id + message_id`）與重送保護

4. **Normalizer + Extractor（正規化與記憶抽取）**  
   - 統一欄位：`source_channel`、`source_agent`、`source_actor`、`session_id`、`turn_id`、`role`、`content`、`timestamp`
   - 統一型別：`content_type` / `resource_type`（`link|image|text|todo`）
   - 產出 `memory_unit`（fact/decision/preference/todo/summary/highlight）並打重要度（1~5）

5. **Memory Store（SQLite）**  
   - 結構化表 + FTS5 全文索引
   - v2 可選 sqlite-vec 向量表

6. **Retrieval & Ranking Engine（檢索排序引擎）**  
   - v1：FTS5 BM25 + recency + importance
   - v2：BM25 + vector + recency + importance + MMR 去重

7. **Retention Engine（保留/遺忘引擎）**  
   - 啟動時與排程任務定期執行
   - 明確門檻淘汰「舊且不重要」內容

8. **Memory MCP Server（主要對外介面）**  
   - 統一提供讀寫/查詢/打包 API
   - Fairy 與 CLI Agent 都透過 MCP（必要時由 skill/adapter 轉接）

## 2.2 啟動同步與 Fairy/Telegram 流程（每次啟動都執行）

### A. CLI Session 啟動同步（強制）
1. `startup_sync()` 啟動  
2. 讀取 `source_files` cursor（`path + mtime + size + sha256`）  
3. 掃描四個來源資料夾（`~/.copilot`、`~/.gemini`、`~/.claude`、`~/.codex`），找出增量檔案  
4. 解析 session/turn，轉為標準事件  
5. 內容清洗（敏感字串遮罩）  
6. 抽取 `memory_units` 並 UPSERT  
7. 更新 FTS5（v2 同步向量）  

### B. Fairy/Telegram 擷取與回查（first-class）
1. 系統啟動時讀取 `channel_cursors`，補抓停機期間漏掉的 Telegram update  
2. Fairy 收到 Telegram 訊息後呼叫 `memory.ingest_channel_event(...)`
3. 依輸入型別映射為 `content_type/resource_type`：`link|image|text|todo`
4. 將來源標記為 `source_channel="telegram"`、`source_agent="fairy"`，寫入 provenance（`chat_id/message_id`、URL、媒體雜湊）
5. 若使用者要求「幫我找回」，Fairy 呼叫 `memory.search/context_pack` 並回覆 Telegram
6. 事件與記憶以 UPSERT + 去重 key（`chat_id + message_id`）避免重覆寫入

### C. 收尾
1. 執行 retention（必要時壓縮/刪除）  
2. 寫回 `source_files` / `channel_cursors` 與 sync 報告

> 若啟動同步或 Telegram 補償同步失敗：保留上次可用索引，服務仍可查詢；錯誤記錄於 `sync_runs.error_message`。

## 2.3 對外 API（MCP tools，v1）

- `memory.sync(mode="startup"|"full", include_channels=true, dry_run=false)`  
- `memory.ingest_channel_event(source_channel="telegram", source_agent="fairy", source_actor, external_thread_id, external_message_id, content, content_type, resource_type, resource_uri=null, importance=3, tags=[], provenance={})`  
- `memory.write(content, memory_type="fact", content_type="text", resource_type="text", importance=3, tags=[], source_channel="cli", source_agent, source_actor="user", source_ref=null, provenance={})`  
- `memory.search(query, top_k=8, min_score=0.35, max_tokens=1200, source_channel=null, resource_type=null)`  
- `memory.context_pack(task, max_items=6, max_tokens=900, source_channel_hint=null)`  
- `memory.feedback(memory_id, signal="upvote"|"downvote"|"pin"|"forget", actor_channel="cli")`  
- `memory.forget(apply=false)`（預設 dry-run）

> `content_type/resource_type` 在 v1 明確支援：`link`（含 Facebook/GitHub/x.com/任意 URL）、`image`、`text`、`todo`。

---

## 3) 具體 Schema（核心資料表與關鍵欄位）

> DB 位置：`<repo>/.memory/memory.db`

```sql
CREATE TABLE IF NOT EXISTS source_files (
  source_file_id TEXT PRIMARY KEY,     -- sha1(source + abs_path)
  source_channel TEXT NOT NULL DEFAULT 'cli', -- cli
  source_agent TEXT NOT NULL,          -- copilot|gemini|claude-code|codex
  abs_path TEXT NOT NULL,
  file_mtime INTEGER NOT NULL,
  file_size INTEGER NOT NULL,
  file_hash TEXT NOT NULL,
  last_ingested_at INTEGER NOT NULL
);

CREATE TABLE IF NOT EXISTS channel_cursors (
  source_channel TEXT PRIMARY KEY,      -- telegram
  cursor_value TEXT NOT NULL,           -- last_update_id / last_event_id
  updated_at INTEGER NOT NULL
);

CREATE TABLE IF NOT EXISTS sessions (
  session_pk TEXT PRIMARY KEY,         -- internal uuid
  source_channel TEXT NOT NULL DEFAULT 'cli', -- cli|telegram
  source_agent TEXT NOT NULL,          -- copilot|gemini|claude-code|codex|fairy
  source_actor TEXT,                   -- user|assistant|fairy|system
  external_session_id TEXT NOT NULL,
  external_thread_id TEXT,             -- telegram chat_id / CLI thread
  started_at INTEGER,
  ended_at INTEGER,
  workspace_hint TEXT,
  provenance_json TEXT NOT NULL DEFAULT '{}',
  UNIQUE(source_channel, source_agent, external_session_id)
);

CREATE TABLE IF NOT EXISTS turns (
  turn_pk TEXT PRIMARY KEY,
  session_pk TEXT NOT NULL,
  turn_index INTEGER NOT NULL,
  role TEXT NOT NULL,                  -- user|assistant|tool
  content TEXT NOT NULL,
  content_type TEXT NOT NULL DEFAULT 'text',   -- text|link|image|todo
  resource_type TEXT NOT NULL DEFAULT 'text',  -- link|image|text|todo
  resource_uri TEXT,                   -- Facebook/GitHub/x.com/any URL
  media_sha256 TEXT,                   -- image binary hash
  ts INTEGER NOT NULL,
  token_estimate INTEGER DEFAULT 0,
  provenance_json TEXT NOT NULL DEFAULT '{}',
  FOREIGN KEY(session_pk) REFERENCES sessions(session_pk)
);

CREATE TABLE IF NOT EXISTS channel_events (
  event_pk TEXT PRIMARY KEY,           -- telegram:<chat_id>:<message_id>
  source_channel TEXT NOT NULL,        -- telegram
  source_agent TEXT NOT NULL,          -- fairy
  source_actor TEXT NOT NULL,          -- user|fairy
  external_thread_id TEXT NOT NULL,    -- telegram chat_id
  external_message_id TEXT NOT NULL,   -- telegram message_id
  content_type TEXT NOT NULL,          -- text|link|image|todo
  resource_type TEXT NOT NULL,         -- link|image|text|todo
  resource_uri TEXT,
  payload_json TEXT NOT NULL,
  event_ts INTEGER NOT NULL,
  ingested_at INTEGER NOT NULL,
  UNIQUE(source_channel, external_thread_id, external_message_id)
);

CREATE TABLE IF NOT EXISTS memory_units (
  memory_id TEXT PRIMARY KEY,
  session_pk TEXT NOT NULL,
  turn_pk TEXT,
  memory_type TEXT NOT NULL,           -- fact|decision|preference|todo|summary|highlight
  content TEXT NOT NULL,
  summary TEXT NOT NULL,
  content_type TEXT NOT NULL DEFAULT 'text',   -- text|link|image|todo
  resource_type TEXT NOT NULL DEFAULT 'text',  -- link|image|text|todo
  source_channel TEXT NOT NULL DEFAULT 'cli',  -- cli|telegram
  source_agent TEXT NOT NULL,          -- copilot|gemini|claude-code|codex|fairy
  source_actor TEXT,                   -- user|assistant|fairy|system
  resource_uri TEXT,                   -- 原始 URL（含 Facebook/GitHub/x.com）
  resource_title TEXT,
  media_sha256 TEXT,
  tags_json TEXT NOT NULL DEFAULT '[]',
  provenance_json TEXT NOT NULL DEFAULT '{}', -- chat_id/message_id/source_ref
  importance INTEGER NOT NULL DEFAULT 3,      -- 1~5
  confidence REAL NOT NULL DEFAULT 0.7,       -- 0~1
  access_count INTEGER NOT NULL DEFAULT 0,
  last_accessed_at INTEGER,
  pinned INTEGER NOT NULL DEFAULT 0,          -- 0|1
  created_at INTEGER NOT NULL,
  expires_at INTEGER,                         -- null = no hard expiry
  deleted_at INTEGER,
  FOREIGN KEY(session_pk) REFERENCES sessions(session_pk),
  FOREIGN KEY(turn_pk) REFERENCES turns(turn_pk)
);

CREATE VIRTUAL TABLE IF NOT EXISTS memory_fts USING fts5(
  content, summary, tags,
  content='',
  tokenize='unicode61'
);

CREATE TABLE IF NOT EXISTS retrieval_feedback (
  feedback_id TEXT PRIMARY KEY,
  memory_id TEXT NOT NULL,
  signal TEXT NOT NULL,                -- upvote|downvote|pin|forget
  actor_agent TEXT NOT NULL,           -- copilot|gemini|claude-code|codex|fairy
  actor_channel TEXT NOT NULL DEFAULT 'cli', -- cli|telegram
  created_at INTEGER NOT NULL,
  FOREIGN KEY(memory_id) REFERENCES memory_units(memory_id)
);

CREATE TABLE IF NOT EXISTS sync_runs (
  run_id TEXT PRIMARY KEY,
  started_at INTEGER NOT NULL,
  finished_at INTEGER,
  mode TEXT NOT NULL,                  -- startup|full|manual|telegram-replay
  source_channel TEXT NOT NULL DEFAULT 'cli', -- cli|telegram
  changed_files INTEGER NOT NULL DEFAULT 0,
  upserted_memories INTEGER NOT NULL DEFAULT 0,
  deleted_memories INTEGER NOT NULL DEFAULT 0,
  status TEXT NOT NULL,                -- success|failed|partial
  error_message TEXT
);
```

必要索引：
- `idx_turns_session_ts(session_pk, ts)`
- `idx_sessions_channel_agent(source_channel, source_agent, started_at)`
- `idx_memory_created(created_at)`
- `idx_memory_channel_type(source_channel, resource_type, created_at)`
- `idx_memory_importance(importance, pinned, deleted_at)`
- `idx_memory_access(last_accessed_at, access_count)`
- `idx_channel_events_lookup(source_channel, external_thread_id, external_message_id)`

---

## 4) 搜尋/排序公式（含預設值）

## 4.1 Candidate 召回
- v1：FTS5 取前 `N=80`
- v2：FTS5 前 80 + vector 前 80（sqlite-vec），以 RRF 合併候選集

## 4.2 分數公式（v1 預設）

定義：
- `text_score = 1 / (1 + max(0, bm25_rank))`（0~1）
- `recency_score = exp(-ln(2) * age_days / 30)`（半衰期 30 天）
- `importance_score = importance / 5`
- `usage_boost = min(log(1 + access_count) / 10, 0.12)`
- `pin_boost = 0.20 if pinned=1 else 0`

**最終分數：**

`final_v1 = 0.55*text_score + 0.25*importance_score + 0.20*recency_score + usage_boost + pin_boost`

預設門檻：
- `min_score = 0.35`
- `top_k = 8`
- 若結果不足 3 筆，啟用 fuzzy fallback（RapidFuzz，`threshold=75`）

## 4.3 分數公式（v2 混合檢索）

- `vector_score = cosine_similarity_normalized`
- `final_v2 = 0.35*text_score + 0.35*vector_score + 0.15*importance_score + 0.15*recency_score + usage_boost + pin_boost`
- 啟用 MMR 去重（`lambda=0.75`）

---

## 5) Forgetting / Retention 規則（明確門檻）

## 5.1 保留時長（預設）

1. `pinned=1` 或 `importance>=4`：**永久保留**（除非明確 forget）  
2. `importance=3`：保留 **365 天**  
3. `importance<=2`：保留 **120 天**  
4. 原始 turns（非抽取記憶）保留 **90 天**，之後僅保留已抽取的 memory_units 與摘要

## 5.2 刪除優先序（舊且不重要先）

`forget_score = 0.6*(1-importance/5) + 0.4*min(age_days/180, 1.0) - min(access_count/20, 0.2)`

- 每次 retention job 依 `forget_score DESC` 刪除
- 直到滿足任一條件：
  - DB 小於 soft cap（1.5 GB）
  - 本輪刪除達上限（例如 20,000 筆）

## 5.3 容量門檻

- `soft_cap = 1.5 GB`：觸發清理  
- `hard_cap = 2.0 GB`：強制清理（可先壓縮摘要再刪除）  
- 排程：啟動時 + 每日凌晨 03:30

---

## 6) MCP vs Skill 決策與各 Agent / Fairy 整合計畫

## 6.1 決策：**MCP-first，skill 作薄適配**

理由：
1. MCP 是跨 Agent 的標準協定，可一次實作、多端重用。  
2. 工具發現、參數結構、權限邊界更一致。  
3. skill 多半是 prompt 層封裝，跨平台重用差、維護成本高。  
4. MCP 較容易做審計、配額與安全治理。  
5. 未來新增 Agent 時，通常只要加一段 MCP client 設定，不用重寫整套邏輯。

## 6.2 各 Agent / Fairy 整合計畫

| 通道 / Agent | 主要整合方式 | 實作重點 |
|---|---|---|
| GitHub Copilot CLI | MCP client 連線 Memory Hub | 設定 MCP server；呼叫 `memory.search/context_pack/write` |
| GitHub Copilot CLI SDK | 透過 SDK 的 tool/MCP 接口 | 與 CLI 共用同一組 MCP tool schema |
| Gemini CLI | `~/.gemini/settings.json` 設定 MCP server | 啟動後可直接使用 memory tools |
| Claude Code | 以 MCP 連線 Memory Hub（session 檔來源納入 `~/.claude`） | 用相同 tool 名稱降低 prompt 分歧 |
| Codex CLI | 優先 MCP；若版本限制則以 skill wrapper 呼叫 MCP HTTP | wrapper 不存商業邏輯，只轉送請求 |
| reference/Fairy（Telegram） | Fairy bot backend 直接呼叫 MCP；若部署受限則用 skill/HTTP adapter 轉送 MCP | 接收 Facebook/GitHub/x.com/任意 URL、圖片、文字、todo，呼叫 `memory.ingest_channel_event/search/context_pack` |

> 統一原則：商業邏輯只在 Memory Hub；CLI Agent 與 Fairy 端只做「呼叫」。

---

## 7) 省 Token 的 Context Packaging 策略

採三層封包，預設 `max_tokens=900`：

1. **L1（必回）記憶卡片**：最多 6 張，每張 80~120 tokens  
   - 格式：`[type][score][time] 一句結論 + 一句證據`
2. **L2（可選）短證據**：每張卡最多 1 段原文（<=120 tokens）  
3. **L3（延遲載入）完整片段**：只有 Agent 明確要求才 `memory.get(memory_id)`

壓縮規則：
- 同 session/同主題去重（避免重複灌 token）
- 優先保留「決策、偏好、未完成事項」
- 永遠附最短來源引用（`agent/session/turn`），不附冗長原文

---

## 8) 安全與隱私模型

1. **Local-first**：預設只存本機專案資料夾，不上傳第三方。  
2. **最小化收集**：只抽取必要欄位；原始敏感字串先遮罩（API key/token/password pattern）。  
3. **命名空間隔離**：`source_channel + source_agent + session` 作邏輯隔離，避免跨專案與跨 Telegram 對話誤召回。  
4. **可審計**：所有寫入/刪除/查詢關鍵行為入 `sync_runs` 與 audit log。  
5. **可刪除**：提供 `memory.forget` 與 `memory.delete_by_session`，支援「指定資料即時清除」。  
6. **加密（v2）**：可切換 SQLCipher，金鑰走 OS keychain / env，不落盤明文。

---

## 9) v1 / v2 / v3 路線圖與驗收標準

## v1（可上線基礎版）
- Python 3.11+ Memory Hub
- 啟動增量同步（`~/.copilot`, `~/.gemini`, `~/.claude`, `~/.codex`）
- Telegram/Fairy first-class 通道（事件寫入 + 查詢回覆）
- SQLite + FTS5 + 排序公式 v1 + retention
- MCP tools（sync/ingest_channel_event/write/search/context_pack/feedback/forget）

**驗收標準**
- 啟動增量同步（<100 變更檔）`p95 < 5s`
- Fairy 經 Telegram 寫入一筆 `link|image|text|todo` 記憶，`p95 < 3s` 可查回
- Facebook/GitHub/x.com 與任意 URL 能被正確標註 `resource_type=link` 並保留來源 provenance
- `top_k=8` 查詢 `p95 < 200ms`（10 萬記憶單位）
- 至少 70% 測試查詢（含 CLI + Telegram/Fairy 場景）可在前 5 筆命中人工標記答案

## v2（檢索品質升級）
- sqlite-vec 混合檢索
- MMR 去重與 feedback learning
- SQLCipher 可選加密

**驗收標準**
- Top-5 命中率較 v1 提升 >= 10 個百分點
- 混合檢索 `p95 < 350ms`
- feedback（upvote/downvote）可在 1 次重建內反映排序

## v3（治理與擴展）
- 多工作區/多使用者 policy
- 跨裝置同步（可選）
- 更完整 PII policy 與資料生命週期治理

**驗收標準**
- policy 測試覆蓋主要讀寫路徑
- 可追蹤每筆記憶的來源、保留理由、刪除理由

---

## 為什麼不是其他方案

## 方案 A：全 skill、每個 Agent 各自存記憶

**問題**
- 同一需求要在 5 個 Agent 重複做資料模型與檢索邏輯。  
- 難以保證排序一致與 retention 一致。  
- 之後新增 Agent 會再複製一次成本。  

**結論**：不利長期維護與跨 Agent 一致性，因此不採用。

## 方案 B：一開始就上雲端向量 DB（例如專用向量服務）

**問題**
- 維運與成本高於本地 SQLite，且增加隱私/網路依賴。  
- 目前需求以本機 session + Telegram/Fairy 記錄整合為主，先做本地化可更快落地。  
- 對「可解釋與可審計」不一定更友善。  

**結論**：在 v1 階段屬過度設計；先 SQLite/FTS5，v2 再混合向量更務實。

## 方案 C：只做向量、不做 FTS

**問題**
- 精確關鍵字、代碼符號、指令片段召回通常不如 FTS 穩定。  
- 除錯與可解釋性較差（難回答「為何命中」）。  

**結論**：採「FTS5 為底 + 向量增強」才是平衡方案。

---

## 10) 建議的落地順序（兩週起步版）

1. 先完成 schema、startup sync、FTS 搜尋、context_pack（v1 核心）。  
2. 串 MCP server，先接 Copilot CLI + Gemini CLI + reference/Fairy（Telegram bot adapter）。  
3. 補 Codex/Claude 的 adapter 與 feedback，完成 `link|image|text|todo` 端到端驗證。  
4. 穩定後再導入 sqlite-vec（v2）。

此順序可在最短時間內得到「可用、可驗收、可擴展」的跨 Agent 記憶系統。
