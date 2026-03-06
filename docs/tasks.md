# 實作任務：Project-Local Shared Memory Core

## 1. 概覽與執行規則

本文件是依 `docs/spec.md`、`docs/plan.md`、`docs/research-final.md` 推導出的 **可執行實作 backlog**。目標不是描述願景，而是讓後續 Agent 能直接照單執行、驗證與交付。

### 1.1 任務標記

- `RED`：先寫會失敗的 contract / integration / e2e / unit tests，或先建立必要 fixture。
- `GREEN`：只寫讓該批測試轉綠所需的最小實作。
- `HARDEN`：綠燈後才做的重構、容錯、效能、安全與維運補強。
- `[P]`：在列出的依賴已完成後，可安全平行進行。

### 1.2 全域執行規則

- 規格變更時，先更新 `docs/spec.md` / `docs/plan.md` / `docs/tasks.md`，再改實作。
- 每個 slice 必須遵守 **Red → Green → Refactor/Harden**，不可先寫功能再補測試。
- 整合測試必須使用 **真實 SQLite、真實 anonymized fixtures、真實 `.memory/` 暫存目錄**；不得用 mock DB 掩蓋整合問題。
- 預設 recall surface 只能使用 **distilled memory items**；不得把 raw transcript / raw Telegram payload 當成預設搜尋輸出。
- MVP 僅實作 `TypeScript + Node.js 22 LTS`、`.memory/memory.db`、`SQLite + FTS5`、`MCP-first`、`startup incremental sync`、`staged forgetting`。
- 任何 task 若會擴大成 daemon、watcher、vector-first、LLM-heavy summarization、多 service，應移到「Deferred / Out of Scope」，不要混入 MVP。

### 1.3 主要依賴路徑

```text
S0 → S1 → S2 → S3 → S4 → S5 → {S6, S7, S8} → S9
```

- `S2` 內各 connector 任務可平行。
- `S6`（維運命令）與 `S7`（MCP）在 `S5` 完成後可平行；`S8` 的 capture 核心工作也可啟動，但 `S8-RED-02` 這類 CLI/MCP roundtrip 驗證需等待 `S7` 的 `search/get` surface 可用。
- `S9` 只能在 MVP 功能面都已綠燈後進行。

### 1.4 MVP 切片總覽

| Slice | 交付結果 | 主要對應需求 | 依賴 |
| --- | --- | --- | --- |
| S0 | 必要基礎、契約、fixture corpus | 全部 | 無 |
| S1 | canonical DB、migrations、sync skeleton | 啟動同步 | S0 |
| S2 | 四類 session connectors + normalized events | 啟動同步 | S1 |
| S3 | distillation、durable memory、reinforcement | 啟動同步 / 明確記憶寫入 | S2 |
| S4 | retrieval、ranking、`search/get` | 跨 Agent 查詢 | S3 |
| S5 | `write/update/forget`、status core、staged forgetting | 明確寫入 / 遺忘治理 | S4 |
| S6 | `doctor/reindex/resync/export/status` CLI | 修復 / 維運 | S5 |
| S7 | MCP tools 與薄提示整合 | 跨 Agent 讀寫 | S5 |
| S8 | Fairy / Telegram capture & recall | Fairy 正式接入 | S5 |
| S9 | 全流程驗證、效能與安全 hardening | MVP 驗收 | S6, S7, S8 |

---

## 2. Slice S0 — 必要基礎、契約與 fixture corpus

**目標**：先把測試骨架、shared contracts、fixtures 與 DB bootstrap 建好，避免後續實作失去 TDD 與整合基準。
**依賴**：無。
**可平行**：`S0-RED-03`、`S0-RED-04`、`S0-RED-05`；`S0-GREEN-03`、`S0-GREEN-04`。

### RED

- [ ] `S0-RED-01` 建立 `tests/integration/db/bootstrap.test.ts`：驗證空專案第一次啟動時會建立 `.memory/memory.db`，並啟用 WAL、foreign keys、busy timeout、`schema_migrations`。
- [ ] `S0-RED-02` 建立 `tests/integration/db/migrations.test.ts`：驗證 migration runner 可重跑且不破壞既有資料。
- [ ] `S0-RED-03 [P]` 建立 `tests/contract/mcp/*.test.ts`：依 `docs/plan.md` 的最小 contract anchor，先鎖定 8 個 MCP tools 的 request/response schema（`memory.sync`、`memory.search`、`memory.get`、`memory.write`、`memory.capture_link`、`memory.capture_todo`、`memory.forget`、`memory.status`）。
- [ ] `S0-RED-04 [P]` 建立 `tests/contract/fairy/capture-payload.test.ts`：依 `docs/plan.md` 的 Telegram payload anchor，先鎖定 `text / link / todo / image / general chat` 的 capture payload contract 與分類結果。
- [ ] `S0-RED-05 [P]` 建立 `tests/fixtures/smoke.test.ts`：驗證 `copilot / gemini / claude / codex / telegram` fixtures 皆可載入，且匿名化後仍保留必要欄位。

