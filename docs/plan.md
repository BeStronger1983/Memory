# 實作計畫：Project-Local Shared Memory Core

## 1. 範圍、輸入與本計畫定位

本文件是 **SDD 的技術實作計畫**，目的在於定義「如何把 `docs/spec.md` 落成可交付系統」，而不是重述需求本身。

### 1.1 輸入文件
- `docs/spec.md`
- `docs/research-final.md`
- `reference/spec-kit/README.md`
- `reference/spec-kit/spec-driven.md`

### 1.2 本計畫涵蓋範圍
- 建立專案內共享記憶核心與 canonical store。
- 建立四類 session source connectors：GitHub Copilot、Gemini、Claude、Codex。
- 建立 `raw -> normalized -> distilled -> retrieval` 的資料流。
- 建立 MCP-first 的 agent 讀寫介面。
- 讓 Fairy / Telegram 使用同一個 core 與同一份 DB。
- 建立修復、重建索引、備份、遺忘治理與測試策略。

### 1.3 Phase -1 實作閘門（Spec Kit 對齊）
在開始寫程式前，先以以下三個 gate 約束設計；若未通過，必須先縮減方案，而不是直接擴充系統。

#### Simplicity Gate
- MVP 維持 **單一 TypeScript/Node.js 專案**，不拆成多 service。
- canonical store 只有一份：`.memory/memory.db`。
- 不把 daemon、watcher、vector search、OCR、網頁摘要列為 MVP 前置條件。

#### Anti-Abstraction Gate
- 直接使用 SQLite、MCP、Telegram adapter 與檔案系統，不先包一層自製框架。
- 各 Agent 的 prompt / skill / instructions 只做薄提示，不承擔商業邏輯。
- Fairy 不維護 split memory；所有 durable memory 都走 shared core。

#### Integration-First Gate
- 先定義 MCP tool contract、Telegram capture payload contract、資料庫 migration contract。
- 先寫 contract / integration tests，再寫實作。
- 以真實 SQLite、真實 fixture 檔案、真實 message payload 測試，避免用 mock 掩蓋整合問題。

## 2. 技術背景與固定決策

| 面向 | 固定決策 | 實作含義 |
| --- | --- | --- |
| Runtime | **TypeScript + Node.js 22 LTS** | 與 Fairy、MCP 生態與多數 CLI agent 整合成本最低 |
| Canonical store | **SQLite + FTS5**，位置固定為 `.memory/memory.db` | 單機、可追蹤、可修復、可備份 |
| Integration | **MCP-first** | 對 CLI agents 提供統一 tool schema；Fairy 直接吃同一個 core service layer |
| Ingest 模式 | **啟動時 incremental scan** | 每次啟動掃描 `~/.copilot`、`~/.gemini`、`~/.claude`、`~/.codex`，只處理變更來源 |
| Recall 模式 | **`search` / `get` 二段式** | 預設回卡片，按需回細節，控制 token 成本 |
| Ranking baseline | **FTS5 + metadata ranking** | MVP 不做 vector-first，先把 lexical precision 與 provenance 做穩 |
| Forgetting | **staged forgetting** | 先降權，再封存，再 compact，最後才 hard delete |
| Fairy 角色 | **capture-first client** | Telegram 進來先經 capture router，而不是先丟給一般對話模型 |
| 非目標 | **不做 mandatory daemon / multi-service / LLM-heavy summarization** | 先交付可用、可維護、可 debug 的 local-first 核心 |

補充決策：SQLite binding 以「**FTS5 支援穩定、可攜、易備份**」為優先；若 Node 內建方案無法穩定滿足，採成熟的 bundled SQLite binding。

### 2.1 技術選型補充決策

| 面向 | 決策 | 理由 |
| --- | --- | --- |
| SQLite binding | **`better-sqlite3`** | `node:sqlite` 雖已可用且支援 FTS5，但仍為 experimental API（API stability 與跨版本行為未凍結）。`better-sqlite3` 為 sync API、bundled SQLite、FTS5 穩定、社群成熟；待 `node:sqlite` 正式 stable 後可評估遷移 |
| Package manager | **pnpm** | 速度快、disk-efficient、lockfile 精確、monorepo 友善 |
| Test runner | **Vitest** | 原生 ESM/TS 支援、watch mode 快、與 Node.js 22+ 相容、API 與 Jest 相近但更輕量 |
| MCP SDK | **`@modelcontextprotocol/sdk`** | 官方 SDK，stdio transport 穩定 |
| FTS5 索引策略 | **Content sync table（非 external content table）** | external content table 需手動維護 INSERT/UPDATE/DELETE 觸發器且易出 rowid 不一致；content sync table 由 FTS5 自行維護副本，trade-off 是多一份儲存空間但維護邏輯更簡單、rebuild 更安全，適合 MVP 的修復與 reindex 需求 |

