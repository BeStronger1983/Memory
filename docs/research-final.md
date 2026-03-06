# 提案比較分析

## Claude 提案

### 核心優點
- **整體方向最接近可採納版本**：在四份提案中，Claude 提案最準確抓到這題的主軸不是「做一個很炫的向量系統」，而是做一個 **跨 Agent、跨 Session、local-first、可長期維護** 的共享記憶核心。
- **技術選型判斷成熟**：`TypeScript + Node.js`、`project-local SQLite`、`MCP-first` 與目前環境高度匹配，尤其 `reference/Fairy` 本身是 Node 專案，這點讓 Fairy 整合成本顯著降低。
- **分層記憶模型正確**：強調「記憶不是 transcript，而是從 session/log/channel 中提煉出的 durable memory」，這一點是整個系統能否長期可用的關鍵。
- **對 token 成本有實際策略**：提出 progressive disclosure、`memory_search` / `memory_get` 兩段式讀取、避免整份歷史直接灌進 prompt，這些都直接對應真實使用成本。
- **有吸收 OpenClaw 的正確部分**：借用 `memory_search` / `memory_get`、pre-compaction memory flush、recency-aware retrieval、MMR 等概念，但沒有把 OpenClaw 的整套重型向量與 sidecar 機制照單全收。

### 主要缺點
- **仍偏向把 daemon 與混合檢索提早預設化**：Claude 提案雖然比 Gemini 節制，但仍把 daemon + stdio bridge 與 hybrid retrieval 描述得過於前置；對 6 週 MVP 來說，這會擴大啟動面積與並發處理複雜度。
- **Fairy 的落地排程不夠前置**：雖然把 Fairy 視為重要場景，但在路線圖中 Fairy 更像後段整合，不符合本題「Fairy / Telegram 是第一級場景」的要求。
- **同步與修復細節不如 Copilot 提案具體**：對來源 cursor、壞檔隔離、增量重跑、provenance 與 repair 命令的定義還不夠落實。
- **部分檢索設計仍偏豪華**：四段式 hybrid retrieval、向量搜索與 MMR 同時出場，對第一版來說仍有 over-engineering 風險。

## Copilot 提案

### 核心優點
- **同步、去重、provenance 最嚴謹**：四份提案中，Copilot 提案對 `source_files` / `channel_cursors` / `sync_runs` / `provenance_json` 的設計最完整，這直接回應了「每次啟動都要同步且避免重複寫入」的核心要求。
- **資料表設計具可操作性**：雖然偏重，但 `sessions`、`turns`、`channel_events`、`memory_units`、`retrieval_feedback` 的拆分讓人很容易落成實作與追蹤問題。
- **失敗處理與退化行為寫得夠明確**：同步失敗時保留舊索引、單一來源失敗不阻斷全局查詢、把錯誤記錄到 `sync_runs`，這些都很符合單機系統應有的穩健性。
- **排序與 retention 規則具體**：其 ranking 公式、importance / recency 權重、soft/hard cap 與 retention job 都比其他提案更像可以直接實作的系統規則。
- **Fairy 被當成正式通道處理**：有 `channel_events`、`source_channel=telegram`、`chat_id/message_id` 去重，方向正確。

### 主要缺點
- **Python-first 與現況不匹配**：此專案與 `reference/Fairy` 都偏 Node/TS 生態，Python 並非不能做，但會把 Fairy 整合、多 Agent bootstrap、MCP 實作拆成兩套心智模型。
- **Schema 對 MVP 稍重**：其模型非常像一個完整的「Memory Hub 服務」，對 6 週 MVP 來說會把大量時間花在表設計與 service 邊界，而不是先把共享記憶真正跑起來。
- **太早把多媒體與完整通道事件都資料庫化**：`channel_events`、`media_sha256`、多層 session/turn 建模方向是好的，但第一版若全部做滿，容易拖累進度。
- **遺忘策略太快進入容量治理**：soft cap / hard cap / 大量刪除批次在沒有實際資料量前先上線，會讓系統提早變複雜。
- **仍有服務化傾向**：把記憶中樞視為獨立 hub/service 對後期沒問題，但第一版不該把可除錯的本地核心做成過度服務化的架構。

## Codex 提案

### 核心優點
- **Fairy 視角最到位**：四份提案中，Codex 最明確指出 Fairy 不能只是另一個 client，而是實際上的主 capture 入口；這個判斷非常接近真實使用方式。
- **shared core 的方向正確**：主張 Fairy 不該維護自己的真相來源，而應共用同一個 canonical memory core；這正好解決 `reference/Fairy` 目前 split memory 的問題。
- **直接觀察本機 session 來源格式**：明確指出 `~/.claude/projects/**/*.jsonl`、`~/.claude/history.jsonl`、`~/.copilot/session-state/**/events.jsonl`、`~/.gemini/tmp/**/chats/session-*.json`、`~/.codex/sessions/**/*.jsonl` 等實際來源，對 MVP 極有價值。
- **對 MCP 與 thin hints 的判斷清楚**：把 skill / AGENTS / GEMINI / custom instructions 降到提示層，而不是把它們當真正記憶層，這點正確。
- **能看到 Fairy 現況的限制**：指出 `reference/Fairy/src/telegram/bot.ts` 目前實際只處理 `message:text`，所以若要支援 link / image / todo，Telegram router 必須改。

### 主要缺點
- **仍把 daemon 視為很快就要引入的預設形態**：這在多 client 並發時有價值，但不是 MVP 必要條件。
- **對同步、去重、provenance 的設計不夠落實**：相較 Copilot 提案，Codex 對 manifest、cursor、壞檔與重試策略描述較少。
- **仍略早導入 hybrid/vector 思維**：雖然沒有像 Gemini 那麼重，但仍把 hybrid retrieval 當成近程能力，而不是在 lexical baseline 被證明不足後再加。
- **curated Markdown 的角色偏重**：把 `memory/curated/*.md` 保留為人類可讀層沒有問題，但不應讓它在 MVP 中與 canonical DB 並列為真相來源。

## Gemini 提案

### 核心優點
- **產品直覺簡單**：Gemini 提案在產品敘事上最直接，清楚把系統定位為「取代 Heptabase / Telegram Saved Messages 的共享記憶」。
- **很早就把 Fairy 與多模態放進主流程**：不是把 Telegram 當附錄，而是直接把 link / image / text / todo 都視為 capture 對象。
- **檢索排序概念正確但過於簡化**：以 similarity + importance + recency 做 composite score，方向沒錯。

### 主要缺點
- **LanceDB / vector-first 是錯誤的 MVP 起點**：這題的主風險不是向量召回，而是跨來源同步、去重、provenance、token 控制與維運可修復性。向量庫不是第一優先。
- **對 LLM 與遠端能力依賴過重**：一上來就做 vision caption、URL 摘要、向量化、語意去重，會讓 token 成本、外部依賴與 failure mode 大幅上升。
- **缺乏可修復性設計**：沒有把 migration、reindex、source manifest、parser version、quarantine 等真實系統運維需求寫清楚。
- **安全與內容污染風險被低估**：對 hostile web content、prompt injection、poisoned memory、社群網站內容限制與權限問題描述不足。
- **遺忘策略太粗糙**：直接把低價值舊記憶刪掉看似乾淨，但不利於 audit、修復與之後重建。

## 提案之間的關鍵衝突