### GREEN

- [ ] `S0-GREEN-01` 建立 Node.js 22 + TypeScript 專案骨架、`src/` / `tests/` 目錄、與最小 scripts（至少包含 `build`、`test`、`test:contract`、`test:integration`、`test:e2e`）。技術選型：`pnpm` 為 package manager、`better-sqlite3` 為 SQLite binding（含 FTS5）、`Vitest` 為 test runner、`@modelcontextprotocol/sdk` 為 MCP SDK。
- [ ] `S0-GREEN-02` 在 `src/core/db/` 實作 DB bootstrap 與 migration runner，讓 `S0-RED-01`、`S0-RED-02` 轉綠。
- [ ] `S0-GREEN-03 [P]` 建立 shared test harness：暫存 `.memory/` workspace、fixture loader、固定 clock / ids、SQLite 測試工具。
- [ ] `S0-GREEN-04 [P]` 在 `src/shared/contracts/` 定義 MCP tool schema 與 Fairy capture DTO，讓後續 adapter 不會各自漂移。

### HARDEN

- [ ] `S0-HARDEN-01` 整理 fixture 命名、匿名化規則與共用 helper，確保後續 parser regression 可持續擴充。
- [ ] `S0-HARDEN-02` 補上最小 smoke build/test 流程，確認全專案骨架在乾淨 workspace 可重現啟動。
- [ ] `S0-HARDEN-03` 建立 `.github/workflows/ci.yml`：最小 GitHub Actions workflow，執行 `pnpm install && pnpm build && pnpm test`，確保 CI 在每次 push/PR 可重現。

### 完成條件

- 空 workspace 可建立 `.memory/memory.db` 並重跑 migrations。
- MCP / Fairy contracts 已凍結成測試。
- 五類 fixture corpus 已就位，可作為後續所有整合測試基線。

---

## 3. Slice S1 — Canonical DB、migrations 與 sync skeleton

**目標**：建立 canonical schema、source manifest、sync lock 與增量同步骨架，讓「啟動即同步」有可靠基底。
**依賴**：`S0`。
**可平行**：`S1-RED-02`、`S1-RED-03`、`S1-RED-04`；`S1-GREEN-03`、`S1-GREEN-04`。

### RED

- [ ] `S1-RED-01` 建立 `tests/integration/db/canonical-schema.test.ts`：驗證初始 migration 會建立 `source_objects`、`sync_runs`、`raw_records`、`normalized_events`、`memory_items`、`memory_evidence`、`memory_edges`、`attachments`、`memory_items_fts` 與必要 indexes。
- [ ] `S1-RED-02 [P]` 建立 `tests/integration/sync/incremental-sync.test.ts`：驗證同一批來源重跑時不會重複 ingest，且 no-op sync 會快速返回。
- [ ] `S1-RED-03 [P]` 建立 `tests/integration/sync/parser-version-reparse.test.ts`：驗證 parser version bump 會觸發 selective reparse。
- [ ] `S1-RED-04 [P]` 建立 `tests/integration/sync/lock-and-partial-failure.test.ts`：驗證第二個 sync 無法搶到 lock、單一來源失敗時 `sync_runs.status=partial` 且既有查詢資料不被毀損。

### GREEN

- [ ] `S1-GREEN-01` 擴充 migration：落實完整 canonical schema 與 `.memory/` 目錄結構（`backups/`、`exports/`、`logs/`、`quarantine/`）。
- [ ] `S1-GREEN-02` 在 `src/core/sync/` 實作 `SyncOrchestrator`、`sync.lock`、`sync_runs` 寫入與 source root discovery/override。
- [ ] `S1-GREEN-03 [P]` 在 `src/core/sync/manifest.ts` 實作 `path + mtime + size + content_hash + parser_version (+ cursor)` 差異判斷與 manifest persistence。
- [ ] `S1-GREEN-04 [P]` 實作 no-op fast path、transaction 邊界與 sync summary payload，讓同步可重跑且可觀測。

### HARDEN

- [ ] `S1-HARDEN-01` 統一 sync error taxonomy、partial status payload 與 retryable / non-retryable 分類。
- [ ] `S1-HARDEN-02` 補上 destructive 重建前的 backup hook 介面（實際 CLI 命令在 `S6`）。