## 3. 架構總覽

### 3.1 單一核心、薄適配層
MVP 採單一 Node.js 程式碼庫，內部分為核心服務與適配層，不做多服務拆分：

```text
src/
  core/
    db/
    sync/
    connectors/
    normalize/
    distill/
    retrieval/
    memory/
    lifecycle/
    repair/
  adapters/
    mcp/
    fairy/
  cli/
  shared/
tests/
  fixtures/
  contract/
  integration/
  e2e/
.memory/
  memory.db
  backups/
  exports/
  logs/
  quarantine/
```

### 3.2 核心執行流程
1. Agent 或 Fairy 啟動 entrypoint。
2. `SyncOrchestrator` 取得 sync lock，檢查 manifest 與 parser version。
3. 只 ingest 新增或變更的 source objects。
4. connector 解析成 `raw_records`，normalizer 轉成 `normalized_events`。
5. distiller 只把高訊號內容提升為 `memory_items`。
6. retrieval layer 維護 FTS5 與 metadata indexes。
7. adapter 對外提供 `search/get/write/...` 工具。

### 3.3 模組邊界
- `connectors/*`：只負責發現來源、解析格式、輸出 canonical raw records。
- `normalize/*`：把來源差異收斂成共同事件模型。
- `distill/*`：決定什麼內容進 durable memory；這裡是 transcript 污染的主要防線。
- `retrieval/*`：查詢、排序、去重、卡片化、token budget 控制。
- `lifecycle/*`：reinforcement、correction、forgetting、archive、compact。
- `adapters/mcp` 與 `adapters/fairy`：只轉譯 I/O，不重複核心規則。

## 4. 資料與儲存設計

### 4.1 專案內儲存結構

```text
.memory/
  memory.db
  backups/
  exports/
  logs/
  quarantine/
  attachments/   # 只在啟用附件下載/快取時使用
```

### 4.2 分層資料模型
| Layer | 目的 | 預設是否可檢索 |
| --- | --- | --- |
| `raw source records` | 保留 lossless 來源、offset、hash、unknown fields | 否 |
| `normalized events` | 將不同 Agent / Telegram 來源統一成共同事件 | 否 |
| `distilled memory items` | durable memory 主體：fact / preference / decision / todo / bookmark / attachment / episode / resolution | 是 |
| `retrieval views / metadata` | FTS、ranking stats、cluster、state、token-safe cards | 間接 |

### 4.3 MVP 代表性資料表
| Table | 作用 | MVP 重點欄位 |
| --- | --- | --- |
| `schema_migrations` | migration 版本控管 | `version`, `applied_at` |
| `source_objects` | 每個來源檔或來源物件的 manifest | `agent`, `path`, `mtime`, `size`, `content_hash`, `cursor`, `parser_version`, `status` |
| `sync_runs` | 每次同步的統計與錯誤 | `mode`, `started_at`, `finished_at`, `status`, `stats_json`, `error_text` |
| `raw_records` | 最小 lossless 匯入層 | `source_object_id`, `external_session_id`, `external_event_id`, `offset`, `raw_json`, `record_hash`, `observed_at` |
| `normalized_events` | 共用事件模型 | `kind`, `role`, `content_text`, `content_type`, `thread_key`, `entities_json`, `provenance_json`, `event_at` |
| `memory_items` | durable memory 主表 | `kind`, `title`, `summary`, `canonical_text`, `canonical_uri`, `importance`, `confidence`, `state`, `pinned`, `reinforcement_count`, `cluster_id` |
| `memory_evidence` | 記憶與證據片段對應 | `memory_id`, `normalized_event_id`, `excerpt`, `source_rank` |
| `memory_edges` | 關聯與版本關係 | `from_id`, `to_id`, `relation` (`supersedes`, `duplicates`, `related_to`) |
| `attachments` | Telegram 圖片/檔案引用 | `platform_ref`, `mime_type`, `caption`, `metadata_json`, `local_path` |

