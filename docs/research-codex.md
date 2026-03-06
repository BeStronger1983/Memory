# 跨 Agent / 跨 Session 記憶系統最佳方案

更新日期：2026-03-06

## 結論

我認為這個專案最好的做法是：

1. 用 `TypeScript + Node.js` 實作核心服務。
2. 用專案內的 `SQLite` 當記憶庫的 canonical store。
3. 對外以 `MCP tools` 當主要介面；`skill` / `AGENTS.md` / `GEMINI.md` / custom instructions 只當薄提示層。
4. 用「`session 匯入 -> 事件正規化 -> 記憶提煉 -> 混合檢索`」四段式架構，而不是把所有對話全文直接塞進向量庫。
5. 排序採用 `BM25 + fuzzy + optional embeddings + importance + recency + MMR`。
6. 遺忘採用 `先降權、再封存、最後刪除`，而不是立即硬刪。
7. `Fairy` 要被視為第一級 client：外部 Agent 走 `MCP`，Fairy 本體走同一套 core API / service，把 Telegram 的連結、圖片、文字、待辦寫進記憶庫。

如果只保留一句話：`做一個 project-local 的 SQLite 記憶核心，對外用 MCP tools 供各 Agent 共用，對內提供同一套 TypeScript API 給 Fairy 寫入 Telegram capture。`

## 為什麼是這個方案

### 1. MCP 比 skill 更適合當主介面

- `MCP` 是目前唯一真的跨產品、跨 vendor 的整合層。
- Claude Code 官方支援連接 MCP server，也支援 custom slash commands 與 subagents，但這些後兩者是 Anthropic 專屬能力。
- Gemini CLI 官方 README 明確列出 built-in MCP support、custom commands、extensions、`GEMINI.md` context files。
- Codex 官方文件支援在設定中加入 MCP server；Codex 也有 `AGENTS.md` / skills 類型能力，但那是 OpenAI 專屬。
- GitHub Copilot coding agent 官方文件支援 custom MCP servers，但目前明講 `only supports tools, not resources or prompts`。

所以：

- `MCP` 應該是主介面。
- `tools` 應該是 MCP 的最低共同分母。
- `resources` / `prompts` 可以加，但不能依賴它們做正確性。
- `skill` 應該只做很短的行為提示，例如「問到過往偏好、決策、工作紀錄前，先呼叫 memory_search」。

### 2. 不適合把 skill 當真正記憶庫

- skill / custom instructions / `AGENTS.md` / `GEMINI.md` 會進 prompt，天然吃 token。
- 它們跨產品可攜性差，會變成五套 integration。
- 它們適合放規則，不適合放大量、可衰減、可刪除、可排序的記憶資料。

### 3. 不適合只抄 OpenClaw 的 Markdown-only 做法

`reference/openclaw` 很值得借的地方：

- `memory_search` / `memory_get` 的工具模型。
- 長期記憶與每日記憶分層。
- Hybrid search、Temporal decay、MMR。
- 背景同步與 session memory flush 的概念。

但這個專案和 OpenClaw 有一個本質差異：

- OpenClaw 主要是「agent 自己在 workspace 裡寫記憶」。
- 這個專案主要是「從多個外部 Agent 的 session store 匯入、萃取、合併、忘記」。

因此這裡不應該讓 Markdown 當唯一 source of truth。最佳做法是：

- `SQLite` 當 canonical store。
- Markdown 當人工 curated memory 與 export。

### 4. Fairy 是主要輸入口，不只是另一個 Agent

新版需求已經明確把 Fairy 定位成主要入口：

- 你會透過 Telegram 跟 Fairy 溝通。
- 你會丟給她 Facebook、GitHub、`x.com`、任意網頁連結。
- 你也可能傳圖片、文字、待辦事項。
- 你希望用 Fairy 取代 Heptabase 或 Telegram Saved Messages 的記錄習慣。

這代表系統不能只做「被動讀 session logs」；還必須做「主動 capture」。

另外，`reference/Fairy/src/telegram/bot.ts` 目前只把 `ctx.message.text` 送進 AI session，表示 Fairy 現況仍偏向文字對話入口。若要讓 Fairy 真正成為這個記憶系統的入口，研究方案必須把 `Telegram capture pipeline` 一起納入。

## 語言選型

### 最佳選擇：TypeScript

我會選 `TypeScript + Node.js`，理由如下：