### 完成條件

- 空 DB 可升級到完整 canonical schema。
- sync 可取得 lock、寫入 `sync_runs`、對無變更來源快速返回。
- parser / schema 版本變動時具備可重跑基礎。

---

## 4. Slice S2 — 四類 session connectors 與 normalized events

**目標**：把 `~/.copilot`、`~/.gemini`、`~/.claude`、`~/.codex` 的資料讀進 raw/normalized 層，並具備 quarantine 與 selective reparse。
**依賴**：`S1`。
**可平行**：`S2-RED-01` ~ `S2-RED-04`；`S2-GREEN-02` ~ `S2-GREEN-05`。

### RED

- [ ] `S2-RED-01 [P]` 建立 `tests/integration/connectors/claude-jsonl.test.ts`：驗證 `projects/**/*.jsonl` / `history.jsonl` 可 ingest 成 `raw_records` 與 `normalized_events`。
- [ ] `S2-RED-02 [P]` 建立 `tests/integration/connectors/codex-jsonl.test.ts`：驗證 `sessions/**/*.jsonl` / `history.jsonl` 可 ingest。
- [ ] `S2-RED-03 [P]` 建立 `tests/integration/connectors/gemini-json.test.ts`：驗證 `tmp/**/chats/session-*.json` 可 ingest。
- [ ] `S2-RED-04 [P]` 建立 `tests/integration/connectors/copilot-events.test.ts`：驗證 `session-state/**/events.jsonl`，以及存在時的 `session-store.db` 來源可 ingest。
- [ ] `S2-RED-05` 建立 `tests/integration/connectors/quarantine.test.ts`：驗證壞檔、截斷 JSONL、單筆格式錯誤時只 quarantine 該來源/該 record，不拖垮整體 sync。
- [ ] `S2-RED-06` 建立 `tests/integration/normalize/normalized-event-shape.test.ts`：驗證四個 connector 最終都產出同一套 normalized event 欄位（`source_agent`、`external_session_id`、`external_event_id`、`role`、`content_type`、`content_text`、`attachments_json`、`event_at`、`thread_key`、`provenance_json`、`confidence`）。

### GREEN

- [ ] `S2-GREEN-01` 在 `src/core/connectors/` 建立 connector registry、format detection 與共用 ingest pipeline。
- [ ] `S2-GREEN-02 [P]` 實作 Claude connector（streaming JSONL reader + provenance 映射）。
- [ ] `S2-GREEN-03 [P]` 實作 Codex connector（`sessions/**/*.jsonl` + `history.jsonl` reader + provenance 映射）。
- [ ] `S2-GREEN-04 [P]` 實作 Gemini connector（JSON session parser + provenance 映射）。
- [ ] `S2-GREEN-05 [P]` 實作 Copilot connector（`session-state/**/events.jsonl` 為主、`session-store.db` 為存在時的附加來源）。
- [ ] `S2-GREEN-06` 在 `src/core/normalize/` 實作 normalized event mapper 與 `raw_records` idempotent UPSERT。
- [ ] `S2-GREEN-07` 在 `src/core/repair/quarantine/` 實作 quarantine persistence、retry marker 與 selective reparse hooks。

### HARDEN

- [ ] `S2-HARDEN-01` 抽出共用 JSONL / JSON / SQLite ingestion helpers，避免四個 connector 各自維護 parser 雜訊。
- [ ] `S2-HARDEN-02` 補上大檔 streaming / chunking、檔案截斷偵測、rotate fallback 與 unknown fields 原樣保存。

### 完成條件

- 四類來源都能進入 `raw_records` 與 `normalized_events`。
- 單一來源故障只會造成 partial sync，不會破壞既有 DB。
- parser version 升級後可 selective reparse，且 provenance 完整可追溯。

---

## 5. Slice S3 — Distillation、durable memory 與 reinforcement

**目標**：把高訊號 normalized events 提升成 durable memory，並阻止 transcript 污染預設 recall surface。
**依賴**：`S2`。
**可平行**：`S3-RED-01`、`S3-RED-02`、`S3-RED-04`；`S3-GREEN-03`、`S3-GREEN-04`。

### RED