### 4.4 Index 與 DB 運作規則
- 啟用 WAL、foreign keys、busy timeout；MVP 以單機多 process 的 SQLite 並發模型處理。
- `memory_items_fts` 以 content sync table 方式索引 `title`、`summary`、`canonical_text`、`tags`、`canonical_uri`、`entity_keys`。FTS5 自行維護內容副本，簡化 INSERT/UPDATE/DELETE 同步邏輯與 reindex 流程。
- B-tree indexes 至少覆蓋：
  - `memory_items(kind, state, scope)`
  - `memory_items(pinned, importance, last_seen_at)`
  - `source_objects(agent, path, content_hash, parser_version)`
  - `raw_records(source_object_id, external_event_id, record_hash)`
- sync job 另用 `.memory/sync.lock` 或等價機制防止雙重 ingest；搜尋與讀取依賴 SQLite 交易一致性，不額外引入 queue。

## 5. Ingestion 與 Normalization 設計

### 5.1 來源發現策略
MVP 以固定預設根目錄 + 可覆寫設定方式支援四大來源：

| 來源 | 根目錄 | 已知格式 / pattern |
| --- | --- | --- |
| GitHub Copilot CLI / SDK | `~/.copilot` | `session-state/**/events.jsonl`、`session-store.db`（SQLite + WAL，若存在） |
| Gemini CLI | `~/.gemini` | `tmp/**/chats/session-*.json` |
| Claude Code | `~/.claude` | `projects/**/*.jsonl`、`history.jsonl` |
| Codex CLI | `~/.codex` | `sessions/**/*.jsonl`、`history.jsonl` |

MVP 不建立 `source_roots` 資料表；source root override 透過啟動時的 environment variables / CLI flags 注入，避免把部署設定混入 canonical schema。

### 5.2 增量同步管線
1. 啟動時先建立 `sync_run`，取得 lock。
2. 掃描來源 root，列出 source objects。
3. 用 `path + mtime + size + content_hash + parser_version` 判斷是否需要重跑。
4. append-only 來源優先使用 `cursor` / `offset` 做 tail ingest；若檔案截斷、rotate 或 parser 版本升級，退回 full reparse。
5. 將 raw records UPSERT 到 `raw_records`。
6. 產生 `normalized_events`，再交給 distiller。
7. distiller 只 upsert 高訊號 memory items；最後更新 FTS 與 `source_objects` manifest。

### 5.3 Normalized Event 模型
所有 connector 最終都輸出相同事件欄位：
- `source_agent`
- `external_session_id`
- `external_event_id`
- `role` / `actor`
- `content_type`
- `content_text`
- `attachments_json`
- `event_at`
- `thread_key`
- `provenance_json`
- `confidence`

這一層要做到「**來源差異在這裡收斂，後續 retrieval 不知道也不需要知道來源格式差異**」。

### 5.4 Distillation 規則（MVP deterministic-first）
MVP 不把整份 transcript 直接變成可檢索長期記憶，而是只提升以下高訊號內容：
- 使用者明確要求「記住 / 記一下 / 幫我存 / 這是待辦」。
- 明確的 `todo`、`decision`、`preference`、`resolution` 語句。
- URL / link + note / caption。
- Telegram attachment ref + caption + metadata。
- session summary、checkpoint 或可穩定提取的結論性訊息。

預設 **不提升** 以下內容到 durable memory：
- 一般閒聊。
- 大段工具輸出與除錯噪音。
- 未被確認的推測、外部網頁全文、模型幻覺內容。

#### 5.4.1 Deterministic Detection Rules（MVP）

MVP 的 distillation 採規則優先，不依賴 LLM 分類。以下為 detection pseudocode：