| 面向 | 衝突方向 | 判斷 |
| --- | --- | --- |
| 程式語言 | Claude / Codex 主張 TypeScript；Copilot 主張 Python | **選 TypeScript + Node.js**。這最符合 Fairy 現況、MCP SDK 與多 CLI agent 的整合成本。 |
| Canonical store | Claude / Copilot / Codex 偏 SQLite；Gemini 偏 LanceDB | **選 project-local SQLite + FTS5**。向量不是 MVP 第一原則，SQLite 更容易 debug、repair、backup。 |
| 檢索 baseline | Claude / Codex 偏 hybrid；Gemini 偏 vector-first；Copilot 偏 FTS + metadata ranking | **選 lexical / FTS + metadata ranking 做 MVP baseline**；fuzzy rerank 與 sqlite-vec 僅作後續增強。 |
| 記憶模型 | 有的偏 transcript / turn storage；有的偏 distilled memory | **選 layered model：raw source records -> normalized events -> distilled memory items -> retrieval views**。既可追溯又能省 token。 |
| Agent 介面 | skill / instructions vs MCP vs local API | **選 MCP-first**；Fairy 因為同機且 Node-based，可直接吃 shared core library；skill / AGENTS / GEMINI / custom instructions 只做薄提示。 |
| 執行模型 | mandatory daemon vs stdio/serverless | **MVP 不強制 daemon**。先做本地 core + MCP stdio server + file lock；daemon 放到 Phase 2 依實際併發需求再加。 |
| 忘記策略 | immediate delete vs staged decay/archive | **選 staged forgetting**：先降權、再封存、再 compact，最後才 hard delete。 |
| Fairy 角色 | chat-first vs capture-first | **選 capture-first**。Fairy 要先把訊息變成可治理的 memory records，而不是期待模型在對話裡「自己記住」。 |
| 同步方式 | watcher / full scan / startup incremental | **選每次啟動都做 incremental scan**，必要時提供手動 full re-sync；watcher 不是 MVP 必需。 |
| 摘要策略 | LLM-heavy summarization vs deterministic structuring | **選 deterministic-first**。先結構化、再摘要；LLM 摘要只在長內容或明確需要時啟用。 |

## 保留與淘汰清單

### 應保留
- `TypeScript + Node.js` 作為核心實作語言。
- `project-local SQLite + FTS5` 作為 canonical store / index。
- `MCP tools-first` 作為跨 Agent 的主要介面。
- `raw -> normalized -> distilled -> retrieval views` 的分層記憶模型。
- OpenClaw 式的 `search` / `get` 二段式檢索與 progressive disclosure。
- Copilot 提案中的 source manifest、cursor、sync_runs、provenance、idempotent ingest 思路。
- Codex 提案中的 Fairy capture-first、shared core、thin hints 思路。
- staged forgetting：decay / archive / compact / delete。

### 應淘汰
- LanceDB / vector-first / embedding-first 的 MVP 路線。
- Python-first 的 MVP 路線。
- mandatory daemon、multi-service infra、distributed architecture。
- 把整份 transcript 直接當 long-term retrieval surface。
- 讓 skill / AGENTS / GEMINI / custom instructions 承擔真實儲存與檢索邏輯。
- 以 LLM 自動決定全部 importance / summary / dedup 的重度流程。
- 未經緩衝的 immediate hard delete。

### 應改造後保留
- **OpenClaw 的 memory_search / memory_get**：保留互動模式，但底層改成 SQLite-backed memory items，不以 Markdown 為 canonical source。
- **Claude / Codex 的 daemon 想法**：保留為 Phase 2 的可選部署形態，不列為 MVP prerequisite。
- **Copilot 的細緻 schema**：保留 provenance / sync / feedback 精神，但簡化成更聚焦的 canonical schema。
- **Gemini 的多模態 capture**：保留 Fairy 必須支援 text/link/todo/image 的方向，但 MVP 先把 image 當 attachment ref + metadata / caption，而不是強制做 vision enrichment。
- **Hybrid retrieval**：保留為後續加值，而不是第一版核心依賴。

# 最終整合策略

## 核心架構方向
- 建立一個 **project-local shared memory core**，以 `TypeScript + Node.js` 實作，存放於專案內 `.memory/memory.db`。
- 啟動時先做 **incremental session ingestion**，掃描 `~/.copilot`、`~/.gemini`、`~/.claude`、`~/.codex`，只處理新增或變更的來源物件。
- 採 **分層模型**：`raw source records -> normalized events -> distilled memory items -> retrieval views / metadata`。
- 對外提供 **MCP tools** 作為主要讀寫介面；對 Fairy 提供同一套 core library，確保 CLI Agents 與 Telegram Fairy 共用同一個 canonical store。
- 檢索以 **FTS5 + metadata ranking** 為 MVP baseline，預設只回傳短摘要與 metadata；必要時再用 `get` 取完整內容。
- 遺忘採 **先降權、再封存、再 compact，最後 hard delete** 的 staged forgetting，而不是直接刪掉。

## 為什麼這是最佳整合版本
1. **最符合現有環境**：Fairy 已是 Node-based，MCP 對多家 agent 的通用性也明顯高於 skill / vendor-specific memory。
2. **先解真正困難的事**：這題真正困難的是跨來源同步、dedup、provenance、token control、repairability，不是先上向量庫。
3. **local-first 且可修復**：SQLite + manifest + reindex / doctor / export 比 LanceDB / multi-service / cloud-first 容易除錯與遷移。
4. **Fairy 被納入核心，而不是附錄**：不再讓 Telegram 訊息只存在 chat transcript 或 Fairy 自己的 split memory 中。
5. **6 週內可交付**：把 daemon、sqlite-vec、vision enrichment、distributed sync 都往後放，讓第一版把真正可用的共享記憶先上線。

## 相較原始四份提案，這版改善了什麼
- **比 Claude 更務實**：保留其總體方向，但把 daemon、hybrid retrieval 與較重的檢索堆疊往後推。
- **比 Copilot 更貼近現況**：保留其同步與 provenance 的嚴謹性，但改成 TypeScript / Node，降低 Fairy 與 MCP 實作摩擦。
- **比 Codex 更完整**：保留 Fairy capture-first 與 shared core 的強項，同時補上 manifest、parser version、repair / migration、failure handling。
- **比 Gemini 更落地**：保留 Fairy first-class 與多模態視角，但移除 vector-first、LLM-heavy summarization、過早 vision 化與粗糙 GC。

## 主動補強（不是沿用原提案）
- **加入 source manifest / parser version / quarantine 機制**，讓格式變動、壞檔與部分失敗可被定位與重跑。
- **明確區分 capture 與 recall surface**：不是所有 raw data 都能被直接檢索到，避免記憶污染。
- **加入 Telegram 污染控制**：只有明確 capture 意圖、連結、todo、附件等高訊號內容進 durable memory；一般聊天預設不長期保存。
- **把 correction / supersede / evidence links 納入模型**：不只寫入，還要能修正、追溯、合併與撤回。
- **把 repair / reindex / export / backup 視為正式需求**：這是單機 local-first 系統能否長期使用的關鍵。

## MVP 必做與延後項目

### MVP 必做
- TypeScript + Node.js core。
- `.memory/memory.db` canonical store 與 FTS5 索引。
- 四個來源 root 的 incremental scan 與 source manifest。
- `raw -> normalized -> distilled` pipeline。
- `search` / `get` / `write` / `capture_link` / `capture_todo` / `forget` / `sync` 基本工具。
- Fairy text / link / todo capture 與 image attachment refs。
- dedup、provenance、staged forgetting、logging、reindex / doctor / export。

### 應延後
- sqlite-vec / 向量檢索。
- mandatory daemon 與 background watchers。
- vision OCR / caption enhancement。
- 自動化大量網頁擷取與 LLM-heavy summarization。
- 多裝置同步、多使用者權限模型、加密 at rest。

## 要特別避免的 over-engineering
- 不做 vector-first、embedding-first 的 canonical architecture。
- 不做一開始就多 service / queue / distributed components。
- 不做所有資料都跑 LLM 摘要、分類、importance 打分。
- 不把 Telegram bot、memory hub、retrieval service 拆成多個部署單位。
- 不在沒有明確證據前導入 watcher、daemon、MMR、feedback learning 與複雜 ranking learning。