- [ ] `S3-RED-01` 建立 `tests/integration/distill/high-signal-intents.test.ts`：驗證明確 `記住 / 記一下 / 這是待辦 / 這是決策 / 這是偏好 / link + note / attachment caption / checkpoint summary` 會被提升成對應 `memory_items.kind`。
- [ ] `S3-RED-02 [P]` 建立 `tests/integration/distill/noise-filter.test.ts`：驗證一般閒聊、工具輸出、除錯噪音、未確認外部內容不會進 durable memory。
- [ ] `S3-RED-03` 建立 `tests/integration/distill/reinforcement.test.ts`：驗證相同 bookmark / todo / preference / decision 不新增重複 item，而是強化既有記憶。
- [ ] `S3-RED-04 [P]` 建立 `tests/integration/distill/evidence-linking.test.ts`：驗證每筆 `memory_item` 都會建立 `memory_evidence` 與 provenance chain。
- [ ] `S3-RED-05` 建立 `tests/unit/distill/safety-promotion.test.ts`：驗證 hallucinated assistant output、hostile URL metadata、未經確認的網頁全文不會自動升格為 `fact`。

### GREEN

- [ ] `S3-GREEN-01` 在 `src/core/distill/` 實作 deterministic-first distill policies，明確區分可提升與不可提升內容。
- [ ] `S3-GREEN-02` 在 `src/core/memory/canonical-key.ts` 實作 `bookmark / todo / preference / decision / attachment / fact` 的 `canonical_key` 策略。
- [ ] `S3-GREEN-03 [P]` 在 `src/core/memory/` 實作 `memory_items`、`memory_evidence`、`cluster_id`、`reinforcement_count` 的 upsert/reinforcement service。
- [ ] `S3-GREEN-04 [P]` 實作 kind-specific normalizers（至少覆蓋 `fact`、`preference`、`decision`、`todo`、`bookmark`、`attachment`、`episode`、`resolution`）。
- [ ] `S3-GREEN-05` 實作 provenance/evidence 投影，把 `normalized_events` 摘成 token-safe evidence excerpts。

### HARDEN

- [ ] `S3-HARDEN-01` 把 distill 規則與 kind policy 抽成可獨立測試的 policy modules，而不是散落在 connector / adapter。
- [ ] `S3-HARDEN-02` 加入 secret masking 與 durable write safety filter，避免 secrets 或不可信內容直接進 canonical text。

### 完成條件

- ingest 後可產出乾淨的 `memory_items`，且不把 transcript 全灌進 recall surface。
- 同一記憶身份會 reinforcement，而不是產生無限重複資料。
- 每筆 durable memory 都能 trace 回 normalized/raw 層。

---

## 6. Slice S4 — Retrieval、ranking 與 `search/get`

**目標**：完成低 token、可解釋的 recall surface，讓不同 Agent 都能先拿到短卡片，再按需讀細節。
**依賴**：`S3`。
**可平行**：`S4-RED-01`、`S4-RED-03`、`S4-RED-05`；`S4-GREEN-02`、`S4-GREEN-03`。

### RED

- [ ] `S4-RED-01 [P]` 建立 `tests/integration/retrieval/golden-queries.test.ts`：驗證代表性 query 在 Top-5 內可找到預期答案（repo、路徑、URL、偏好、決策、待辦、bookmark domain）。
- [ ] `S4-RED-02` 建立 `tests/integration/retrieval/cluster-dedup.test.ts`：驗證同 cluster / 同 URL / 同 todo 不會在同次 `search` 回多筆近重複結果。
- [ ] `S4-RED-03 [P]` 建立 `tests/integration/retrieval/ranking-priority.test.ts`：驗證 `pinned`、`decision`、未完成 `todo` 會高於低價值舊 `bookmark` / `episode`。
- [ ] `S4-RED-04` 建立 `tests/integration/retrieval/get-detail.test.ts`：驗證 `memory.get` 只回單筆 canonical text、結構化欄位與最多 2 段 evidence。
- [ ] `S4-RED-05 [P]` 建立 `tests/integration/retrieval/token-budget.test.ts`：以 `cl100k_base` 相容估算器為共同基準，驗證 `search` 預設 `top_k=5`、單卡欄位固定、總回傳量符合 token budget。
- [ ] `S4-RED-06` 建立 `tests/integration/retrieval/fuzzy-fallback.test.ts`：驗證 FTS 結果不足時，才對小候選集做 fuzzy rerank，而不是全庫掃描。

### GREEN

- [ ] `S4-GREEN-01` 在 `src/core/retrieval/index.ts` 實作 FTS5 content sync table 維護與 index bootstrap。
- [ ] `S4-GREEN-02 [P]` 在 `src/core/retrieval/query.ts` 實作 query normalization、metadata filters、time/kind/domain/url parsing。
- [ ] `S4-GREEN-03 [P]` 在 `src/core/retrieval/ranking.ts` 落實 `relevance + importance + recency + reinforcement + bonuses - penalties` 的 MVP 公式。
- [ ] `S4-GREEN-04` 在 `src/core/retrieval/service.ts` 實作 `search` card formatter（`id/kind/summary/why_matched/time_hint/source_hint/score`）與 `get` detail service。
- [ ] `S4-GREEN-05` 實作小候選集 fuzzy fallback 與 cluster-level dedup。