```text
# Step 1: Role & structural filters
IF event.role == 'tool_output' OR event.role == 'system' → SKIP
IF event.content_text.length < 10 → SKIP
IF event.content_text.length > 5000 → SKIP (likely tool dump)

# Step 2: Explicit memory intent (user messages only)
IF event.role == 'user':
  IF matches_pattern(MEMORY_INTENT_PATTERNS) → PROMOTE as detected kind
  IF contains_url(event.content_text) AND has_annotation → PROMOTE as 'bookmark'
  IF matches_pattern(TODO_PATTERNS) → PROMOTE as 'todo'

# Step 3: Structural high-signal (any role)
IF event.content_type == 'checkpoint_summary' → PROMOTE as 'episode'
IF event.content_type == 'session_summary' → PROMOTE as 'episode'
IF event contains store_memory / memory tool calls → PROMOTE as detected kind

# Step 4: Telegram-specific
IF source == 'telegram':
  IF capture_router classifies as 'link' → PROMOTE as 'bookmark'
  IF capture_router classifies as 'todo' → PROMOTE as 'todo'
  IF capture_router classifies as 'image' → PROMOTE as 'attachment'
  IF capture_router classifies as 'chat' → SKIP

# Otherwise → SKIP (default: do NOT promote)
```

**MEMORY_INTENT_PATTERNS**（中英文，case-insensitive）：
- `記住`, `記一下`, `幫我記`, `幫我存`, `remember this`, `note this`, `save this`
- `這是偏好`, `我偏好`, `I prefer`, `my preference`
- `這是決策`, `我決定`, `decided to`, `decision:`
- `這是待辦`, `幫我加待辦`, `TODO:`, `todo:`

**TODO_PATTERNS**：
- `TODO:`, `todo:`, `待辦`, `幫我加待辦`, `add todo`, `remind me to`
- Telegram: `/todo` command prefix

### 5.5 去重與可重跑性
- raw 層使用 `record_hash` + `external_event_id` 做 idempotent ingest。
- memory 層使用 `canonical_key` 做 reinforcement / update，而不是無限制新增。
- parser 升級時保留 raw data，允許 `reparse` 與重新 distill。
- 對未知欄位一律保存在 `raw_json`，避免未來 parser 升級時資訊遺失。

### 5.6 失敗處理
- 單筆 JSONL record 失敗時 quarantine 該筆，不整檔報廢。
- 單一來源失敗時 `sync_run` 標記 `partial`，但查詢仍使用現有索引。
- 壞檔、截斷檔與不完整附件都應留下 retry 記錄，而不是 silently drop。

## 6. Retrieval 與 Ranking 設計

### 6.1 查詢介面採兩段式
- `memory.search`：回傳低 token 的記憶卡片。
- `memory.get`：只在需要時回傳完整 canonical text 與最多 2 段 evidence。

這個模式借鏡 `search/get` 式 recall surface，但 canonical source 固定是 SQLite，不是 Markdown 或 transcript。

### 6.2 Query normalization
查詢前先做輕量正規化：
- lower-case / Unicode normalization
- 路徑、repo、URL、domain、tag、todo keyword 拆詞
- 時間範圍與 kind filter 萃取
- 對 bookmark 類查詢額外保留 URL / domain exact match

### 6.3 候選召回與排序
1. 先查 `memory_items_fts`，取前 `N=80` 個候選。
2. 先做 metadata filter：`kind`、`scope`、`source_agent`、`time_range`、`state != archived`（預設）。
3. 以 `cluster_id` 去掉近重複結果。
4. 套用 metadata ranking：

```text
score =
  0.50 * relevance(bm25_norm) +
  0.20 * importance +
  0.20 * recency +
  0.10 * reinforcement +
  exact_bonus + pin_bonus + open_todo_bonus - archived_penalty
```

### 6.4 排序細則
- `decision`、`preference`、`pinned`、未完成 `todo` 有額外保護與加權。
- `episode`、低價值舊 bookmark、archived item 預設降權。
- exact URL / exact repo / exact identifier 命中給 bonus。
- 同一 URL、同一 todo、同一 session cluster 預設只回一筆，避免 prompt 被重複污染。

### 6.5 Fuzzy 與 fallback
MVP 不做全庫昂貴 fuzzy scan；只在以下情境啟動小範圍 fallback：
- FTS 結果少於 3 筆。
- 最高分低於最低信心門檻。
- 使用者明顯在找 typo / 縮寫 / domain 名稱。

fallback 只對小候選集的 `title`、`summary`、`tags`、`canonical_uri` 做輕量 fuzzy rerank，不碰全庫長文本。