- 目標 Agent 生態都已經高度 CLI / Node 化，安裝與分發 `npm` 套件最自然。
- GitHub Copilot CLI SDK 本地封裝直接可見 `@modelcontextprotocol/sdk` 依賴，代表 JS/TS 對接非常直接。
- Gemini CLI 的 extensions / commands 生態本來就偏 Node。
- Codex CLI 與 Claude Code 雖然不綁 Node，但連接一個本地 stdio MCP server 完全沒問題。
- 這個專案的主要工作是 `JSON/JSONL/SQLite` 解析、檔案監看、MCP server、排序與索引，不是重度機器學習訓練。

### 不選 Python 的原因

- Python 的 NLP / embedding 生態最好，但這個案子的核心不是模型研發，而是「跨 Agent integration + local service + parser + indexing」。
- Python 的 venv、依賴、分發、不同 agent 啟動命令管理，實務上比 `npx` / `node` 更麻煩。
- 如果未來真的需要本地 reranker 或特殊抽取器，可以把 Python 當 sidecar，而不是把整個核心都押在 Python。

### 不選 Go / Rust 當第一選擇的原因

- Go / Rust 做 daemon 很好，但對目前這種以 MCP、Node-based CLI、生態整合優先的專案，會增加安裝與開發摩擦。
- 它們適合第二階段在性能或單一靜態 binary 需求很強時再重寫，不適合第一版。

## 最佳架構

### 核心原則

- 不直接把完整 transcript 當 long-term memory。
- 先做正規化，再做提煉，再做索引。
- 記憶要有 provenance、importance、freshness、scope、retention。
- 檢索必須 on-demand，不能每次都把整份記憶注入 prompt。

### 資料流

```text
各家 session store
-> source adapters
-> normalized events
-> memory distillation
-> SQLite memory store
-> hybrid retrieval
-> MCP tools
-> 各 Agent

Telegram / Fairy capture
-> capture adapters
-> normalized events
-> memory distillation
-> SQLite memory store
```

### 建議專案目錄

```text
memory/
  memory.db
  curated/
    MEMORY.md
    preferences.md
    projects.md
  artifacts/
    telegram/
  raw/
    codex/
    copilot/
    gemini/
    claude/
    fairy/
  exports/
    daily/
src/
  adapters/
  capture/
  distill/
  fairy/
  retrieval/
  mcp/
  cli/
  db/
config/
  sources.toml
```

### 為什麼 `memory.db` 要放在專案裡

- 符合需求：記憶庫存在這個專案資料夾。
- 容易備份、版本化設定、移機。
- 不綁單一 Agent 家目錄。

## Source Adapters

### 本機觀察到的來源格式

2026-03-06 在這台機器上，我實際觀察到：

- Codex CLI：`~/.codex/sessions/**/*.jsonl`
- GitHub Copilot CLI / SDK：`~/.copilot/session-store.db` 與 `~/.copilot/session-state/*/events.jsonl`
- Gemini CLI：`~/.gemini/tmp/*/chats/session-*.json`
- Claude Code：`~/.claude/projects/*/*.jsonl` 與 `~/.claude/history.jsonl`
- Fairy / Telegram：應作為主動 capture 來源，而不是被動 session transcript 來源

所以最佳設計不是硬編碼路徑，而是：

- 每個 provider 都做成可配置 source。
- 預設值可以帶常見路徑。
- 實際生效路徑以 `config/sources.toml` 為準。

### Adapter 設計

每個 adapter 都要輸出統一事件模型：

```ts
type NormalizedEvent = {
  provider: "codex" | "copilot" | "gemini" | "claude" | "fairy";
  sessionId: string;
  eventId: string;
  timestamp: string;
  role: "user" | "assistant" | "system" | "tool";
  text: string;
  cwd?: string;
  project?: string;
  model?: string;
  refs?: string[];
  files?: string[];
  rawPath: string;
};
```

## Fairy / Telegram 整合

### 核心決策

`Fairy` 不應再維護一套獨立真相的 memory store；最好的做法是：

- 把這個新記憶系統做成 `memory core`
- 對 Fairy 暴露 in-process TypeScript API
- 對其他 Agent 暴露 MCP tools
- 兩邊共用同一個 `memory.db`

### 為什麼 Fairy 不該只走 MCP