### HARDEN

- [ ] `S4-HARDEN-01` 補上 score explain helper，方便後續 `status/doctor` 或手動調分時追查 why matched。
- [ ] `S4-HARDEN-02` 根據 benchmark fixtures 調整 indexes、transaction 邊界與 ranking 常數，目標接近 `search p95 < 250ms`、`get p95 < 100ms`。

### 完成條件

- `search` 預設只回短卡片，不回 transcript dump。
- `get` 可按需展開單筆明細與證據。
- Golden queries、cluster dedup、token budget、ranking priority 都穩定可測。

---

## 7. Slice S5 — `write/update/forget`、correction 與 staged forgetting

**目標**：完成顯式 durable write、supersede、更正、遺忘與生命週期治理。
**依賴**：`S4`。
**可平行**：`S5-RED-01`、`S5-RED-03`、`S5-RED-05`；`S5-GREEN-01`、`S5-GREEN-03`。

### RED

- [ ] `S5-RED-01 [P]` 建立 `tests/integration/memory/write-memory.test.ts`：驗證 `memory.write` 會建立 durable item、保留 provenance，並支援 `fact / preference / decision / todo / bookmark / attachment / episode / resolution`。
- [ ] `S5-RED-02` 建立 `tests/integration/memory/capture-link-todo.test.ts`：驗證 `memory.capture_link` 與 `memory.capture_todo` 會依 canonical key 強化或更新既有 item。
- [ ] `S5-RED-03 [P]` 建立 `tests/integration/memory/correction-supersede.test.ts`：驗證更正舊記憶時會建立新 item、寫入 `memory_edges.relation='supersedes'`，且舊 item 退出預設搜尋。
- [ ] `S5-RED-04` 建立 `tests/integration/memory/forget.test.ts`：驗證 `memory.forget` 為 soft delete / hidden，不在預設 `search` 出現，但仍保留 audit/provenance。
- [ ] `S5-RED-05 [P]` 建立 `tests/integration/lifecycle/staged-forgetting.test.ts`：驗證 `active -> cooling -> archived` 流程，以及 `pinned`、`decision`、`preference`、未完成 `todo` 不自動 hard delete，且 sweep 由 sync / full resync 明確觸發，不依賴 background daemon。
- [ ] `S5-RED-06` 建立 `tests/integration/status/status-summary.test.ts`：驗證 shared `StatusService` 會回報最近 sync、schema/parser version、quarantine 摘要與最近一次 lifecycle sweep 統計，供 CLI / MCP 共用。

### GREEN

- [ ] `S5-GREEN-01 [P]` 在 `src/core/memory/write-service.ts` 實作 `writeMemory`、`captureLink`、`captureTodo` 的共用 pipeline，讓 `episode` / `resolution` 也能走同一條 durable write 流程。
- [ ] `S5-GREEN-02` 在 `src/core/memory/edges.ts` 實作 `supersedes`、`duplicates`、`related_to` 邊關係與 default-search visibility rules。
- [ ] `S5-GREEN-03 [P]` 在 `src/core/lifecycle/` 實作 forget、archive、retention scoring、state transition、tombstone metadata 與 `LifecycleSweepService`，並接到 sync / full resync 的明確觸發點。
- [ ] `S5-GREEN-04` 更新 recall/reinforcement metadata（`last_seen_at`、`last_recalled_at`、`reinforcement_count`）並串回 retrieval ranking。
- [ ] `S5-GREEN-05` 在 `src/core/status/` 實作 shared `StatusService`，統一提供 sync / index / migration / quarantine / lifecycle sweep 摘要。

### HARDEN

- [ ] `S5-HARDEN-01` 抽出 retention policy configuration 與 dry-run mode，避免生命週期規則散落在 command / adapter。
- [ ] `S5-HARDEN-02` 補上 lifecycle audit summary，讓後續 `doctor/status/export` 可讀出狀態變化原因。
- [ ] `S5-HARDEN-03` 確保 `StatusService` 與 `LifecycleSweepService` 被 CLI / MCP / Fairy 共用，不在 adapter 層重複計算。

### 完成條件

- 顯式寫入、重複寫入、更正、forget 都有一致的核心流程。
- default search 不會回傳已 forget 或已 superseded 的項目。
- staged forgetting 已有明確觸發路徑且保護重要記憶。
- CLI / MCP 都能讀取同一份 status 摘要，而不是各自重算。