## 6 週內做出高價值 MVP 的取捨原則
1. **單機單使用者優先**：先把單機真的穩定跑起來，再談跨裝置同步。
2. **deterministic first**：能用 manifest、hash、cursor、規則判斷的，不先交給模型。
3. **retrieval surface 要乾淨**：寧可少記一點，也不要把低價值 transcript 全灌進長期記憶。
4. **MCP tools 要小而穩**：先把最小可用工具面做好，不先做一整套複雜 API。
5. **Fairy 要在 MVP 內真正可用**：至少做到 text / link / todo 可記、可查、可追溯；image 先有 attachment ref 即可。

# 最終提案（完整正式版）

## 最終提案標題
**Project-Local Shared Memory Core：跨 Agent / 跨 Session / Telegram Fairy 的本地優先共享記憶系統**

## 1. Executive Summary
本提案建議在本專案內建立一個 **project-local、single-machine、local-first** 的共享記憶核心，讓 GitHub Copilot CLI、GitHub Copilot CLI SDK、Gemini CLI、Claude Code、Codex CLI 與 Telegram Fairy 能夠共用同一套持久化記憶。系統每次啟動時都會增量掃描 `~/.copilot`、`~/.gemini`、`~/.claude`、`~/.codex` 的 session 記錄，把新增或變更的內容同步到專案內的 canonical memory store。

MVP 的核心技術棧為 **TypeScript + Node.js 22 LTS + SQLite + FTS5 + MCP tools**。SQLite 提供可觀察、可修復、可遷移的 canonical store；FTS5 與 metadata ranking 提供足以應付第一版的全文 / 模糊 / recency / importance-aware retrieval；MCP tools 提供跨 Agent 的最低共同分母整合方式；Fairy 則直接使用同一套 core library，共享相同資料模型、同一份 DB、同一套同步與檢索邏輯。

這個方案的目標不是做最華麗的向量記憶系統，而是做一個 **6 週內可交付、可維運、低 token、可 debug、可 repair** 的共享記憶基礎設施。第一版先解決同步、去重、provenance、搜尋、token control、Fairy capture 與 staged forgetting；向量檢索、vision enrichment、daemon、watchers 與多裝置同步則放到後續階段。

## 2. Problem Statement
目前的記憶高度分散，造成以下實際問題：

- **記憶散落在不同 Agent / session / 工具中**：Copilot、Gemini、Claude、Codex 各自留下 session 記錄，但彼此無法直接共用。
- **跨 Agent 無法共享上下文**：在某個 agent 中確認的偏好、決策、工作紀錄，換到另一個 agent 後往往必須重講。
- **Telegram / Fairy 與 CLI workflow 斷裂**：你已經把 Fairy 視為日常 capture 入口，但現有系統無法把 Telegram 裡的 link、text、todo、image 自然地納入同一套共享記憶。
- **session transcript 不等於可檢索的記憶**：原始對話很多是噪音、暫時性錯誤、重複討論或低價值上下文；若直接拿來檢索，會污染召回結果與增加 token 成本。
- **缺乏可控的 token 策略**：如果沒有分層與 progressive disclosure，最終只會變成把大量歷史資料再度灌進 prompt，失去記憶系統本來的價值。
- **缺乏修復與治理能力**：沒有 manifest、provenance、reindex、repair、forget / correct 流程，就無法長期維護一個會持續成長的記憶庫。

## 3. Goals and Non-Goals

### Goals
- 在本專案內建立 **單一 canonical memory store**，供多 Agent 與 Fairy 共用。
- 每次啟動都能對 `~/.copilot`、`~/.gemini`、`~/.claude`、`~/.codex` 做 **incremental sync**。
- 支援記憶的 **儲存、讀取、更新、去重、排序、淡化、封存與刪除**。
- 提供 **低 token 成本** 的查詢結果：預設先回摘要，再按需讀明細。
- 讓 Fairy 能正式支援 **text / link / todo**，以及 **image attachment refs** 的 capture 與 recall。
- 保留 **provenance、repairability、auditability**，可追溯記憶來自哪個 agent / session / message。

### Non-Goals
- 第一版不做 cloud-first / distributed / multi-service 架構。
- 第一版不把向量檢索、reranker、MMR、feedback learning 當必要前提。
- 第一版不做完整的 vision OCR / caption / webpage deep summarization pipeline。
- 第一版不做多使用者與多裝置同步。
- 第一版不把所有 transcript 都做成 long-term searchable memory。
- 第一版不把 vendor-specific memory（例如各家 agent 的內建 memory）當 canonical source。

## 4. User Scenarios / Usage Flows

### 4.1 Agent 啟動時同步本地 session 記錄進記憶庫
1. `memory core` 啟動，取得 sync lock。
2. 讀取 `.memory/memory.db` 內的 source manifest（上次看到的 path、mtime、size、hash、cursor、parser_version）。
3. 掃描 `~/.copilot`、`~/.gemini`、`~/.claude`、`~/.codex`。
4. 只解析新增或變更的來源物件，建立 `raw_records` 與 `normalized_events`。
5. 對高訊號內容做 distill，upsert 成 `memory_items`。
6. 更新 FTS5 與 sync report；若沒有變更，快速結束。

### 4.2 Agent 查詢記憶
1. Agent 透過 MCP 呼叫 `memory.search(query, filters)`。
2. 系統先用 FTS5 + metadata ranking 找候選記憶，預設只回前 3-5 張記憶卡片。
3. Agent 從結果中挑需要的記憶，再用 `memory.get(id)` 取回完整內容與證據片段。
4. Agent 只把必要內容帶回 prompt，而不是整份記憶庫。

### 4.3 Agent 寫入記憶
1. 使用者明確說「記住這件事」或 agent 判定為 durable memory。
2. Agent 透過 MCP 呼叫 `memory.write(kind, text, importance, tags, scope)`。
3. 系統建立 `memory_item`，附上來源 agent、session、timestamp、evidence ref。
4. 如果命中既有 identity key，系統不新增重複記憶，而是強化 `reinforcement_count` 並更新 `last_seen_at`。

### 4.4 Fairy 從 Telegram 接收文字 / 連結 / 圖片 / 待辦事項並寫入記憶
1. Fairy 收到 Telegram 訊息，先走 **capture router**，不是先丟給一般對話模型。
2. 如果是 text、link、todo，直接正規化為 `telegram capture event`；如果是 image，先建立 attachment ref、caption 與 metadata。
3. 系統將該訊息寫入 `raw_records`，再轉成 `normalized_event`。
4. 根據規則產生 `memory_item`：例如 `bookmark`、`todo`、`note`、`attachment`。
5. Fairy 回覆「已記下」或提供簡短摘要與記憶 ID。

### 4.5 Fairy 回答查詢並取回最相關記憶
1. 使用者在 Telegram 問「上次記的 GitHub 連結在哪？」或「我有哪些未完成待辦？」。
2. Fairy 呼叫 `memory.search()`，取得低 token 的記憶卡片。
3. 若結果足夠，Fairy 直接用卡片回覆；若需要細節，再呼叫 `memory.get()`。
4. 回覆時附上來源時間、類型與簡短證據，避免把大段原文灌回對話。

### 4.6 記憶更新、合併、淡化、淘汰
1. 新的 session / Telegram capture 進來後，若與既有 memory identity 相同，系統做 reinforcement，而不是重複新增。
2. 若使用者修正或覆蓋既有記憶，建立新版本並標記 `supersedes` 舊記憶。
3. 遺忘排程定期將低價值舊記憶從 `active` 降到 `cooling` / `archived`。
4. 被 archived 的記憶不會出現在預設搜尋中，但仍可顯式查到；只有符合條件時才 hard delete。

## 5. Functional Requirements