- Fairy 本身就是 Node.js 應用，而且在同一台機器上。
- Fairy 要處理 Telegram 訊息、附件、檔案下載、URL metadata，這些都比一般 LLM agent 更接近 application layer。
- 讓 Fairy 直接呼叫 core API，可以少一次 stdio / MCP hop，也比較容易處理圖片與檔案。

所以最佳做法是：

- `外部 Agent`：走 MCP
- `Fairy`：走同一套 core library / local service

### Fairy 需要支援的 capture 類型

- `captureText(text, note?)`
- `captureUrl(url, note?)`
- `captureImage(filePathOrTelegramFileId, caption?)`
- `captureTodo(text, note?, due?)`

### 各類 capture 的建議資料模型

- `URL`：原始 URL、canonical URL、title、site、摘錄、使用者備註、來源 Telegram message id
- `Image`：Telegram file id、下載後的 local path、caption、OCR/vision 摘要、來源 Telegram message id
- `Todo`：內容、狀態、建立時間、完成時間、來源 Telegram message id、相關 URL / image refs
- `Text`：純文字內容、分類、使用者備註、來源 Telegram message id

### Fairy 端的具體改法

`reference/Fairy/src/telegram/bot.ts` 目前只讀 `ctx.message.text`，所以第一版至少要補：

- URL entity / 純文字 URL 解析
- photo / document / caption 解析
- Telegram message metadata 保存
- 將 capture 寫入 shared memory core，而不是只丟進 Copilot session

### 這樣才能真正取代 Heptabase / Saved Messages

如果 Fairy 只把訊息丟給 LLM 對話，卻沒有結構化 capture：

- link 很容易只留在 transcript 裡
- image 很可能根本沒被記下來
- todo 只能留在聊天紀錄裡，無法治理

所以 Fairy 必須是「capture-first」，不是「chat-first 然後希望模型自己記住」。

### 匯入策略

- 啟動時先做 incremental sync。
- 用 `source_cursors` 表記錄每個來源的 watermark。
- JSONL 用 `path + size + mtime + last_offset`。
- SQLite 型來源用 `updated_at` 或 rowid watermark。
- 所有 upsert key 都用 `(provider, session_id, event_id)`，保證重跑 idempotent。

## 記憶不是 transcript：要先提煉

### 記憶分層

我建議分三層：

1. `raw events`
2. `memory candidates`
3. `memory items`

只有第 3 層才是真正會被檢索與召回的長期記憶。

### 記憶類型

- `fact`
- `preference`
- `decision`
- `procedure`
- `project`
- `todo`
- `resolution`
- `bookmark`
- `attachment`

### 提煉方式

先規則、後模型：

- 第一層用 deterministic heuristics 抽取高訊號內容。
- 第二層才用便宜模型做壓縮或分類，而且只在必要時跑。

應該優先捕捉：

- 明確偏好：`我喜歡`、`我習慣`、`請以後都`
- 長期事實：路徑、repo、主機、服務、工具鏈
- 決策：`決定改用`、`最後採用`
- 解法：某錯誤如何修好
- TODO / next steps
- Facebook / GitHub / `x.com` / 一般網頁連結
- 來自 Telegram 的圖片與 caption
- 明確記憶指令：`remember this`、`記住`

不應該直接寫入 long-term memory 的東西：

- 大段 log
- 一次性的暫時錯誤輸出
- 過長 code block
- 明顯的 chain-of-thought
- 機密資訊

## 儲存層設計

### Canonical store：SQLite

我建議至少有這幾張表：

- `sources`
- `source_cursors`
- `sessions`
- `events`
- `memory_items`
- `memory_links`
- `embeddings`
- `retrieval_log`
- `retention_queue`

`memory_items` 的核心欄位應該包含：

- `id`
- `kind`
- `title`
- `summary`
- `canonical_text`
- `provider`
- `scope`
- `importance`
- `confidence`
- `artifact_type`
- `artifact_path`
- `source_message_id`
- `manual_pin`
- `reinforcement_count`
- `first_seen_at`
- `last_seen_at`
- `last_recalled_at`
- `expires_at`
- `archived_at`

### 為什麼不是單純 Markdown

- SQLite 比較適合 dedup、排序、衰減、封存、來源追蹤。
- 但 Markdown 仍然很重要，因為人可以直接編輯。

所以最佳平衡是：

- `SQLite` 保存系統真相。
- `memory/curated/*.md` 保存人工 curated 記憶。
- curated Markdown 也一起被索引。

## 檢索層設計