---

## 8. Slice S6 — `doctor/reindex/resync/export/status` 與維運命令面

**目標**：讓系統在 parser 漂移、FTS 損壞、部分來源壞掉時仍可自我修復，不需要手工改 DB。
**依賴**：`S5`。
**可平行**：`S6-RED-01`、`S6-RED-03`、`S6-RED-05`；`S6-GREEN-02`、`S6-GREEN-03`。

### RED

- [ ] `S6-RED-01 [P]` 建立 `tests/contract/cli/maintenance-commands.test.ts`：先鎖定 `memory sync`、`memory reindex`、`memory resync --full`、`memory doctor`、`memory export --format jsonl|md`、`memory status` 的輸入輸出格式。
- [ ] `S6-RED-02` 建立 `tests/integration/repair/reindex-consistency.test.ts`：驗證重建 FTS 後，golden queries 結果不應顯著漂移。
- [ ] `S6-RED-03 [P]` 建立 `tests/integration/repair/doctor-detection.test.ts`：驗證 `doctor` 能抓出 orphaned evidence、index inconsistency、quarantine items、missing attachment refs。
- [ ] `S6-RED-04` 建立 `tests/integration/repair/full-resync.test.ts`：驗證 `resync --full` 可從來源重建而不新增重複 memory items。
- [ ] `S6-RED-05 [P]` 建立 `tests/integration/export/export-provenance.test.ts`：驗證 export 會帶出 lifecycle state、source hints、evidence/provenance。

### GREEN

- [ ] `S6-GREEN-01` 在 `src/cli/` 實作維運命令入口與參數解析。
- [ ] `S6-GREEN-02 [P]` 在 `src/core/repair/` 實作 `doctor`、`reindex`、`resync --full`、quarantine retry flow。
- [ ] `S6-GREEN-03 [P]` 在 `src/core/export/` 實作 JSONL / Markdown export，並在 CLI 層接上 `memory status`；狀態摘要邏輯必須重用 `src/core/status/`。
- [ ] `S6-GREEN-04` 實作 destructive 操作前的 backup、repair logs 與 fault summary。

### HARDEN

- [ ] `S6-HARDEN-01` 確保 repair 命令不要求操作者手工修改 SQLite 表或刪索引檔。
- [ ] `S6-HARDEN-02` 統一 operator-facing error code、診斷訊息與重試建議。

### 完成條件

- operator 可用 CLI 命令檢查、重建、重跑、匯出與查看狀態。
- FTS 或來源局部損壞時，可以用正式流程修復，不必手改 DB。

---

## 9. Slice S7 — MCP tool surface 與跨 Agent 薄提示整合

**目標**：讓 GitHub Copilot CLI / SDK、Gemini CLI、Claude Code、Codex CLI 經由同一組 MCP tools 讀寫記憶。
**依賴**：`S5`。
**可平行**：`S7-RED-02`、`S7-RED-03`；`S7-GREEN-02`、`S7-GREEN-03`。

### RED

- [ ] `S7-RED-01` 建立 `tests/e2e/mcp/server-tools.test.ts`：驗證 stdio MCP server 會暴露 8 個 memory tools，且 tool schema 與 `S0-RED-03` 一致。
- [ ] `S7-RED-02 [P]` 建立 `tests/e2e/mcp/startup-sync.test.ts`：驗證 server 啟動或第一次 memory 操作前會先執行 `syncIfNeeded()`，且同一 session 不重複做不必要 sync。
- [ ] `S7-RED-03 [P]` 建立 `tests/e2e/mcp/error-shaping.test.ts`：驗證 invalid input、missing id、bad filters 會回結構化錯誤，而不是 raw stack trace。
- [ ] `S7-RED-04` 建立 `tests/e2e/mcp/token-light-responses.test.ts`：驗證 `memory.search` 預設不回原始 transcript、大段 canonical text 或超額 evidence。

### GREEN

- [ ] `S7-GREEN-01` 在 `src/adapters/mcp/` 實作 stdio MCP server 與 tool registration。
- [ ] `S7-GREEN-02 [P]` 將 `search/get/write/capture_link/capture_todo/forget/status/sync` 逐一接到 core services，其中 `status` 必須重用 shared `StatusService`。
- [ ] `S7-GREEN-03 [P]` 實作 input validation、output shaping、structured error mapping 與 startup sync hook。
- [ ] `S7-GREEN-04` 更新薄提示層：`CLAUDE.md` / `GEMINI.md` / custom instructions templates 只保留「先 `memory.search` 再回答歷史脈絡」與「明確記住時呼叫寫入工具」兩類規則；`AGENTS.md` 只保留 repo-level guardrails，不塞 schema/ranking/storage 細節。