### 6.6 Token budget
- `top_k` 預設 5。
- 單張 card 目標 `< 120 tokens`。
- 單次 `search` 總回傳量目標 `< 600 tokens`。
- token budget 與相關測試一律使用 **`cl100k_base` 相容估算器** 作為共同基準，避免不同 agent 各算各的。
- card 欄位固定為：`id`、`kind`、`summary`、`why_matched`、`time_hint`、`source_hint`、`score`。

## 7. Write / Update / Forget 流程

### 7.1 寫入流程
所有 durable write 都走同一條 core pipeline：
1. 接收 `write` / `capture_link` / `capture_todo` / Fairy capture 請求；其中 `write` 至少支援 `fact`、`preference`、`decision`、`todo`、`bookmark`、`attachment`、`episode`、`resolution`。
2. 正規化文字、URL、scope、tags、時間與來源資訊。
3. 產生 `canonical_key`。
4. 查找既有 active item：若命中則 reinforcement；否則建立新 item。
5. 寫入 evidence 與 provenance。
6. 更新 FTS、cluster 與 lifecycle metadata。

### 7.2 `canonical_key` 策略
- `fact`：以 normalized subject + canonical claim + scope 為主鍵；只有高信心且正規化後完全相同時才自動 reinforcement。
- `bookmark`：以 canonical URL 為主鍵，附帶 note 與 tags。
- `todo`：以 normalized text + scope 為主鍵；若狀態更新，直接更新同一 item。
- `preference`：以 subject + normalized value 為主鍵。
- `decision`：以 topic / subject 為主鍵，必要時用 `supersedes` 建版本鏈。
- `episode`：以來源 thread/session + normalized summary + time bucket 為主鍵，採保守 reinforcement，避免把不同事件誤合併。
- `resolution`：以 issue/topic + normalized outcome 為主鍵；若是同題新結論，優先走 `supersedes` 或 `related_to`。
- `attachment`：以平台 attachment ref + caption hash 為主鍵。

### 7.3 更正與 supersede
- 使用者明確更正舊記憶時，不覆蓋歷史證據；建立新 item，並在 `memory_edges` 記錄 `supersedes`。
- 舊 item 退出預設召回，但保留 provenance 與 audit trace。
- 若只是重申同一件事，則走 reinforcement，不建立新版本。

### 7.4 Explicit forget 與 staged forgetting
#### Explicit forget
- 使用者或 agent 明確要求忘記某筆記憶時，先做 soft delete / hidden。
- 預設搜尋不再回傳該記憶，但 tombstone 與 provenance 暫時保留，供 repair / audit / export。

#### Staged forgetting
MVP 狀態流轉如下：

```text
active -> cooling -> archived -> compacted -> deleted
```

規則：
- `pinned`、`decision`、`preference`、未完成 `todo` 不自動 hard delete。
- `episode`、低價值 `bookmark`、無 note 的 attachment ref 半衰期最短。
- 先降權與封存，只有在 export / compact 後才考慮 hard delete。

執行路徑：
- MVP 不依賴 background daemon；`LifecycleSweepService` 由 `memory.sync`、`memory resync --full` 成功後明確觸發。
- 顯式 `write` / `correct` / `forget` 只更新被觸及項目的 retention metadata，不做全庫掃描。
- `memory doctor` 必須能以 dry-run 方式回報 retention candidates；`memory.status` 則回報最近一次 sweep 的摘要。
- `compacted -> deleted` 只在 operator 完成 backup / export 後走明確 maintenance flow，不做自動硬刪除。

## 8. Agent 整合策略

### 8.1 MCP 為主要整合面
MVP 提供最小且穩定的 MCP tool surface：

| Tool | 用途 | 回傳原則 |
| --- | --- | --- |
| `memory.sync` | 啟動或手動增量同步 | 回傳統計與失敗摘要 |
| `memory.search` | 查詢記憶卡片 | 預設只回卡片，不回大段原文 |
| `memory.get` | 讀取單筆細節 | 回 canonical text + evidence |
| `memory.write` | 一般 durable write | 回建立/強化結果與 memory id |
| `memory.capture_link` | 儲存連結 | 回 bookmark card |
| `memory.capture_todo` | 儲存待辦 | 回 todo 狀態與 id |
| `memory.forget` | 隱藏或遺忘記憶 | 回 lifecycle 變更結果 |
| `memory.status` | 查健康與最近同步狀態 | 回 sync / index / migration 摘要 |