- **FR-1 Ingest**：系統必須能在每次啟動時掃描指定來源 root，偵測新增或變更的 session 來源。
- **FR-2 Parse / Normalize**：系統必須提供 source-specific parser registry，把不同 JSON / JSONL / SQLite / Telegram 事件轉成共同的 normalized event schema。
- **FR-3 Dedup**：系統必須在 raw record 層與 distilled memory 層都支援去重，避免重複 ingest 與重複記憶。
- **FR-4 Summarize**：系統必須能為長內容產生短摘要，但 MVP 以 deterministic 摘要與結構化壓縮為主，LLM 摘要為選用流程。
- **FR-5 Tag / Classify**：系統必須支援把內容標成 `fact`、`preference`、`decision`、`todo`、`bookmark`、`attachment`、`episode` 等類型。
- **FR-6 Index**：系統必須建立 FTS5 索引與必要的 metadata indexes，支援更新與重建。
- **FR-7 Retrieve**：系統必須支援 query、filters、ranking、progressive disclosure 與按需讀取明細。
- **FR-8 Update / Correct**：系統必須支援修改、覆蓋、supersede 與 soft delete / forget。
- **FR-9 Forget / Decay**：系統必須支援 importance / recency-aware 的 staged forgetting。
- **FR-10 Import from Sessions**：系統必須支援從 Copilot、Gemini、Claude、Codex 的 session 來源做增量匯入。
- **FR-11 Write / Read APIs for Agents**：系統必須以 MCP tools 提供最小可用的讀寫 API。
- **FR-12 Fairy / Telegram Integration**：系統必須支援 Fairy 對 Telegram text / link / todo 的正式寫入與查詢；image 在 MVP 中至少要能以 attachment ref + metadata 的形式進入系統。
- **FR-13 Repair / Reindex**：系統必須提供 `reindex`、`doctor`、`resync`、`export` 等維護能力。
- **FR-14 Provenance / Audit**：每筆記憶都必須可追溯到原始來源與匯入版本。

## 6. Non-Functional Requirements

- **NFR-1 Token efficiency**：預設 `search` 回傳總量應控制在約 600 tokens 內；單張記憶卡不超過約 120 tokens；不自動注入完整 transcript。
- **NFR-2 Latency**：本地 10 萬筆 `memory_items` 規模下，`search` 目標 `p95 < 250ms`、`get` 目標 `p95 < 100ms`。
- **NFR-3 Startup sync performance**：在 `< 200` 個變更來源物件的情境下，增量同步目標 `p95 < 10s`；沒有變更時應為秒級返回。
- **NFR-4 Local-first / privacy**：canonical store、索引與 log 預設全部留在本機專案資料夾中；不要求外部向量服務。
- **NFR-5 Reliability**：同步必須 idempotent、可中斷續跑、單來源失敗不拖垮整體查詢。
- **NFR-6 Observability**：必須有 sync logs、metrics、error counters、debug commands 與 provenance 查詢。
- **NFR-7 Maintainability**：必須支援 parser versioning、schema migrations、backup 與 repair。
- **NFR-8 Extensibility**：未來新增 agent connector、sqlite-vec、daemon、encryption 不應推翻既有 canonical schema。
- **NFR-9 Portability**：以 macOS 與 Linux 為主要平台；Windows 透過 WSL 為次要支援。
- **NFR-10 Backward compatibility**：來源格式變動時應保留 unknown fields 與 raw payload，允許 parser 升級後重跑。
- **NFR-11 Failure recovery**：遇到壞檔、截斷 JSONL、schema mismatch、attachment 下載失敗時，系統必須可 quarantine 與重試。

## 7. Memory Model Design

### 7.1 分層模型

| Layer | 目的 | 主要內容 | 是否預設可檢索 | 備註 |
| --- | --- | --- | --- | --- |
| Raw source records | 保留來源證據與最小 lossless 匯入結果 | 原始 record payload、source path、offset / rowid、hash、timestamp | 否 | 用於 provenance、repair、reparse |
| Normalized events | 把不同來源轉成共同事件模型 | role、content、content_type、session/thread、actor、attachments、provenance | 否 | 供 distillation 與 debug |
| Distilled memory items | 真正的 durable memory | fact / preference / decision / todo / bookmark / attachment / episode | 是 | 主要 recall surface |
| Retrieval views / metadata | 讓查詢可控且省 token | FTS rows、ranking stats、cluster / alias、feedback、state | 是（間接） | 只輔助排序與召回 |

### 7.2 記憶類型
- `fact`：長期穩定事實，例如 repo 路徑、偏好工具鏈、環境設定。
- `preference`：使用者偏好，例如語言、風格、工作習慣。
- `decision`：已做出的技術或產品決策。
- `todo`：待辦與其狀態。
- `bookmark`：值得保留的 link / URL / resource。
- `attachment`：圖片或檔案附件的 reference 與摘要欄位。
- `episode`：單次工作脈絡或短期情境記憶。
- `resolution`：某個問題的解法與結果。

### 7.3 寫入格式
每個 `memory_item` 至少包含以下欄位：
- `id`
- `kind`
- `title`
- `summary`
- `canonical_text`
- `tags[]`
- `canonical_uri`（若為 link）
- `importance`（1-5）
- `confidence`（0-1）
- `state`（`active | cooling | archived | deleted`）
- `first_seen_at`
- `last_seen_at`
- `last_recalled_at`
- `reinforcement_count`
- `pinned`
- `scope`（例如 project / telegram / agent / global）
- `source_refs[]`（連到 evidence）
- `parser_version` / `distiller_version`

### 7.4 更新策略
- **Explicit write**：來自 agent 或 Fairy 的明確寫入，直接產生 `memory_item`。
- **Ingest distill**：來自 session / Telegram capture 的內容，先成為 `normalized_event`，再依規則抽取出 `memory_item`。
- **Reinforcement update**：若新內容命中既有 `memory_identity_key`，則更新 `last_seen_at`、`reinforcement_count`、`source_refs`，不新增重複 item。
- **Correction / Supersede**：若使用者修正舊記憶，建立新 item，舊 item 標記 `superseded_by`，保留 provenance。

### 7.5 去重策略
- **Raw record 去重**：
  - `raw_record_key = sha256(source_agent + source_object_id + external_event_id + content_hash)`
  - 相同 `raw_record_key` 只 ingest 一次。
- **Memory item 去重**：
  - `memory_identity_key = sha256(kind + normalized_subject + normalized_body + scope + canonical_uri)`
  - 對 `todo`、`bookmark`、`preference`、`decision` 使用較保守的 exact / canonical match。
- **近重複處理**：
  - MVP 僅在高信心條件下自動合併，例如相同 canonical URL、相同 normalized todo text。
  - 其餘近重複先標 `cluster_id`，搜尋時做結果去重，不急著自動 merge。

### 7.6 合併策略
- **自動合併**：只限 exact duplicate 或 deterministic duplicate。
- **半自動合併**：若多筆記憶 title / URI / subject 相同但 text 略有差異，系統可建立 `merge_candidate` 標記，供後續命令或人工處理。
- **Evidence-preserving merge**：合併後不是丟掉舊資料，而是把多個 `source_ref` 掛到同一個 canonical item 上。

### 7.7 Forgetting / Archival / Decay
- `pinned = true`、`decision`、`preference`、未完成 `todo`：**不自動 hard delete**。
- `episode` / 低價值 `bookmark`：較短半衰期，先進 `cooling`。
- `fact` / `resolution`：中長半衰期。
- `attachment`：若只有檔案 ref 且沒有 note / caption / recall，可較快進 `cooling`。
- 週期性 retention job：
  1. 根據 importance、recency、reinforcement 重新評分。
  2. 低分 item 從 `active` 降為 `cooling`。
  3. 長期未召回的 `cooling` item 進 `archived`，退出預設搜尋。
  4. `archived` item 先做 compact summary 或 export，再考慮 hard delete。

### 7.8 何時保留原始資料，何時只保留摘要
- **保留原文 / canonical_text**：
  - 使用者明確寫下的短 note、todo、preference、decision。
  - 連結的使用者備註、圖片 caption、簡短 bookmark 摘要。
  - resolution / fact 的關鍵證據片段。