### HARDEN

- [ ] `S7-HARDEN-01` 讓 MCP adapter 直接重用 `src/shared/contracts`，避免 adapter 與 core schema 漂移。
- [ ] `S7-HARDEN-02` 補上 tool-level audit logs / metrics（至少含工具名稱、耗時、失敗類型、是否觸發 sync）。

### 完成條件

- 四類 CLI agents 都可經由同一組 MCP tools 讀寫共享記憶。
- 薄提示層完成瘦身，只做行為提醒，不承擔資料邏輯。

---

## 10. Slice S8 — Fairy / Telegram capture 與 recall

**目標**：讓 Fairy 成為共享記憶系統的正式 client，支援 text / link / todo / image attachment refs，並與 CLI agent 共用同一份 DB。
**依賴**：`S5`。
**可平行**：`S8-RED-01`、`S8-RED-03`、`S8-RED-04`；`S8-GREEN-02`、`S8-GREEN-03`、`S8-GREEN-05`。

### RED

- [ ] `S8-RED-01 [P]` 建立 `tests/e2e/fairy/capture-routing.test.ts`：驗證 Telegram update 會先經 capture router，並把 `text / link / todo / image / general chat` 正確分類。
- [ ] `S8-RED-02` 建立 `tests/e2e/fairy/shared-db-roundtrip.test.ts`：在 `S7` 的 `search/get` surface 可用後，驗證 Fairy 寫入的記憶可被 CLI/MCP `search/get` 找到，反之亦然。
- [ ] `S8-RED-03 [P]` 建立 `tests/e2e/fairy/noise-isolation.test.ts`：驗證一般聊天不會自動進 durable memory。
- [ ] `S8-RED-04 [P]` 建立 `tests/e2e/fairy/dedup-and-attachment.test.ts`：驗證 `chat_id + message_id`、`file_id / attachment ref` 去重與 reinforcement 行為正確。
- [ ] `S8-RED-05` 建立 `tests/e2e/fairy/detail-followup.test.ts`：驗證 Fairy 預設只回 1~3 張卡片，使用者追問時才走 `memory.get` 展開細節。

### GREEN

- [ ] `S8-GREEN-01` 在 `src/adapters/fairy/` 實作 capture router，讓 Telegram 訊息先經分類，再決定是否交給一般對話層。
- [ ] `S8-GREEN-02 [P]` 實作 text → `fact / preference / decision / episode / resolution`、link → bookmark、todo → structured todo 的映射。
- [ ] `S8-GREEN-03 [P]` 實作 image / document → `attachment ref + caption + metadata` 的 MVP 寫法（不做 OCR / vision enrichment）；若無 caption，寫入 `uncaptioned attachment` 佔位摘要。
- [ ] `S8-GREEN-04` 實作 Telegram provenance（`chat_id`、`message_id`、`file_id`、`caption`、`metadata_json`）與 shared core library 接線，禁止 Fairy 維護私有記憶庫。
- [ ] `S8-GREEN-05 [P]` 實作簡短 acknowledgment / recall response template：預設回卡片摘要，必要時再展開細節。

### HARDEN

- [ ] `S8-HARDEN-01` 將 Telegram transport、capture policy、shared core service 明確解耦，避免 Fairy adapter 內部複製核心規則。
- [ ] `S8-HARDEN-02` 補上 attachment cache/checksum/retry metadata 的保留欄位，但維持 MVP 只要求 ref + metadata 可用。

### 完成條件

- Fairy 可正式寫入與找回共享記憶。
- text / link / todo 可穩定使用；image 至少會留下 attachment ref、caption、metadata。
- 一般 Telegram 閒聊不會污染 durable memory。

---

## 11. Slice S9 — 全流程驗證、效能、安全與發布 hardening

**目標**：以可量測驗證收斂 MVP，確保實際可交付，而不是只有功能拼裝完成。
**依賴**：`S6`、`S7`、`S8`。
**可平行**：`S9-RED-01`、`S9-RED-02`、`S9-RED-03`；`S9-GREEN-01`、`S9-GREEN-02`。

### RED