### 最佳做法：Hybrid retrieval

檢索分四段：

1. `FTS5 BM25`
2. `fuzzy rerank`
3. `optional vector search`
4. `importance / recency / MMR post-processing`

### 為什麼這樣排

- `FTS5 BM25` 對精確 token、檔名、symbol、路徑、錯誤字串最好。
- `fuzzy` 對 typo、近似字串、模糊片段有價值。
- `vector` 對語義相似最好，但不是每台機器都該強制安裝 embeddings。
- `importance` 與 `recency` 才能讓「重要、最新」排前面。
- `MMR` 可以避免同一件事的近重複結果塞滿 top-k。

### 推薦分數公式

```text
base_score =
  0.35 * bm25 +
  0.10 * fuzzy +
  0.30 * vector +
  0.15 * importance +
  0.10 * reinforcement

freshness_multiplier =
  pinned ? 1.0 : exp(-ln(2) * age_days / half_life_days)

final_score = base_score * freshness_multiplier
```

建議預設值：

- `half_life_days = 30` for daily / operational memory
- `half_life_days = 90` for decision / preference
- curated memory `no_decay`

### Fuzzy search 的建議做法

不要把 fuzzy search 做成主索引，應該只拿來 rerank 候選集：

- 先用 FTS5 找前 `N=50`
- 再對這批結果跑 trigram / token similarity / Fuse-style fuzzy
- 最後合併分數

這樣比全文都跑 fuzzy 更穩也更快。

### Vector search 的建議做法

第一版不要強依賴向量資料庫，建議：

- 先把 embedding 當 optional feature
- 先存在 SQLite
- 量小時在程序內算 cosine
- 有需要再開 `sqlite-vec`

這樣 deployment 比較穩。

## 遺忘策略

### 原則

- 重要且常被提到的記憶要越來越穩固。
- 舊且不重要、從未被再次命中的記憶要先降權，再退出主索引。

### 我建議的生命周期

1. `active`
2. `cooling`
3. `archived`
4. `deleted`

### 規則

- `manual_pin = true` 永不自動刪除。
- `kind in (preference, decision, project)` 預設長半衰期或不衰減。
- `importance < 0.35` 且 `reinforcement_count = 1` 且 `age_days > 60`：進 `cooling`
- `cooling` 後 `age_days > 120` 且近 90 天未被命中：進 `archived`
- `archived` 後再過 60 天仍未被命中：刪除

### 不要刪掉的東西

- 明確偏好
- 工作方式
- 已確認的長期環境事實
- 使用者手動寫入或 pin 的記憶

## Token 成本最省的做法

### 原則

- 記憶不要 auto-inject 全文。
- 先查，再取，再回。
- 回傳 snippet，不回全文。

### 具體做法

- `memory_search` 預設只回前 3 到 5 筆。
- 每筆只回 1 到 3 行摘要，外加 `source`、`time`、`why_matched`。
- 只有在 Agent 明確需要時才用 `memory_get` 拉完整內容。
- 不把整個 `MEMORY.md`、`preferences.md`、歷史 session 一次塞進 prompt。
- skill / instruction 文件控制在很短的 token 預算內。

### 這比 vendor memory 更可控

例如 GitHub Copilot Memory 官方文件寫明：

- 記憶是 repo-specific。
- 記憶在 28 天不活躍後會自動刪除。

這可以當 Copilot 自己的輔助功能，但不能取代你要的跨 Agent、跨 vendor 記憶庫。

## MCP 介面

### 最佳 baseline：只依賴 tools

建議先實作這幾個：

```text
memory_search(query, limit?, kinds?, scope?)
memory_get(id)
memory_put(text, kind?, importance?, scope?)
memory_capture_url(url, note?)
memory_capture_todo(text, note?, due?)
memory_pin(id)
memory_forget(id)
memory_sync(provider?)
```

### 為什麼這組工具夠用

- `memory_search` 解決召回。
- `memory_get` 解決低 token 的二段式讀取。
- `memory_put` 讓各 Agent 主動寫記憶。
- `memory_capture_url` 與 `memory_capture_todo` 讓 Fairy / Telegram 場景可結構化記錄。
- `memory_pin` / `memory_forget` 讓記憶可治理。
- `memory_sync` 讓 agent 可在必要時要求重新匯入。

### Skill / instructions 應該只做什麼

每個 Agent 只放極短提示：