- **只保留摘要於 retrieval surface**：
  - 長 transcript、長篇網頁內容、多輪 episode。
  - 大段 log、暫時性錯誤輸出、低價值工具回傳。
- **保留在 raw layer 但不預設召回**：
  - 原始 session records、Telegram 原始 payload、attachment metadata。

## 8. Retrieval Strategy

### 8.1 MVP 檢索原則
- 以 **FTS5 + metadata ranking** 為第一版 baseline。
- 先做 **候選召回**，再做 **metadata 加權**，最後才做可選的 fuzzy fallback。
- 預設不使用向量檢索；只有在 lexical recall 已證明不足時，才加 `sqlite-vec` 或 embedding-based augmentation。

### 8.2 Candidate Retrieval
1. 對 `memory_items_fts` 做 FTS5 查詢，索引欄位至少包含：`title`、`summary`、`canonical_text`、`tags`、`canonical_uri`、`entity_keys`。
2. 先套用 metadata filters：`kind`、`scope`、`source_agent`、`time_range`、`state != archived`（預設）。
3. 取前 `N = 80` 筆候選。
4. 依 `cluster_id` 去除近重複，只保留每個 cluster 中分數最高的一筆做排序。

### 8.3 Ranking Formula
定義：
- `relevance = bm25_norm`（將 BM25 正規化到 `0..1`）
- `importance = importance / 5`
- `recency = exp(-ln(2) * age_days / half_life(kind))`
- `reinforcement = min(log(1 + reinforcement_count) / log(10), 1)`
- `exact_bonus = 0.10`（query 命中 exact URL / repo / identifier 時）
- `open_todo_bonus = 0.08`（未完成 todo）
- `pin_bonus = 0.12`（pinned item）
- `archived_penalty = 0.15`（顯式查 archived 時才可能出現）

MVP 預設分數公式：

```text
score =
  0.50 * relevance +
  0.20 * importance +
  0.20 * recency +
  0.10 * reinforcement +
  exact_bonus +
  open_todo_bonus +
  pin_bonus -
  archived_penalty
```

預設：
- `top_k = 5`
- `min_score = 0.35`
- `half_life(kind)`：
  - `todo(open)`：無衰減
  - `decision` / `preference`：180 天以上或不自動衰減
  - `fact` / `resolution`：90 天
  - `bookmark`：45 天
  - `episode`：30 天

### 8.4 模糊搜尋怎麼做
- MVP 不做全庫 fuzzy scan。
- 當 `FTS5` 結果不足 3 筆，或最佳結果低於 `min_score` 時，對候選集與近期高價值 items 做 **Fuse.js / trigram-style rerank**。
- fuzzy 只對 `title`、`summary`、`tags`、`canonical_uri`、`entity_keys` 生效，避免對整庫長文做昂貴處理。

### 8.5 是否需要 hybrid search
- **MVP 不需要**。對這題來說，lexical + metadata ranking 已足夠解決大部分 query：repo、路徑、工具、連結、待辦、偏好、決策、關鍵字都更適合先用 FTS。
- **Phase 2 才考慮 hybrid**：只有當真實使用資料顯示 paraphrase / semantic recall 明顯不足，且 lexical 查詢 precision 已穩定時，再引入 `sqlite-vec`。

### 8.6 如何降低 token 消耗
- `search` 預設只回傳記憶卡片，不回全文。
- 每張卡片包含：`id`、`kind`、`summary`、`why_matched`、`time_hint`、`source_hint`、`score`。
- `get` 才回傳 `canonical_text`、結構化欄位與最多 2 段 evidence excerpts。
- 同 cluster / 同 session / 同 URL 的結果只回 1 筆，避免重複上下文。
- 預設排除 archived 與低價值舊 episode，避免歷史噪音一直被撈上來。

### 8.7 查詢時回傳什麼層級的內容
- **預設 `search`**：摘要 + metadata + provenance hint。
- **按需 `get`**：完整 canonical text + evidence。
- **Fairy 回覆**：優先用卡片摘要；只有使用者追問時再讀明細。
- **Agent prompt**：只注入最少必要的 `summary` / `canonical_text` 片段，不注入 raw transcript。

## 9. Storage & Index Design

### 9.1 專案內儲存結構

```text
.memory/
  memory.db
  attachments/
  backups/
  exports/
  logs/
```

- `.memory/memory.db`：canonical store。
- `.memory/attachments/`：Telegram image / file 的本地 cache（若啟用下載）。
- `.memory/backups/`：migration 前備份與週期性快照。
- `.memory/exports/`：人工檢查、匯出、compact summaries。
- `.memory/logs/`：sync 與 repair 相關 log。

### 9.2 為什麼選 SQLite + FTS5
- **本地單檔易管理**：很適合 project-local、single-machine 架構。
- **易 debug / 易 repair**：出問題時可以直接用 SQLite 工具檢查資料，不需要額外服務。
- **更新與去重友善**：UPSERT、transaction、WAL、index rebuild 都成熟。
- **模糊搜尋與排序夠用**：FTS5 對關鍵字、路徑、repo、URL、todo、decision 等 query 足夠強。
- **未來可漸進增強**：若 Phase 2 需要向量，可在不推翻 canonical schema 的前提下加 `sqlite-vec`。

### 9.3 Schema 設計原則
- **一個 canonical DB**，不分散到多個真相來源。
- **來源與衍生資料分層**：raw、normalized、distilled 分開存，方便重跑與修正。
- **所有衍生結果都可追溯**：每筆記憶都可連回 source record / parser version / distiller version。
- **soft delete 優先**：平常不做不可逆 mutation。
- **JSON 欄位保留彈性，B-tree / FTS 保留效能**。

### 9.4 代表性資料表

| Table | 目的 | 關鍵欄位 |
| --- | --- | --- |
| `source_roots` | 設定與註冊來源 root | `agent`, `root_path`, `enabled`, `connector_version` |
| `source_objects` | 記錄每個來源檔 / DB 物件的同步狀態 | `id`, `agent`, `path`, `mtime`, `size`, `content_hash`, `cursor`, `parser_version`, `last_ingested_at` |
| `raw_records` | 最小 lossless 匯入層 | `id`, `source_object_id`, `external_session_id`, `external_event_id`, `raw_text`, `raw_json`, `record_hash`, `observed_at` |
| `normalized_events` | 共用事件模型 | `id`, `session_key`, `role`, `content_text`, `content_type`, `thread_key`, `attachments_json`, `event_at`, `provenance_json` |
| `memory_items` | durable memory 主表 | `id`, `kind`, `title`, `summary`, `canonical_text`, `importance`, `confidence`, `state`, `scope`, `canonical_uri`, `cluster_id`, `pinned` |
| `memory_evidence` | 記憶與來源證據對應 | `memory_id`, `normalized_event_id`, `excerpt`, `source_rank` |
| `attachments` | Telegram / channel 附件引用 | `id`, `telegram_file_id`, `sha256`, `mime_type`, `local_path`, `caption`, `metadata_json` |
| `retrieval_feedback` | 未來 ranking 調整與 audit | `id`, `memory_id`, `signal`, `actor`, `created_at` |
| `sync_runs` | 每次同步的報表與錯誤 | `id`, `started_at`, `finished_at`, `mode`, `sources_json`, `status`, `stats_json`, `error_text` |
| `schema_migrations` | migration 與版本控制 | `version`, `applied_at` |

### 9.5 Index 設計
- `memory_items_fts`：FTS5 virtual table，索引 `title`、`summary`、`canonical_text`、`tags`、`canonical_uri`、`entity_keys`。
- B-tree indexes：
  - `memory_items(kind, state, scope)`
  - `memory_items(importance, pinned, last_seen_at)`
  - `memory_items(last_recalled_at, reinforcement_count)`
  - `source_objects(agent, path, content_hash, parser_version)`
  - `raw_records(source_object_id, external_event_id, record_hash)`