所有 adapter 共用同一個 core `StatusService`；CLI `memory status` 與 MCP `memory.status` 只做 I/O 轉譯，不各自重算狀態摘要。

#### 最小 contract anchor（供 S0 contract tests 鎖定）
- `memory.sync(input)`：`input = { mode?: 'incremental' | 'full' }`；`output = { run_id, status, stats, errors? }`
- `memory.search(input)`：`input = { query, top_k?, kind?, source_agent?, scope?, include_archived? }`；`output.items[] = { id, kind, summary, why_matched, time_hint, source_hint, score }`
- `memory.get(input)`：`input = { id }`；`output = { item, evidence[] }`
- `memory.write(input)`：`input = { kind, text, title?, tags?, scope?, source_hint? }`；`output = { memory_id, action, state? }`
- `memory.capture_link(input)`：`input = { url, note?, tags?, source_hint? }`；`output = { memory_id, action, card? }`
- `memory.capture_todo(input)`：`input = { text, state?, due_at?, scope? }`；`output = { memory_id, todo_state, action }`
- `memory.forget(input)`：`input = { id, mode?: 'hide' | 'archive' }`；`output = { memory_id, state, action }`
- `memory.status(input)`：`input = {}`；`output = { last_sync, schema_version, parser_versions, quarantine, last_sweep }`
- 所有 tools 的失敗回應都必須是 structured error：`{ code, message, details? }`。

### 8.2 啟動同步策略
- `memory-mcp` 啟動時先跑一次 `syncIfNeeded()`。
- Fairy bot 啟動時也跑同一條路徑。
- one-shot CLI / SDK wrapper 若未走長駐 server，也必須在第一個 memory 操作前完成 sync。

### 8.3 薄提示層的角色
`CLAUDE.md`、`GEMINI.md`、custom instructions 等 runtime prompts 只保留兩類規則：
1. 需要找過往偏好、決策、待辦、書籤前先 `memory.search`。
2. 使用者明確說「記住 / 記一下 / 這是待辦」時呼叫寫入工具。

`AGENTS.md` 可額外保留 repo-level 固定預設與 SDD/TDD guardrails，但不應重複塞入 schema、ranking 或 adapter 細節。

## 9. Fairy / Telegram 整合計畫

### 9.1 Capture router 先於一般對話模型
Telegram 訊息先進 capture router，再決定是否需要交給對話層：
- 明確 capture intent → 直接寫入 shared core。
- URL / link → 轉成 bookmark capture。
- todo 語句 → 轉成 todo capture。
- image / file → 先存 attachment ref、caption、metadata。
- 一般閒聊 → 不進 durable memory，最多保留在暫時對話層。

Fairy 在 MVP 必須運行於**能直接存取本專案 `.memory/memory.db` 的環境**；本版不假設遠端 webhook bot 可直接操作本機 canonical store。

### 9.2 Telegram payload 到 memory 的映射
| Telegram 類型 | MVP 寫入結果 |
| --- | --- |
| 純文字且有明確記憶意圖 | `fact` / `preference` / `decision` / `episode` |
| URL + note | `bookmark` |
| todo 句型 | `todo` |
| image / document | `attachment` + `caption` + metadata |
| 一般聊天 | 不寫入 durable memory |

最低 capture payload contract 至少包含：`chat_id`、`message_id`、`received_at`、`text?`、`caption?`、`entities?`、`attachments[]`、`source_platform='telegram'`；其中 `attachments[]` 至少含 `platform_ref`、`mime_type`、`file_name?`、`file_size?`。

### 9.3 去重與追溯
- 用 `chat_id + message_id` 作為 Telegram event identity。
- attachment 類型額外保留平台 file ref；MVP 預設不下載附件二進位，只有在明確啟用下載 / 快取 / repair 時才寫 `local_path` 與 checksum。
- Fairy 回傳「已記下」時帶簡短摘要與 id；若是重複記錄，回覆「已強化既有記憶」。
- 無 caption 的 image / document 仍要建立可追溯的 `attachment` 記憶；預設以 `uncaptioned attachment` 類型摘要保存，只保證能透過來源、時間與 metadata 找回，不承諾內容級搜尋。

### 9.4 查詢回覆策略
- Telegram 預設回 1~3 張卡片，避免貼出大段歷史。
- 使用者追問「展開」或「看細節」時，再走 `memory.get`。
- Fairy 不維護自己的私有 DB；只當 shared core 的 client。