```text
When the user asks about prior work, preferences, decisions, hosts, paths, or ongoing tasks:
1. Call memory_search first.
2. If a result looks relevant, call memory_get only for the needed item.
3. If the user says "remember this", call memory_put.
```

這樣 token 最省，也最可攜。

## 啟動與執行模型

### 最佳實務

服務本體做成兩種模式：

1. `daemon`
2. `mcp-stdio`

建議日常用法：

- 啟動一個本地 daemon 管理 `memory.db`、watchers、index、sync。
- 各 Agent 連到同一個 daemon。
- `mcp-stdio` 只是輕量 bridge；如果 daemon 不存在就自動拉起。

### 為什麼要 daemon

- 避免多個 Agent 同時啟動時重複掃 home 目錄。
- 避免多個 stdio server 競爭 SQLite write lock。
- embedding cache、retrieval cache、watchers 都能共享。

## 建議實作順序

### Phase 1

- TypeScript CLI + MCP server 骨架
- SQLite schema
- `codex` / `copilot` / `gemini` / `claude` adapters
- Fairy shared core API
- incremental sync
- `memory_search` / `memory_get`
- `memory_put` / `memory_capture_url`
- FTS5 + fuzzy

### Phase 2

- memory distillation
- Fairy Telegram parser
- `captureImage` / `captureTodo`
- curated Markdown import/export
- importance / recency ranking

### Phase 3

- optional embeddings
- `sqlite-vec`
- MMR
- retention / archive / delete

### Phase 4

- 各 Agent 的 installer / bootstrap
- Codex `AGENTS.md`
- Gemini `GEMINI.md` / extension
- Claude Code command wrapper
- Copilot custom instructions / agent skill

## 最後的明確建議

如果現在就要開做，我會這樣定：

- `語言`: TypeScript
- `canonical store`: 專案內 `SQLite`
- `human-readable memory`: `memory/curated/*.md`
- `integration`: MCP tools-first
- `Fairy integration`: same core, direct TypeScript API, Telegram capture-first
- `retrieval`: FTS5 + fuzzy + optional embeddings + recency + MMR
- `forgetting`: decay -> archive -> delete
- `sync`: startup incremental sync + background watch
- `skills`: only thin prompting layer, not storage

這是我認為在 2026-03-06 這個時間點，對你的需求最穩、最省 token、也最容易真的被五種 Agent 共用的方案。

## 研究來源

- OpenClaw memory concepts: `reference/openclaw/docs/concepts/memory.md`
- OpenClaw session-memory hook: `reference/openclaw/docs/automation/hooks.md`
- Model Context Protocol introduction: [https://modelcontextprotocol.io/introduction](https://modelcontextprotocol.io/introduction)
- Claude Code MCP: [https://docs.anthropic.com/en/docs/claude-code/mcp](https://docs.anthropic.com/en/docs/claude-code/mcp)
- Claude Code subagents: [https://docs.anthropic.com/en/docs/claude-code/sub-agents](https://docs.anthropic.com/en/docs/claude-code/sub-agents)
- Gemini CLI official repo / README: [https://github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
- OpenAI Docs MCP quickstart for Codex CLI: [https://platform.openai.com/docs/docs-mcp](https://platform.openai.com/docs/docs-mcp)
- OpenAI Codex product pages: [https://openai.com/index/introducing-codex/](https://openai.com/index/introducing-codex/) / [https://openai.com/codex/](https://openai.com/codex/)
- GitHub Copilot coding agent with MCP: [https://docs.github.com/copilot/how-tos/use-copilot-agents/coding-agent/extend-coding-agent-with-mcp](https://docs.github.com/copilot/how-tos/use-copilot-agents/coding-agent/extend-coding-agent-with-mcp)
- GitHub Copilot custom instructions: [https://docs.github.com/en/copilot/concepts/prompting/response-customization](https://docs.github.com/en/copilot/concepts/prompting/response-customization)
- GitHub Copilot Memory: [https://docs.github.com/copilot/concepts/agents/copilot-memory](https://docs.github.com/copilot/concepts/agents/copilot-memory)
- SQLite FTS5 / BM25: [https://www.sqlite.org/fts5.html](https://www.sqlite.org/fts5.html)
- sqlite-vec: [https://alexgarcia.xyz/sqlite-vec/](https://alexgarcia.xyz/sqlite-vec/)
- QMD: [https://github.com/tobi/qmd](https://github.com/tobi/qmd)