### 9.6 備份 / 匯出 / 修復
- 每次破壞性 migration 前執行 `VACUUM INTO .memory/backups/<timestamp>.db`。
- 支援 `memory export --format jsonl|md` 將記憶與 provenance 匯出。
- 支援 `memory doctor` 檢查 source manifest 與索引一致性。
- 支援 `memory reindex --source <agent>` 與 `memory resync --full`。
- attachments 可個別修復或重新下載，不應阻塞 DB 本身的查詢能力。

## 10. Programming Language & Runtime Recommendation

### 10.1 候選比較

| 評估面向 | TypeScript + Node.js | Python | Go / Rust |
| --- | --- | --- | --- |
| 檔案系統與 JSON/JSONL 處理 | 很強，且與現有 CLI / Fairy 生態一致 | 很強 | 很強 |
| CLI / local service / MCP | **非常適合**，SDK 與工具鏈成熟 | 可行，但 Fairy 整合會多一層 runtime split | 可行，但 MCP 與現有專案整合成本較高 |
| SQLite / FTS 生態 | 夠成熟，`better-sqlite3` 類方案穩定 | 很成熟 | 成熟 |
| 跨平台與分發 | `npm` / `npx` 友善，多 Agent 容易接 | 需管理 venv / interpreter / deps | 需編譯與額外建置流程 |
| 開發速度 | **高** | 高 | 中 |
| 維護成本 | 低到中，與 Fairy 共用語言最省 | 中 | 中到高 |
| 與各 Agent 整合 | **最佳**，MCP tools 與 config 指南多 | 可行 | 可行 |
| Fairy / Telegram integration | **最佳**，Fairy 已是 Node-based | 需 bridge / sidecar | 需 bridge / FFI / IPC |

### 10.2 最終建議
選擇 **TypeScript + Node.js 22 LTS** 作為 MVP 的核心實作語言與 runtime。

原因不是抽象的「生態較多」，而是以下幾點：
- `reference/Fairy` 已是 Node 專案，直接共享 memory core library 最省事。
- MCP 生態與多數 CLI agent 的本地整合指引都對 Node/TS 很友善。
- 本題的工作重心是 **來源掃描、檔案解析、SQLite、MCP、Telegram routing、ranking、repairability**，不是需要 Python 才有優勢的模型研發。
- 若後續真的需要本地 reranker / embedding sidecar，也可以在 Phase 2 以可選子模組方式導入，不必一開始就把核心放在 Python。

## 11. Agent Integration Strategy

### 11.1 介面方式比較

| 方式 | 優點 | 缺點 | 決策 |
| --- | --- | --- | --- |
| MCP tools | 跨 vendor、結構化、token 省、可維護 | 需要每家 agent 設定 MCP | **主要方案** |
| skill / AGENTS / GEMINI / custom instructions | 成本低、易提示行為 | 吃 prompt token、不可作為 canonical memory 介面 | **薄提示層** |
| local API / shared core library | 最適合同機 app，如 Fairy | 對跨 vendor agent 不通用 | **Fairy 專用次要方案** |
| CLI wrapper | 易於 bootstrap 與手動調試 | 不是所有 agent 都適合作為主整合層 | **輔助方案** |
| daemon | 可共享 cache、減少重複啟動 | MVP 複雜度較高 | **Phase 2 選配** |

### 11.2 最終建議
- **主要對外介面**：`memory-mcp`（stdio MCP server）。
- **主要工具面**：
  - `memory.sync`
  - `memory.search`
  - `memory.get`
  - `memory.write`
  - `memory.capture_link`
  - `memory.capture_todo`
  - `memory.forget`
- **薄提示層**：在 AGENTS / GEMINI / CLAUDE / custom instructions 中只保留簡短規則，例如「詢問過往偏好、決策、待辦、歷史工作前先做 memory.search；使用者說『記住』時呼叫 memory.write。」

### 11.3 各 Agent 的整合方式

| Agent | 讀取記憶 | 寫入記憶 | 啟動同步 | 實作備註 |
| --- | --- | --- | --- | --- |
| GitHub Copilot CLI | MCP `search/get` | MCP `write/capture_*` | `memory-mcp` 啟動時自動 sync | 可用 AGENTS / custom instructions 作薄提示 |
| GitHub Copilot CLI SDK | 同上 | 同上 | 同上 | 與 Copilot CLI 共用同一套工具 schema |
| Gemini CLI | MCP `search/get` | MCP `write/capture_*` | 同上 | 用 `GEMINI.md` 或 command hints 提醒先查記憶 |
| Claude Code | MCP `search/get` | MCP `write/capture_*` | 同上 | `CLAUDE.md` 只放薄提示 |
| Codex CLI | MCP `search/get` | MCP `write/capture_*` | 同上 | `AGENTS.md` 作薄提示，不承擔資料邏輯 |
| Fairy / Telegram | 直接呼叫 shared core library；必要時可走 MCP | 同上 | bot 啟動時呼叫同一套 sync | Fairy 不應維護自己的獨立真相來源 |

### 11.4 哪些整合方式實作成本最低、最省 token、最易維護
- **實作成本最低**：MCP tools + Fairy direct core library。
- **最省 token**：MCP `search` / `get` + 薄提示，而不是把大量 memory 規則塞進 prompt。
- **最易長期維護**：把商業邏輯收斂在 shared core 與 canonical DB，避免每個 agent 都有一套私有 memory 邏輯。

## 12. Session Ingestion Design

### 12.1 來源根目錄與已知格式
- GitHub Copilot CLI / SDK：根目錄 `~/.copilot`；已知可見 `session-state/**/events.jsonl`，並應支援 `session-store.db` 這類 SQLite 來源若存在。
- Gemini CLI：根目錄 `~/.gemini`；已知可見 `tmp/**/chats/session-*.json`。
- Claude Code：根目錄 `~/.claude`；已知可見 `projects/**/*.jsonl` 與 `history.jsonl`。
- Codex CLI：根目錄 `~/.codex`；已知可見 `sessions/**/*.jsonl` 與 `history.jsonl`。

### 12.2 增量同步機制
1. 啟動時取得 `sync.lock`，避免多個 process 同時 ingest。
2. 掃描來源 root，建立來源物件列表。
3. 對每個來源物件計算或更新 manifest：`path`、`mtime`、`size`、`content_hash`、`cursor`、`parser_version`。
4. 只處理新增、變更、截斷或 parser version 升級後需要重跑的來源物件。
5. 將新的 raw records 寫入 transaction，成功後再寫 normalized events 與 memory items。
6. 更新 `sync_runs` 與 source manifest。

### 12.3 避免重複 ingest
- JSONL 來源：使用 `cursor = byte_offset` + 檔頭 hash；若檔案截斷或 rotate，回退到全檔重跑。
- JSON 來源：以 `mtime + size + content_hash` 判定是否重跑。
- SQLite 來源：若有可用 `rowid` / `updated_at` watermark 則做增量；否則以資料表 hash / snapshot 判定重跑。
- raw record 層以 `raw_record_key` 做 UPSERT，memory item 層以 `memory_identity_key` 做 reinforcement。

### 12.4 如何處理格式差異
- 為每個 agent 提供 **connector + parser registry**。
- parser 先做 **format detection**，再轉成共同 `normalized_event`。
- unknown fields 原樣存入 `raw_json`，避免 parser 一更新就丟失資訊。
- 所有 parser 都需帶 `parser_version`，版本升級後允許重跑 distillation。

### 12.5 如何處理壞檔 / 大檔 / 不完整資料
- JSONL 以 streaming 方式讀取，單行錯誤只 quarantine 該 record，不整檔失敗。
- 單一來源物件失敗時，sync run 標記 `partial`，但整體查詢仍可使用舊索引。
- 遇到截斷或不完整來源時，將來源物件標記 `needs_retry`，下次啟動再重試。
- 對異常大檔採分段 ingest，避免一次 transaction 過大。