## 10. Observability / Repair / Migration

### 10.1 運維命令面
MVP 至少提供：
- `memory sync`
- `memory reindex`
- `memory resync --full`
- `memory doctor`
- `memory export --format jsonl|md`
- `memory status`

### 10.2 可觀測資料
- `sync_runs` 記錄每次同步的來源數、變更數、寫入數、錯誤數、耗時。
- `StatusService` 彙整最近一次 sync 狀態、schema version、parser version、quarantine 摘要與最近一次 lifecycle sweep 統計，供 CLI / MCP 共用。
- `logs/` 保留人類可讀的錯誤與 repair trace，但 canonical state 仍在 DB。

### 10.3 Migration 與 reparse
- DB schema 用 versioned migrations 管理。
- parser / distiller 也有版本號；版本升級時允許 selective reparse。
- 破壞性 migration 前先做 `VACUUM INTO .memory/backups/<timestamp>.db`。
- FTS 壞掉時可以 `reindex`，不用整庫重建。

### 10.4 Quarantine 與修復策略
- 壞檔、未知格式、截斷 JSONL、無法解碼附件都進 quarantine。
- quarantine 項目可用 `doctor` 匯總後重跑。
- 修復流程不應阻斷既有查詢與寫入。

## 11. 測試策略（明確採 TDD）

### 11.1 先寫測試，再寫實作
整個實作採 **RED → GREEN → HARDEN（重構 / 強化）**，並且遵守 Spec Kit 的 file creation order：
1. 先定義 contract（MCP tool schema、Telegram capture payload、migration contract）。
2. 先寫 contract / integration / e2e tests。
3. 再寫最小實作讓測試變綠。
4. 最後重構模組邊界、命名、共用函式與 ranking 常數。

### 11.2 測試分層
- **Contract tests**：驗證 MCP request/response schema、Fairy capture payload、CLI repair commands 的輸入輸出。
- **Integration tests**：使用真實 SQLite、真實 fixture 檔與暫存 `.memory/` 目錄，驗證 sync、write、search、forget 的完整流程。
- **E2E tests**：啟動 MCP server 與 Fairy adapter，走完整讀寫回路。
- **Unit tests**：只留給純函式，例如 canonicalization、ranking、state transition、URL normalization。

### 11.3 Fixture-first
在寫實作前先建立 fixture corpus：
- `tests/fixtures/copilot/...`
- `tests/fixtures/gemini/...`
- `tests/fixtures/claude/...`
- `tests/fixtures/codex/...`
- `tests/fixtures/telegram/...`

fixture 應盡量接近真實格式，但先去識別化；之後 parser 回歸都靠這批 fixture 鎖住。

### 11.4 各工作流的 TDD 驗證策略
| 工作流 | 先寫的失敗測試（Red） | 最小實作（Green） | 重構重點（Refactor） | 驗收訊號 |
| --- | --- | --- | --- | --- |
| DB 與 migrations | 首次啟動能建立 schema；重跑 migration 不應破壞資料 | 建立 migration runner、WAL、基礎表 | 把 migration 與 bootstrap 邏輯從 adapter 抽回 core | 空 DB 可啟動；既有 DB 可升級 |
| Incremental sync | 同一批來源重跑不得重複 ingest；parser version bump 會觸發重跑 | `source_objects` manifest、cursor、`sync_runs` | 抽出 connector registry 與共用 ingest helpers | dedup 正確、無變更時快速返回 |
| Distill / dedup | 明確記憶意圖可變 memory item；一般閒聊不進 durable memory | deterministic distiller、canonical key、reinforcement | 將判斷規則整理成可測的 policy modules | 記得該記的，不記不該記的 |
| Retrieval / ranking | Top-5 內要能找到目標記憶；預設結果不含 archived | FTS5 query、metadata ranking、cluster dedup | 調整 scoring constants 與 card formatter | Top-5 命中率與 token 預算達標 |
| Write / correct / forget | 重複寫入強化舊 item；`episode` / `resolution` 可直接寫入；forget 後不再預設召回 | write pipeline、edges、state transition、shared `StatusService` | 將 write 與 lifecycle 拆成 application services | update/forget 流程可追溯 |
| Lifecycle sweep | sync / full resync 後會明確執行 staged forgetting；`doctor` 可先 dry-run | `LifecycleSweepService`、retention scoring、retention report | 收斂 dry-run / apply 路徑與 audit summary | 不靠 daemon 也能執行淡化 / 封存 |
| Fairy / Telegram | text/link/todo/image 能進 shared core；一般聊天不進 durable memory | capture router、Telegram mapping、attachment refs | 將 Fairy I/O 與 core service 解耦 | Telegram 與 CLI 查到同一份記憶 |
| Repair / reindex | FTS 重建後結果一致；壞檔可 quarantine 並重試 | `doctor`、`reindex`、`resync --full` | 整理修復報表與錯誤分類 | 局部失敗可自救，不需手工修 DB |