- [ ] `S9-RED-01 [P]` 建立 `tests/e2e/full-workflow/full-system.test.ts`：完整覆蓋 `startup sync → lifecycle sweep → distill → search → get → write → correct → forget → status → Fairy capture → doctor/reindex/export`。
- [ ] `S9-RED-02 [P]` 建立 `tests/integration/perf/mvp-metrics.test.ts`：驗證 fixture 規模下的 startup sync latency、`search/get` latency、token budget、duplicate suppression rate、Fairy capture success rate。
- [ ] `S9-RED-03 [P]` 建立 `tests/integration/security/safety-guards.test.ts`：驗證 secrets masking、hostile URL 不自動抓全文、hallucinated assistant output 不自動升格 durable fact。

### GREEN

- [ ] `S9-GREEN-01 [P]` 依測試結果調整 indexes、transaction 邊界、sync batching、ranking constants 與 retention defaults，直到所有 MVP 指標過線。
- [ ] `S9-GREEN-02 [P]` 凍結 golden queries、fixture corpus 與 acceptance scripts，作為後續迭代的 regression baseline。
- [ ] `S9-GREEN-03` 補齊最小操作文件：啟動同步、MCP 設定、Fairy 接線、維運命令與 recovery path，讓另一個 Agent 可在不查舊脈絡下直接接手。

### HARDEN

- [ ] `S9-HARDEN-01` 做一次乾淨 workspace 與既有 workspace 的 release rehearsal，驗證 bootstrap、migrate、sync、repair 都可重現。
- [ ] `S9-HARDEN-02` 收斂模組邊界、刪除臨時實作與測試耦合，確保核心規則只存在於 shared core。

### 完成條件

- MVP 驗收情境全部可跑通。
- 核心 NFR（token、latency、idempotency、repairability）具備可量測結果。
- 後續 Agent 能依 regression baseline 與操作文件繼續迭代，而不需要回頭重拆需求。

---

## 12. 平行化與交接備註

### 12.1 建議的平行窗口

1. **窗口 A（完成 `S1` 後）**
   - `S2-GREEN-02` Claude connector
   - `S2-GREEN-03` Codex connector
   - `S2-GREEN-04` Gemini connector
   - `S2-GREEN-05` Copilot connector
   以上四條可由不同 Agent 以共用 normalized contract 平行實作。

2. **窗口 B（完成 `S5` 後）**
   - `S6` 維運命令面
   - `S7` MCP adapter
   - `S8` Fairy adapter
   三條共用同一個 core service layer，可由不同 Agent 平行進行，但必須共用 `src/shared/contracts`。

3. **窗口 C（`S8-GREEN-01` 完成後）**
   - `S8-GREEN-02` text/link/todo 映射
   - `S8-GREEN-03` image/document attachment 映射
   - `S8-GREEN-05` response template
   可分頭處理，再由一個 Agent 收斂到 shared Fairy adapter。

### 12.2 交接規則

- 任一 Agent 接手前，先確認上一個 slice 的 `RED` 測試已存在且可重現失敗。
- 若需要跨 slice 變更 schema 或 contract，必須先回寫 `docs/plan.md` / `docs/tasks.md`，再動程式碼。
- Connector、MCP、Fairy 三條線不得各自複製核心規則；一律回收進 `src/core/` 或 `src/shared/contracts/`。

---

## 13. Deferred / Out of Scope（不得混入 MVP）

以下項目明確延後，不應出現在上述 MVP task 的完成定義中：

- `sqlite-vec`、embedding-based retrieval、vector-first / hybrid-first 搜尋。
- mandatory daemon、background watcher、事件總線、multi-service infra。
- LLM-heavy summarization、網頁全文抓取、OCR、vision caption enrichment。
- 多裝置同步、多使用者權限、雲端備份、distributed coordination。
- at-rest encryption、完整附件下載/管理平台、rich media pipeline。
- 把 raw transcript 或 Telegram 全量聊天當成預設 recall surface。

---

## 14. MVP 整體完成判定

當以下條件都成立時，`docs/plan.md` 定義的 MVP 才算真正完成：

- 四類 session 來源可在啟動時做增量同步，且 replay 不重複寫入。
- `raw → normalized → distilled → retrieval` 分層流程完整，並可追溯 provenance。
- `memory.search` / `memory.get` / `memory.write` / `memory.capture_link` / `memory.capture_todo` / `memory.forget` / `memory.sync` / `memory.status` 全數可用。
- Fairy 與 CLI agents 共用同一份 `.memory/memory.db`；text / link / todo 可用，image 至少保留 attachment refs。
- `doctor` / `reindex` / `resync --full` / `export` 可在不手改 DB 的情況下修復或檢查系統。
- 預設 recall 仍維持短卡片、低 token、非 transcript dump。
- 所有關鍵流程都先經過紅燈測試，再以最小實作轉綠，最後完成重構與 hardening。