### 12.6 Source provenance
每筆 `memory_item` 必須可追溯到：
- `source_agent`
- `source_root`
- `source_path`
- `external_session_id`
- `external_event_id`
- `observed_at`
- `parser_version`
- `sync_run_id`
- `excerpt / evidence`

### 12.7 Versioning / Checkpoints
- DB 自身使用 `schema_migrations`。
- parser / distiller 各自有版本欄位。
- 每次 sync 都有 `sync_runs` 報表。
- 每次重大 migration 前先備份 `.memory/backups/*.db`。
- 提供 `memory reparse --agent <name>` 與 `memory rebuild-index`，避免 schema 演進後無法自救。

## 13. Fairy / Telegram Integration Design

### 13.1 設計立場
Fairy / Telegram 是 **正式需求，不是附加功能**。MVP 中 Fairy 必須成為共享記憶系統的第一級 client，並共用同一個 canonical memory core，而不是維持獨立的 split memory。

### 13.2 Fairy 的處理流程
1. Telegram update 進入 Fairy。
2. 先走 **capture router**：判斷是 `text`、`link`、`todo`、`image`、一般 chat。
3. 對高訊號內容建立 `raw_record`。
4. 正規化為 `normalized_event`。
5. 依規則產生 `memory_item` 或 `attachment ref`。
6. Fairy 再決定是否要進一步用 LLM 產生對話回覆。

### 13.3 Fairy 如何接收與寫入不同內容

| 類型 | MVP 寫法 | 是否進 durable memory | 備註 |
| --- | --- | --- | --- |
| Text | 建立 note / fact / preference / episode | 視 intent 與規則 | 明確「記住」優先進 durable memory |
| Link | 建立 bookmark，保存 URL、canonical URL、domain、note、title preview | 是 | 不預設抓整頁全文；先存 ref + note |
| Todo | 建立結構化 todo | 是 | 至少含 text、status、created_at、source_message_id |
| Image | 建立 attachment ref + caption + metadata | 是，但先以 ref 形式 | richer vision enrichment 延後 |

### 13.4 Fairy 如何抽取重點後寫入記憶
- **Text**：若有明確 capture intent（如「記住」「幫我存」「之後提醒」），直接入 durable memory；否則先作 episode 或不寫入。
- **Link**：保存原始 URL、canonical URL、domain、使用者備註與 preview title；只有在明確需要時才 fetch / summarize 網頁。
- **Todo**：以結構化欄位寫入，不以自由文字片段混在一般筆記中。
- **Image**：保存 Telegram `file_id`、caption、mime、size、sha256（若下載），以及可選的 local path；不在 MVP 強制做 OCR / vision。

### 13.5 Fairy 如何回覆查詢
- Fairy 預設用 `memory.search` 取得 3-5 張記憶卡片。
- 若使用者只問「幫我找回」，直接回卡片即可。
- 若使用者追問細節，再用 `memory.get` 讀明細。
- 回覆中應優先附上 `time_hint`、`kind`、`source_hint`，讓使用者知道這筆記憶的來源與時間。

### 13.6 是否需要多層處理流程
需要，而且必須固定為：

```text
Telegram raw capture -> normalized event -> memory write -> retrieval surface
```

這是為了避免：
- 所有 Telegram 對話都直接污染 durable memory。
- 沒有 provenance、沒有分類、沒有撤回能力。
- image / link / todo 只存在聊天上下文，而無法治理。

### 13.7 低 token 成本策略
- 裸 URL、todo、短 note 優先走 deterministic capture，不先丟模型摘要。
- 網頁只先存 ref 與使用者備註；fetch / summarize 改成按需啟用。
- Fairy 查詢時先回卡片，不回全文。
- image 先存 attachment ref / caption，不做高成本 vision pipeline。

### 13.8 如何避免 Telegram 內容污染整個記憶庫
- 只有高訊號輸入預設進 durable memory：`remember intent`、裸 link、todo、attachment、forwarded content。
- 一般閒聊不自動寫入 long-term memory。
- Telegram 來源預設 importance 較保守，除非被再次召回或明確 pin。
- `scope=telegram` 與 `source_channel=telegram` 讓其可被篩選、衰減與治理。

## 14. Security, Privacy, and Safety

- **Local-first 邊界**：canonical store、source manifest、attachments、logs 全部預設在本地專案資料夾中。
- **不得外送的內容**：原始 session transcript、Telegram 附件、未脫敏 secrets、個人敏感資訊預設不應送到外部 embedding / summarization 服務。
- **敏感資料處理**：normalize 階段應做常見 secret pattern mask，例如 token、key、cookie、password、private key header。
- **權限控管**：Fairy 至少維持單一授權 user；agent tools 僅在本機可用，不暴露成公開網路服務。
- **Provenance 與審計**：每筆記憶都保留來源、版本與同步批次，便於日後修復與刪除。
- **刪除 / 更正 / forget**：支援 soft delete、archive、redact、supersede；hard delete 前應保留備份窗口或 export。
- **Prompt injection / hostile web content**：任意 URL 視為不可信輸入；預設不抓整頁全文進 durable memory，不執行頁面腳本，只保留 ref 與有限 metadata。
- **Poisoned memory 風險**：來自 agent 的 hallucinated assistant output 不應自動升格為 durable fact；需要使用者明示、重複出現或高信心規則才升級。

## 15. Observability and Maintenance

### 15.1 Logging
- `sync_runs` 保存每次同步的狀態與統計。
- `.memory/logs/` 保存 parser error、repair、reindex、retention job 與 attachment 失敗紀錄。
- 對每個 failed source object 記錄 agent、path、parser_version、error class。

### 15.2 Metrics
至少追蹤：
- sync duration
- changed source objects count
- parse error count
- duplicate suppression rate
- memory items created / reinforced / archived / deleted
- search latency p50 / p95
- Fairy capture success rate
- average tokens returned by `search`

### 15.3 Debugability
- 提供 `memory status` 檢查 DB 狀態、索引數量、最近同步時間。
- 提供 `memory explain <query>` 顯示命中的 score breakdown 與 why matched。
- 提供 `memory trace <memory_id>` 查看 provenance 與 evidence chain。

### 15.4 Repair tools
- `memory doctor`：檢查 source manifest、FTS consistency、orphaned evidence、missing attachments。
- `memory reindex`：重建 FTS 與 retrieval views。
- `memory resync --source <agent>`：重跑指定 connector。
- `memory vacuum`：整理 DB。
- `memory export`：匯出 JSONL / Markdown 供人工檢查。

### 15.5 Migration strategy / Schema evolution
- 使用 `schema_migrations` 管理 DB 版本。
- migration 前自動做 DB backup。
- parser / distiller 版本更新時，不直接 destructively rewrite；先標記受影響來源待重跑。
- schema 演進原則：新增欄位優於破壞性改欄位，舊資料可透過 backfill 與重建慢慢遷移。

### 15.6 Test strategy
- **Parser fixture tests**：各 agent 的匿名化 session fixtures。
- **Ranking golden tests**：對同一批 query 驗證 Top-K 是否穩定。
- **Migration tests**：舊 DB -> 新 DB -> rollback / repair。
- **Fault-injection tests**：壞檔、截斷 JSONL、重複 replay、缺 attachment。
- **Fairy e2e tests**：text / link / todo / image ref 的 capture 與 query round-trip。

## 16. Delivery Plan

### MVP（6 週）

**範圍**
- TypeScript + Node.js core。
- SQLite canonical schema、FTS5、source manifest。
- Copilot / Gemini / Claude / Codex connectors。
- `search/get/write/capture_link/capture_todo/forget/sync` MCP tools。
- Fairy capture router：支援 text / link / todo / image attachment refs。
- dedup、provenance、retention、doctor / reindex / export、基本 observability。