### 11.5 測試時的約束
- integration tests 使用真實 SQLite，不用 mock DB。
- session ingest 測試以 fixture 檔為主，不碰真實 `~/.copilot` 等目錄。
- Telegram 測試只 mock 網路傳輸，不 mock capture policy。
- ranking 測試要明確檢查 `pinned`、`decision`、open `todo` 的優先序。

## 12. 交付階段、實作切片、風險與延後項目

### 12.1 MVP 實作切片
| 切片 | 內容 | Done 定義 |
| --- | --- | --- |
| S0 | 建立 TS/Node 專案骨架、migration runner、fixture corpus、contract tests | DB 可啟動、測試框架可跑、fixtures 就位 |
| S1 | canonical DB schema、`source_objects` / `sync_runs` / sync lock 與增量同步骨架 | 空 DB 可升級到完整 schema；sync 可取得 lock 並快速返回 |
| S2 | 四類 session connectors + `raw_records` + `normalized_events` | 四類來源都可進 raw / normalized 層 |
| S3 | distiller、durable memory write、reinforcement、evidence linking | memory_items 可從 normalized events 正確提升，不含 transcript 污染 |
| S4 | retrieval、ranking、FTS5、`search/get` 兩段式 | 可查詢 durable memory，token budget 受控 |
| S5 | `write/update/forget`、correction、supersede、status core、staged forgetting | 顯式寫入、更正、遺忘可用且可追溯 |
| S6 | `doctor/reindex/resync/export/status` 維運命令 | operator 可用 CLI 檢查、修復、匯出 |
| S7 | MCP server 與跨 Agent 薄提示整合 | CLI agents 能透過 MCP tools 讀寫共享記憶 |
| S8 | Fairy / Telegram capture 與 recall | Fairy 可正式寫入與找回共享記憶 |
| S9 | 全流程驗證、效能、安全 hardening | MVP 驗收情境全部通過 |

### 12.2 主要風險與緩解方式
| 風險 | 影響 | 緩解 |
| --- | --- | --- |
| Session 格式漂移 | connector 失效、資料漏 ingest | parser version、quarantine、fixture regression、selective reparse |
| 過度去重 | 不同記憶被錯誤合併 | MVP 只在高信心 exact/canonical 條件下自動 merge，其餘只 cluster 不 merge |
| Transcript 污染搜尋 | recall 雜訊高、token 爆量 | 嚴格區分 raw 與 distilled；一般聊天不升格 |
| SQLite lock contention | 同步與查詢互相影響 | WAL、短交易、sync lock、避免長時間全庫操作 |
| Telegram capture 過量 | Fairy 變成新雜訊入口 | 先走 capture router，只保留高訊號內容 |

### 12.3 明確延後項目（Deferred）
以下項目不是 MVP 阻塞條件：
- `sqlite-vec` / hybrid retrieval / reranker。
- mandatory daemon、背景 watcher、事件總線。
- 網頁全文擷取、LLM-heavy 摘要、OCR、vision caption enrichment。
- 多裝置同步、多使用者權限、雲端備份。
- at-rest encryption 與完整附件內容管理。

### 12.4 本計畫的完成標準
當以下條件都成立，MVP 實作即可視為符合本計畫：
- 四類來源可做啟動增量同步，且可重跑不重複。
- CLI agents 與 Fairy 能透過同一核心讀寫記憶。
- `search/get`、`write`、`forget`、`sync`、`status` 工具完整可用。
- 預設 recall 以短卡片為主，而不是 transcript dump。
- staged forgetting、repair、reindex、export 都有可執行路徑。
- 關鍵工作流都先經過紅燈測試，再以最小實作轉綠，最後重構。