**交付價值**
- 第一次真正讓多 Agent 與 Fairy 共用同一份持久化記憶。
- 每次啟動自動同步 session 記錄，且能避免重複 ingest。
- 查詢結果可控、可解釋、低 token。

**技術風險**
- 各 agent session 格式可能持續變動。
- Fairy 改成 capture-first 後，需要調整現有 bot 路由與對話流程。
- SQLite write lock 與多個 agent 同時啟動時需要 sync lock 保護。

**依賴**
- Node.js 22 LTS。
- SQLite / FTS5 可用。
- 本機可讀取各來源 root。
- Fairy bot 可修改為呼叫 shared core。

**為什麼這樣切分**
- 這是最小但完整的一版：共享 canonical store、session ingestion、Fairy capture、search/get、retention、repair 都有了；沒有向量也能創造明顯價值。

**建議週次切分**
- Week 1：schema、manifest、sync skeleton。
- Week 2：Copilot / Claude connectors。
- Week 3：Gemini / Codex connectors、normalized events、dedup。
- Week 4：FTS retrieval、MCP tools、score explain。
- Week 5：Fairy capture router、text / link / todo / image ref。
- Week 6：retention、doctor / reindex / export、測試與 hardening。

### Phase 2

**範圍**
- optional `sqlite-vec`。
- fuzzy rerank 與更完整的 query explain。
- optional daemon / shared cache / background watcher。
- richer link fetch metadata 與 image OCR / vision enrichment。
- retrieval feedback 與多一點 ranking tuning。

**交付價值**
- 提升 paraphrase 查詢與模糊召回。
- 降低多 client 同時使用時的重複啟動成本。
- 讓 Fairy 的 rich media capture 更完整。

**技術風險**
- 向量與 watcher 會增加部署與故障面。
- richer media pipeline 容易拉高 token 與外部依賴。

**依賴**
- MVP 已有穩定 schema 與 metrics。
- 真實查詢數據顯示 lexical baseline 的不足點。

**為什麼這樣切分**
- 先證明共享記憶真的有價值，再投資在召回品質與體驗升級，不浪費在先進但可能用不到的能力。

### Long-term

**範圍**
- 多裝置同步 / 備份。
- encryption at rest。
- 多使用者 / 多工作區 policy。
- 更完整的 knowledge graph / entities / relationship views。
- 更成熟的 archival governance 與 manual curation tools。

**交付價值**
- 讓系統從單機可用走向長期個人 knowledge infrastructure。

**技術風險**
- 會引入授權、衝突解決、隱私與同步一致性問題。

**依賴**
- 先有單機穩定、schema 穩定、使用模式穩定。

**為什麼這樣切分**
- 這些需求價值很大，但並不影響第一版能否成功替代 Heptabase / Saved Messages 的核心體驗。

## 17. Risks and Trade-offs

- **簡單實作 vs 強檢索能力**：先選 lexical / FTS5 代表語義召回不會在第一天最強，但能最快得到可解釋、可修復、低風險的系統。
- **本地儲存 vs 多裝置同步**：先 local-first 意味著不同機器間不自動同步，但換來更好的隱私、可 debug 性與更低複雜度。
- **MCP 標準化 vs Fairy 直連 core**：對多 agent 必須 MCP-first；對 Fairy 直連 core 更省事。這是刻意的雙層介面，而不是不一致。
- **原始資料保留 vs token 成本**：保留 raw layer 有助 repair，但 retrieval surface 必須只用 distilled layer，否則 token 爆炸。
- **自動摘要 / 自動分類 vs 記憶污染**：自動化越多，越可能把 hallucination 或低價值內容升格成 durable memory，因此 MVP 要偏 deterministic。
- **startup sync 新鮮度 vs 啟動時間**：每次啟動做 incremental sync 會帶來固定成本，但能保證記憶庫不落後；用 manifest / cursor 可把成本壓到可接受範圍。
- **deterministic dedup vs 漏掉語義近重複**：MVP 只自動合併高信心重複，會保守一些，但可以避免誤合併造成長期污染。
- **Telegram 易捕捉 vs 污染風險**：Fairy capture-first 很方便，但必須對一般聊天設防，否則整個記憶庫會被日常對話淹沒。

## 18. Metrics for Success

| 指標 | 目標 | 量測方式 |
| --- | --- | --- |
| Retrieval usefulness (Top-5) | > 70% 的測試 query 在 Top-5 內找到人工認可答案 | golden queries + 人工標記 |
| Token cost per query | 預設 `search` 回傳 < 600 tokens | 回傳 payload 統計 |
| Sync correctness | replay 同一批來源後不新增重複記憶 | duplicate rate / idempotency tests |
| Duplicate suppression rate | > 95% 的 replay duplicates 被正確抑制 | sync metrics |
| Stale memory rate | 預設搜尋結果中 archived / 無價值舊記憶 < 10% | sampling + evaluation |
| Average lookup latency | `search p95 < 250ms` | 本地性能測試 |
| Incremental startup sync latency | `< 200` 變更來源物件下 `p95 < 10s` | sync benchmark |
| Fairy capture success rate | text / link / todo > 90%，image refs > 85% | e2e tests |
| Repair success rate | `doctor + reindex` 可修復大多數索引不一致問題 | failure injection tests |
| User subjective satisfaction | 使用者認為能明顯取代 Heptabase / Saved Messages 的日常記錄 | 實際使用回饋 |

## 19. Open Questions / Assumptions
- 假設此系統的第一版主要服務 **單一使用者、單一機器**。
- 假設 Fairy 與 memory core 可部署在同一台機器，因而可以直接共享 library 與 DB。
- 假設不同 agent 的 session 格式會變動，因此 parser registry 與 manifest 必須可升級。
- 尚待決定是否在 MVP 納入 `memory export to Markdown` 的人工 curated 工作流；目前建議作為輔助匯出，不作 canonical source。
- 尚待決定 image attachment 是否一律下載到本地，或先只保存 Telegram `file_id` 與 metadata。
- 尚待決定是否允許對特定 domain 做自動網頁 metadata fetch；MVP 建議預設關閉全文抓取，只取 ref 與 preview。
- 尚待決定是否需要在 MVP 就支援加密 at rest；目前建議放到 Phase 2 / Long-term。

## 20. Final Recommendation
- **最推薦的技術棧**：`TypeScript + Node.js 22 LTS + SQLite + FTS5 + MCP tools`。
- **最推薦的記憶模型**：`raw source records -> normalized events -> distilled memory items -> retrieval views / metadata`。
- **最推薦的 storage / index**：專案內 `.memory/memory.db` 作 canonical store；FTS5 作 MVP 搜尋；`sqlite-vec` 僅作後續選配。
- **最推薦的整合方式**：多 Agent 一律 `MCP-first`；`AGENTS.md` / `GEMINI.md` / `CLAUDE.md` / custom instructions 只做薄提示；Fairy 直接吃 shared core library。
- **最推薦的 MVP 範圍**：四個 session 來源的 incremental ingest、shared canonical store、search/get/write/capture_link/capture_todo/forget/sync、Fairy text / link / todo / image ref、staged forgetting、repair / reindex / export。
- **下一步應怎麼開始做**：
  1. 先建立 `.memory/memory.db` schema、manifest 與 sync lock。
  2. 實作 Copilot / Claude / Gemini / Codex connectors 與 normalized event schema。
  3. 建立 distilled memory pipeline 與 FTS5 retrieval。
  4. 暴露 MCP tools，讓 CLI agents 先能 search / get / write。
  5. 改 Fairy 的 Telegram router，讓 text / link / todo / image ref 走 shared core。
  6. 補齊 doctor / reindex / export / retention 與 e2e tests。

結論很明確：**MVP 應採 TypeScript + Node.js、project-local SQLite + FTS5、MCP-first、Fairy capture-first、lexical baseline、staged forgetting。** 這是目前最能兼顧可落地性、跨 Agent 共用、token 成本、維護性與 6 週交付機率的方案。
