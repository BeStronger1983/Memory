# 跨 Agent / 跨 Session 記憶系統：最終架構提案

> 撰寫：Claude Code (Opus 4.6) · 2026-03-06（更新：含 Fairy Telegram Bot 整合）
> 基於：OpenClaw 原始碼分析、Fairy 專案分析、線上深度研究、三份先前提案（copilot.md / gemini.md / codex.md）之綜合評估

---

## 0. 一句話結論

**做一個 project-local 的 TypeScript MCP daemon，以 SQLite + FTS5 為核心儲存，啟動時增量匯入五種 Agent 的 session 記錄，經提煉後存為結構化記憶，透過 hybrid retrieval（BM25 + fuzzy + optional vector）按重要度與新鮮度排序回傳，以三層漸進式揭露（progressive disclosure）省 token，遺忘採階段式降權而非硬刪。同時作為 Fairy（Telegram Bot）的記憶後端，讓使用者可透過 Telegram 隨時儲存連結、圖片、文字、待辦事項，取代 Heptabase 與 Telegram Saved Messages。**

---

## 1. 設計決策總覽

| 決策項目 | 選擇 | 關鍵理由 |
|---------|------|---------|
| 語言 | TypeScript (Node.js) | MCP SDK 生態最成熟；npm 分發最自然；五種 Agent 皆 CLI/Node 化 |
| 儲存 | SQLite + FTS5（v2 加 sqlite-vec） | 單檔、零依賴、離線可用；FTS5 BM25 精確匹配；v2 混合語義檢索 |
| 整合協定 | MCP tools-first | 唯一真正跨 vendor 的標準；2026 年已被所有主流 Agent 原生支援 |
| 記憶來源 | 增量同步 ~/.copilot, ~/.gemini, ~/.claude, ~/.codex + Fairy 寫入 | 啟動時掃描 Agent session；Fairy 透過 MCP 即時寫入 |
| Fairy 整合 | MCP client（Fairy 連線 Memory Daemon） | Fairy 負責 URL 擷取、圖片處理、文字/待辦儲存 |
| 檢索策略 | FTS5 BM25 + fuzzy rerank + optional vector + importance × recency | 精確匹配為底、語義增強為輔、重要新鮮優先 |
| 遺忘策略 | active → cooling → archived → deleted | 先降權再封存最後刪除，避免誤刪不可逆 |
| Token 節省 | 三層漸進揭露（L1 摘要 → L2 片段 → L3 完整） | 預設只回 3-5 筆摘要；Agent 按需展開 |
| Skill 角色 | 僅做薄提示層 | 每家 Agent 只放 3-5 行提示，不存資料 |

### Fairy 角色定位

使用者以往用 Heptabase 或 Telegram Saved Messages 記事，現在希望改用 Telegram 跟 Fairy 說，由 Fairy 存入本記憶系統。Fairy 的角色是：

- **記憶的入口**：使用者透過 Telegram 傳送文字、連結（Facebook / GitHub / x.com / 任何網頁）、圖片、待辦事項
- **記憶的消費者**：Fairy 回答問題前，先查記憶系統取得相關上下文
- **內容擷取器**：Fairy 負責抓取 URL 內容、處理圖片（OCR/描述），將提煉後的結果寫入記憶系統
- **不是記憶的儲存層**：Fairy 自身的 SQLite 記憶（`.fairy-memory.db`）僅作為本地快取，canonical store 是本系統的 `memory.db`

---

## 2. 為什麼是這些選擇

### 2.1 TypeScript 而非 Python / Go / Rust

深度研究的效能基準（3.9M 請求、50 並發）：

| 語言 | 平均延遲 | 記憶體 | 生態契合度 |
|------|---------|--------|-----------|
| Go | 0.86ms | 18 MB | MCP 生態小 |
| Node.js/TS | 10.7ms | 110 MB | MCP SDK 一級公民；npm 97M+ 月下載 |
| Python | 26.5ms | 98 MB | ML 最強但分發摩擦大 |
| Rust | <1ms | ~18 MB | 開發成本最高 |

**結論**：10ms 延遲對單人本地記憶服務完全足夠（人感知門檻 ~100ms）。TypeScript 在 MCP 生態、安裝便利性、開發速度上都是最佳平衡。若未來需要本地 reranker，可用 Python sidecar，不需要把核心押在 Python。

### 2.2 SQLite 而非 LanceDB / ChromaDB / Markdown

| 方案 | 模糊搜尋 | 精確匹配 | 安裝複雜度 | 可解釋性 |
|------|---------|---------|-----------|---------|
| SQLite + FTS5 | BM25 + spellfix1 | 極強 | 零（單檔） | 高（SQL 可查） |
| SQLite + FTS5 + sqlite-vec | 混合 BM25 + 向量 | 極強 | 低（一個 extension） | 高 |
| LanceDB | 向量語義 | 弱 | 中 | 低 |
| ChromaDB | 向量語義 | 弱 | 中（Python） | 低 |
| Markdown | grep/regex | 一般 | 零 | 高但不可排序 |

**結論**：SQLite + FTS5 是 v1 最穩方案。對程式符號、路徑、錯誤字串等精確 token 的召回，FTS5 BM25 遠強於純向量。v2 加 sqlite-vec 做混合檢索即可升級語義能力。

OpenClaw 實測也證實了這條路線：其核心用 SQLite + sqlite-vec 做混合 BM25 + 向量搜尋，同時支援退化到純關鍵字模式。

### 2.3 MCP 而非 Skill

2026 年各 Agent 的 MCP 支援現況：

| Agent | MCP 支援 | 設定方式 |
|-------|---------|---------|
| Claude Code | 原生 | `.mcp.json` 或 `~/.claude.json` |
| Gemini CLI | 原生 | `~/.gemini/settings.json` |
| Codex CLI | 原生 | `~/.codex/config.toml` |
| GitHub Copilot CLI | GA (2026-02) | `~/.copilot/mcp-config.json` |
| Copilot CLI SDK | 同上 | 同上 |
| Fairy (Telegram Bot) | 待實作（todolist 已規劃） | 透過 MCP client SDK 連線 Memory Daemon |

MCP 已捐贈給 Linux Foundation Agentic AI Foundation，Python/TS SDK 月下載量超過 97M。這不是實驗性協定，是已經成為事實標準的生產級協定。

Skill 的問題：每家 Agent 的 skill 格式不同（Claude Code 用 CLAUDE.md、Gemini 用 GEMINI.md、Codex 用 AGENTS.md），無法共用邏輯，且 skill 內容會進 prompt 天然吃 token。

**最佳策略**：MCP 做主介面承載所有邏輯；skill 只放 3-5 行行為提示（「查記憶前先呼叫 memory_search」），token 成本可忽略。

### 2.4 為什麼不直接用現成方案（Memorix / mcp-memory-service）

深度研究中發現兩個高品質開源方案：

| 專案 | 語言 | 優勢 | 不足 |
|------|------|------|------|
| **Memorix** | TS | 支援 9 種 Agent、漸進揭露、零依賴 | 無 SQLite 結構化儲存；無記憶提煉層 |
| **mcp-memory-service** | Python | SQLite-vec 混合搜尋、知識圖譜、Web UI | Python 分發摩擦大；未做 session 匯入 |

**結論**：這兩個專案可作為重要參考，但都不完全符合需求。本專案的獨特需求是「從五種 Agent 的 session store 匯入 → 提煉 → 合併 → 遺忘」，這是 OpenClaw 與現有方案都沒有解決的問題。值得借鑑的是：

- Memorix 的漸進揭露架構（~10x token 節省）
- mcp-memory-service 的 SQLite-vec 混合搜尋
- OpenClaw 的 temporal decay + MMR + lifecycle hooks

### 2.5 Fairy 整合策略

Fairy（`reference/Fairy`）是基於 GitHub Copilot CLI SDK 的 Telegram Bot，目前有自己的 SQLite 記憶系統（`.fairy-memory.db` + OpenAI embeddings）。分析其架構後，最佳整合方式：

**Fairy 作為 MCP Client 連線 Memory Daemon**

```text
使用者 (Telegram)
  ↓ 文字 / 連結 / 圖片 / 待辦
Fairy (Telegram Bot)
  ↓ 內容擷取 & 提煉
  ↓ MCP tools: memory_put / memory_search / memory_get
Memory Daemon (本系統)
  ↓
SQLite memory.db
```

**為什麼 Fairy 用 MCP Client 而非直接存 DB**：
- Fairy 的 todolist.md 已規劃 MCP 支援（MCP Server + MCP Client）
- 共用同一個 Daemon 可避免 SQLite write lock 衝突
- Fairy 的 CopilotSession 可註冊 MCP tools，讓 AI 自主決定何時查/存記憶
- Fairy 現有的 `.fairy-memory.db` 可保留作本地快取，但 canonical store 統一在 memory.db

**Fairy 需要新增的內容處理能力**：

| 輸入類型 | 處理方式 | 記憶 kind |
|---------|---------|----------|
| 純文字 | 直接存 | fact / preference / todo（依內容判斷） |
| URL（GitHub / Facebook / x.com / 任意網頁） | 抓取頁面 → 提煉標題 + 摘要 | bookmark |
| 圖片 | Vision API 描述 → 存描述文字 + 圖片路徑 | note |
| 待辦事項 | 解析待辦內容 | todo |

**Fairy 側需要的改動**（在 Fairy 專案中）：
1. `src/mcp/client.ts`：MCP client 連線 Memory Daemon
2. 在 `src/ai/session.ts` 的 tools 中註冊 `memory_search` / `memory_put` / `memory_get`
3. `src/telegram/bot.ts`：新增 photo handler（`bot.on('message:photo')`）
4. `src/content/url-extractor.ts`：URL 內容擷取（可用 `@mozilla/readability` + `linkedom`）

---

## 3. 系統架構

### 3.1 資料流

```text
各家 session store (~/.copilot, ~/.gemini, ~/.claude, ~/.codex)
  ↓ source adapters（可插拔 parser）
normalized events（統一事件格式）
  ↓ memory distillation（規則 + 可選 LLM）
memory items（結構化記憶）              ← Fairy 透過 MCP memory_put 寫入
  ↓ indexing
SQLite memory store（FTS5 + optional sqlite-vec）
  ↓ hybrid retrieval + ranking
MCP tools（memory_search / memory_get / memory_put / ...）
  ↓ progressive disclosure
各 Agent（Claude Code / Gemini CLI / Codex CLI / Copilot CLI / Fairy）
```

### 3.2 執行模型：Daemon + STDIO Bridge

```text
┌─────────────────────────────────────────────┐
│              Memory Daemon                   │
│  ┌─────────┐ ┌──────────┐ ┌──────────────┐ │
│  │ Sync    │ │ SQLite   │ │ Retrieval    │ │
│  │ Engine  │ │ Store    │ │ Engine       │ │
│  └─────────┘ └──────────┘ └──────────────┘ │
│  ┌─────────┐ ┌──────────┐ ┌──────────────┐ │
│  │ Watcher │ │ FTS5 Idx │ │ Retention GC │ │
│  └─────────┘ └──────────┘ └──────────────┘ │
│  HTTP / Unix Socket (localhost)             │
└──────────────┬──────────────────────────────┘
               │
  ┌────────────┼────────────┐
  │            │            │
  ▼            ▼            ▼
STDIO Bridge STDIO Bridge STDIO Bridge  HTTP/MCP
  │            │            │            │
  ▼            ▼            ▼            ▼
Claude Code  Gemini CLI  Codex CLI    Fairy (Telegram Bot)
                                        ↑
                                    使用者 via Telegram
                                   (文字/連結/圖片/待辦)
```

**為什麼要 Daemon**：
- 避免多個 Agent 同時啟動時重複掃描 home 目錄
- 避免多個 stdio server 競爭 SQLite write lock
- embedding cache、retrieval cache、file watchers 共享
- STDIO bridge 只做輕量轉送；若 daemon 不在就自動拉起

### 3.3 專案目錄結構

```text
Memory/                          # 本專案根目錄
├── src/
│   ├── adapters/                # 各 Agent session 解析器
│   │   ├── codex.ts
│   │   ├── copilot.ts
│   │   ├── gemini.ts
│   │   └── claude.ts
│   ├── distill/                 # 記憶提煉
│   │   ├── rules.ts             # 規則式抽取
│   │   └── llm.ts               # 可選 LLM 壓縮
│   ├── db/                      # SQLite schema & access
│   │   ├── schema.ts
│   │   └── store.ts
│   ├── retrieval/               # 混合檢索引擎
│   │   ├── fts.ts
│   │   ├── fuzzy.ts
│   │   ├── vector.ts            # v2
│   │   ├── ranking.ts
│   │   └── mmr.ts
│   ├── retention/               # 遺忘 / GC
│   │   └── lifecycle.ts
│   ├── sync/                    # 增量同步協調器
│   │   └── orchestrator.ts
│   ├── mcp/                     # MCP server + tools
│   │   ├── server.ts
│   │   └── tools.ts
│   ├── daemon/                  # daemon 管理
│   │   └── index.ts
│   └── cli/                     # CLI 入口
│       └── index.ts
├── memory/
│   ├── memory.db                # SQLite 記憶庫（canonical store）
│   └── curated/                 # 人工策展記憶（也會被索引）
│       ├── MEMORY.md
│       └── preferences.md
├── config/
│   └── sources.toml             # 來源路徑設定（可覆寫預設值）
├── package.json
├── tsconfig.json
└── docs/
```

---

## 4. 資料模型

### 4.1 Source Adapter 統一事件格式

```ts
type NormalizedEvent = {
  provider: "codex" | "copilot" | "gemini" | "claude" | "fairy";
  sessionId: string;
  eventId: string;        // provider + sessionId + turnIndex 的 hash
  timestamp: string;      // ISO 8601
  role: "user" | "assistant" | "system" | "tool";
  text: string;
  cwd?: string;
  project?: string;
  model?: string;
  files?: string[];
  rawPath: string;        // 原始檔案路徑，用於溯源
  url?: string;           // Fairy: 原始 URL（bookmark 類型）
  imageRef?: string;      // Fairy: 圖片檔案路徑
};
```

### 4.2 本機觀察到的 Session 格式

2026-03-06 實機觀察：

| Agent | 路徑 | 格式 |
|-------|------|------|
| Codex CLI | `~/.codex/sessions/**/*.jsonl` | JSONL |
| Copilot CLI / SDK | `~/.copilot/session-store.db` + `~/.copilot/session-state/*/events.jsonl` | SQLite + JSONL |
| Gemini CLI | `~/.gemini/tmp/*/chats/session-*.json` | JSON |
| Claude Code | `~/.claude/projects/*/*.jsonl` + `~/.claude/history.jsonl` | JSONL |
> 最佳做法：路徑不硬編碼，以 `config/sources.toml` 為準，預設帶常見路徑。

### 4.3 SQLite Schema

```sql
-- 來源追蹤（增量同步 cursor）
CREATE TABLE source_cursors (
  cursor_id   TEXT PRIMARY KEY,        -- sha1(provider + abs_path)
  provider    TEXT NOT NULL,
  abs_path    TEXT NOT NULL,
  file_mtime  INTEGER NOT NULL,
  file_size   INTEGER NOT NULL,
  file_hash   TEXT NOT NULL,           -- sha256
  last_offset INTEGER NOT NULL DEFAULT 0,  -- JSONL 行偏移
  synced_at   INTEGER NOT NULL
);

-- Session 紀錄
CREATE TABLE sessions (
  session_pk  TEXT PRIMARY KEY,
  provider    TEXT NOT NULL,
  external_id TEXT NOT NULL,
  started_at  INTEGER,
  ended_at    INTEGER,
  cwd         TEXT,
  project     TEXT,
  UNIQUE(provider, external_id)
);

-- 原始事件（中間層，retention 後可清除）
CREATE TABLE events (
  event_pk     TEXT PRIMARY KEY,
  session_pk   TEXT NOT NULL REFERENCES sessions(session_pk),
  turn_index   INTEGER NOT NULL,
  role         TEXT NOT NULL,
  content      TEXT NOT NULL,
  ts           INTEGER NOT NULL,
  token_est    INTEGER DEFAULT 0
);
CREATE INDEX idx_events_session ON events(session_pk, ts);

-- 核心記憶（長期儲存、被檢索的主體）
CREATE TABLE memory_items (
  id                  TEXT PRIMARY KEY,
  kind                TEXT NOT NULL,          -- fact|preference|decision|procedure|project|todo|resolution|bookmark|note
  title               TEXT NOT NULL,          -- 一行標題（L1 揭露用）
  summary             TEXT NOT NULL,          -- 1-3 句摘要（L2 揭露用）
  canonical_text      TEXT NOT NULL,          -- 完整內容（L3 揭露用）
  provider            TEXT NOT NULL,          -- 來源 Agent（含 fairy）
  scope               TEXT,                   -- 專案或全域
  source_url          TEXT,                   -- 原始 URL（bookmark 用）
  image_path          TEXT,                   -- 圖片路徑（note 用）
  importance          REAL NOT NULL DEFAULT 0.5,  -- 0.0~1.0
  confidence          REAL NOT NULL DEFAULT 0.7,
  manual_pin          INTEGER NOT NULL DEFAULT 0,
  reinforcement_count INTEGER NOT NULL DEFAULT 1,
  status              TEXT NOT NULL DEFAULT 'active',  -- active|cooling|archived|deleted
  first_seen_at       INTEGER NOT NULL,
  last_seen_at        INTEGER NOT NULL,
  last_recalled_at    INTEGER,
  expires_at          INTEGER,
  archived_at         INTEGER,
  deleted_at          INTEGER
);
CREATE INDEX idx_mi_status_importance ON memory_items(status, importance);
CREATE INDEX idx_mi_kind ON memory_items(kind);
CREATE INDEX idx_mi_last_recalled ON memory_items(last_recalled_at);

-- 全文索引（FTS5 BM25）
CREATE VIRTUAL TABLE memory_fts USING fts5(
  title, summary, canonical_text,
  content='memory_items',
  content_rowid='rowid',
  tokenize='unicode61 remove_diacritics 2'
);

-- 記憶關聯（可選，用於知識圖譜）
CREATE TABLE memory_links (
  from_id   TEXT NOT NULL REFERENCES memory_items(id),
  to_id     TEXT NOT NULL REFERENCES memory_items(id),
  relation  TEXT NOT NULL,  -- supersedes|related|contradicts|refines
  created_at INTEGER NOT NULL,
  PRIMARY KEY(from_id, to_id, relation)
);

-- 檢索回饋
CREATE TABLE retrieval_feedback (
  feedback_id TEXT PRIMARY KEY,
  memory_id   TEXT NOT NULL REFERENCES memory_items(id),
  signal      TEXT NOT NULL,  -- upvote|downvote|pin|forget
  actor       TEXT NOT NULL,  -- 哪個 Agent 給的回饋
  created_at  INTEGER NOT NULL
);

-- 同步執行紀錄
CREATE TABLE sync_runs (
  run_id      TEXT PRIMARY KEY,
  started_at  INTEGER NOT NULL,
  finished_at INTEGER,
  mode        TEXT NOT NULL,   -- startup|full|manual
  changed     INTEGER DEFAULT 0,
  upserted    INTEGER DEFAULT 0,
  pruned      INTEGER DEFAULT 0,
  status      TEXT NOT NULL,   -- success|failed|partial
  error       TEXT
);

-- v2：向量表（sqlite-vec）
-- CREATE VIRTUAL TABLE memory_vec USING vec0(
--   id TEXT PRIMARY KEY,
--   embedding FLOAT[384]    -- MiniLM-L6-v2 維度
-- );
```

---

## 5. 記憶提煉：不是 Transcript，是知識

### 5.1 為什麼要提煉

直接把完整對話當 long-term memory 會導致：
- 大量噪音（debug log、chain-of-thought、一次性錯誤）
- 檢索精準度低
- Token 浪費

OpenClaw 的經驗：它的 LanceDB extension 在 `agent_end` 時自動捕捉重要資訊，而不是存全文。

### 5.2 提煉策略：先規則、後模型

**第一層：Deterministic Heuristics（零 token 成本）**

```ts
const CAPTURE_PATTERNS = [
  // 明確偏好
  { pattern: /(?:我(?:喜歡|習慣|偏好)|always use|prefer|請以後都)/i, kind: "preference", boost: 0.9 },
  // 決策
  { pattern: /(?:決定|最後採用|switched to|chose|we'll go with)/i, kind: "decision", boost: 0.8 },
  // 長期事實
  { pattern: /(?:密碼|帳號|主機|domain|repo|service|port)/i, kind: "fact", boost: 0.7 },
  // 解法
  { pattern: /(?:fix(?:ed)?|解決|workaround|the issue was)/i, kind: "resolution", boost: 0.7 },
  // 明確記憶指令
  { pattern: /(?:remember|記住|don't forget|memo)/i, kind: "fact", boost: 0.95 },
  // TODO
  { pattern: /(?:TODO|待辦|next step|之後要)/i, kind: "todo", boost: 0.6 },
];

const SKIP_PATTERNS = [
  /^(?:npm|yarn|pnpm) (?:install|add|run)/,   // 套件安裝 log
  /^(?:error|warning|debug):/i,                 // 一次性錯誤輸出
  /```[\s\S]{2000,}```/,                        // 過長 code block
  /(?:api[_-]?key|token|secret|password)\s*[:=]\s*\S+/i,  // 機密資訊
];
```

**第二層：可選 LLM 壓縮（只在必要時）**

對超過 500 token 的高訊號段落，用便宜模型（如 Haiku）壓縮為 title + summary。這不是必須的——v1 可以先用規則萃取的第一句話當 summary。

### 5.3 記憶類型與預設半衰期

| kind | 說明 | 預設半衰期 | 例子 |
|------|------|-----------|------|
| preference | 使用者偏好 | 不衰減 | 「我偏好用 bun 而非 npm」 |
| decision | 架構/技術決策 | 90 天 | 「決定用 SQLite 而非 Postgres」 |
| fact | 長期事實 | 90 天 | 「prod server 在 192.168.1.100」 |
| procedure | 操作步驟 | 60 天 | 「部署流程：先跑 tests 再 push」 |
| project | 專案資訊 | 不衰減 | 「Memory 專案用 TypeScript」 |
| todo | 待辦事項 | 30 天 | 「之後要加上 embedding 支援」 |
| resolution | 問題解法 | 60 天 | 「build 失敗是因為 Node 版本」 |
| bookmark | 網頁書籤（URL + 摘要） | 90 天 | Fairy 收到 GitHub/x.com 連結 → 擷取摘要 |
| note | 隨手筆記（文字/圖片描述） | 60 天 | Fairy 收到圖片 → Vision 描述後存入 |

---

## 6. 檢索引擎

### 6.1 四段式 Hybrid Retrieval

```text
Query
  ↓
Stage 1: FTS5 BM25（取前 N=50 候選）
  ↓
Stage 2: Fuzzy Rerank（對候選集跑 trigram similarity）
  ↓
Stage 3: Optional Vector Search（sqlite-vec, v2）
  ↓
Stage 4: Composite Scoring + MMR Dedup
  ↓
Top-K Results
```

### 6.2 複合評分公式

**v1（無向量）：**

```
base_score =
  0.45 * bm25_normalized +
  0.10 * fuzzy_similarity +
  0.25 * importance +
  0.10 * reinforcement_normalized +
  0.10 * kind_boost

freshness =
  pinned ? 1.0 :
  exp(-ln(2) * age_days / half_life_days)

final_score = base_score * freshness
```

**v2（混合向量）：**

```
base_score =
  0.30 * bm25_normalized +
  0.05 * fuzzy_similarity +
  0.30 * vector_cosine +
  0.20 * importance +
  0.08 * reinforcement_normalized +
  0.07 * kind_boost

final_score = base_score * freshness
```

**各項定義：**

| 變數 | 定義 | 範圍 |
|------|------|------|
| bm25_normalized | `1 / (1 + abs(bm25_rank))` | 0~1 |
| fuzzy_similarity | trigram / token-level Dice coefficient | 0~1 |
| vector_cosine | cosine similarity (v2) | 0~1 |
| importance | memory_items.importance | 0~1 |
| reinforcement_normalized | `min(log(1 + reinforcement_count) / 5, 1.0)` | 0~1 |
| kind_boost | preference/decision = 0.15, fact/project = 0.10, 其餘 = 0.0 | 0~0.15 |
| freshness | 指數衰減，半衰期依 kind 而異 | 0~1 |

**預設參數：**
- `min_score = 0.30`
- `top_k = 5`（預設回傳 5 筆）
- 若結果不足 2 筆，降低 `min_score` 至 0.15 做 fuzzy fallback
- MMR `lambda = 0.75`（v2）

### 6.3 Fuzzy Search 的正確做法

不要用 fuzzy 做主索引（全文 fuzzy 太慢且噪音大）。正確做法：

1. FTS5 先召回前 50 候選
2. 對候選集的 title + summary 跑 trigram similarity
3. 合併分數

推薦套件：`fuse.js`（輕量、純 JS）或 `uFuzzy`（更快、更精準）。

### 6.4 Vector Search（v2）

- 先把 embedding 當 optional feature
- 本地 embedding：ONNX Runtime + MiniLM-L6-v2（~25MB，384 維，零雲端依賴）
- 存在 SQLite（sqlite-vec extension）
- 若無 embedding model 可用，gracefully 退化到 keyword-only

---

## 7. 遺忘策略

### 7.1 記憶生命周期

```text
active → cooling → archived → deleted
  ↑         │          │
  └─────────┘          │（被再次命中時回到 active）
  （被再次命中）
```

### 7.2 轉換規則

| 條件 | 動作 |
|------|------|
| `manual_pin = 1` | 永不自動降級 |
| `kind in (preference, project, bookmark)` | 不衰減或長半衰期（bookmark 90 天），永遠 active |
| `importance < 0.35` 且 `reinforcement_count = 1` 且 `age > 60 天` | active → cooling |
| `status = cooling` 且 `90 天未被命中` 且 `age > 120 天` | cooling → archived |
| `status = archived` 且 `60 天未被命中` | archived → deleted |
| 任何狀態被 `memory_search` 命中 | 回到 active，`reinforcement_count += 1`，`last_recalled_at = now` |

### 7.3 容量控制

- `soft_cap = 500 MB`：觸發 retention 清理
- `hard_cap = 1 GB`：強制清理
- 清理優先序（forget_score DESC）：`forget_score = 0.6 * (1 - importance) + 0.4 * min(age_days / 180, 1.0) - 0.2 * min(reinforcement_count / 10, 1.0)`
- 原始 events 表保留 90 天，之後僅保留已提煉的 memory_items
- 執行時機：啟動時 + 每日一次

---

## 8. MCP 介面設計

### 8.1 Tools（最低共同分母，所有 Agent 都支援）

```ts
// 搜尋記憶（三層漸進揭露的入口）
memory_search(params: {
  query: string;
  limit?: number;       // 預設 5
  kinds?: string[];      // 過濾記憶類型
  scope?: string;        // 過濾專案
  min_score?: number;    // 預設 0.30
}) => {
  results: Array<{
    id: string;
    kind: string;
    title: string;       // L1：一行標題
    summary: string;     // L2：1-3 句摘要
    score: number;
    provider: string;
    age: string;         // "2d ago", "3mo ago"
    why_matched: string; // 命中原因（keyword/semantic/fuzzy）
  }>;
  total_found: number;
}

// 取得完整記憶（L3 揭露）
memory_get(params: {
  id: string;
}) => {
  id: string;
  kind: string;
  title: string;
  summary: string;
  canonical_text: string;  // 完整內容
  provider: string;
  first_seen_at: string;
  last_seen_at: string;
  importance: number;
  reinforcement_count: number;
}

// 寫入記憶
memory_put(params: {
  text: string;
  kind?: string;         // 預設 "fact"
  importance?: number;   // 預設 0.5
  scope?: string;
  title?: string;        // 不提供則自動取第一句
  source_url?: string;   // 原始 URL（bookmark 用）
  image_path?: string;   // 圖片路徑（note 用）
}) => { id: string; }

// 標記記憶
memory_pin(params: { id: string; }) => { ok: boolean; }

// 遺忘記憶
memory_forget(params: { id: string; }) => { ok: boolean; }

// 觸發同步
memory_sync(params: {
  provider?: string;     // 不指定則全部
  mode?: "incremental" | "full";  // 預設 incremental
}) => {
  changed_files: number;
  upserted: number;
  duration_ms: number;
}

// 回饋
memory_feedback(params: {
  id: string;
  signal: "upvote" | "downvote";
}) => { ok: boolean; }
```

### 8.2 各 Agent 的 MCP 設定

**Claude Code** (`.mcp.json`)
```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["@memory-hub/mcp-bridge", "--daemon-url", "http://localhost:19823"]
    }
  }
}
```

**Gemini CLI** (`~/.gemini/settings.json`)
```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["@memory-hub/mcp-bridge", "--daemon-url", "http://localhost:19823"]
    }
  }
}
```

**Codex CLI** (`~/.codex/config.toml`)
```toml
[mcp]
memory = { command = "npx", args = ["@memory-hub/mcp-bridge", "--daemon-url", "http://localhost:19823"] }
```

**GitHub Copilot CLI** (`~/.copilot/mcp-config.json`)
```json
{
  "servers": {
    "memory": {
      "command": "npx",
      "args": ["@memory-hub/mcp-bridge", "--daemon-url", "http://localhost:19823"]
    }
  }
}
```

**Fairy (Telegram Bot)**

Fairy 以 MCP Client 身份連線 Memory Daemon。在 Fairy 專案中需要：

1. 安裝 `@modelcontextprotocol/sdk`
2. 在 `src/mcp/client.ts` 建立 MCP client 連線 `http://localhost:19823`
3. 在 `src/ai/session.ts` 的 tools 陣列中註冊 `memory_search` / `memory_put` / `memory_get`
4. Fairy 的 AI 即可自主決定何時查/存記憶

Fairy 的典型使用流程：
```text
使用者: "幫我記住這個 https://github.com/anthropics/claude-code"
  → Fairy 擷取 URL 內容（標題 + 摘要）
  → Fairy 呼叫 memory_put(text=摘要, kind="bookmark", source_url=URL, importance=0.6)
  → Fairy 回覆「已記住！」

使用者: "我之前存過什麼 GitHub 專案？"
  → Fairy 呼叫 memory_search(query="GitHub 專案", kinds=["bookmark"])
  → 回傳 L2 摘要列表
```

### 8.3 Skill / Instructions 薄提示層

每個 Agent 只放極短提示（< 100 tokens）：

```
When the user asks about prior work, preferences, decisions, environments, or ongoing tasks:
1. Call memory_search first.
2. If a result looks relevant, call memory_get for that item.
3. If the user says "remember this" or "記住", call memory_put.
4. After completing a significant task, call memory_put to save the decision or resolution.
```

---

## 9. Token 節省策略

### 9.1 三層漸進揭露（Progressive Disclosure）

| 層級 | 內容 | 平均 Token/筆 | 觸發方式 |
|------|------|-------------|---------|
| L1 | title + score + age | ~20 | `memory_search` 預設 |
| L2 | + summary + why_matched | ~80 | `memory_search` 預設（含 L1） |
| L3 | + canonical_text | ~300 | Agent 主動呼叫 `memory_get` |

典型場景：搜尋回 5 筆 L2 結果 = ~400 tokens，Agent 展開 1 筆 L3 = +300 tokens。
**總計 ~700 tokens**，對比全文注入動輒 3000-5000 tokens，節省 5-7x。

### 9.2 其他省 token 措施

- 同 session / 同主題去重（避免重複回傳）
- 不把 curated/*.md 注入 system prompt，而是讓 Agent 按需搜尋
- memory_search 預設 limit=5，不是 20
- 回傳 why_matched 欄位讓 Agent 自己判斷是否展開，而不是全部展開

---

## 10. 安全與隱私

1. **Local-first**：預設只存本機專案資料夾，不上傳第三方
2. **敏感資訊過濾**：匯入時用 regex 遮罩 API key / token / password pattern
3. **命名空間隔離**：`provider + session` 邏輯隔離；scope 欄位做專案隔離
4. **可審計**：sync_runs + retrieval_feedback 完整紀錄
5. **可刪除**：memory_forget 立即標記刪除；memory_sync 不重新匯入已刪記憶
6. **v2 加密**：可選 SQLCipher，金鑰走 OS keychain

---

## 11. 實作路線圖

### Phase 1：核心可用（2-3 週）

- [ ] TypeScript 專案骨架 + CLI 入口
- [ ] SQLite schema + better-sqlite3
- [ ] 四個 source adapters（codex / copilot / gemini / claude）
- [ ] incremental sync orchestrator
- [ ] 規則式記憶提煉
- [ ] FTS5 BM25 檢索 + fuzzy rerank
- [ ] MCP tools（memory_search / memory_get / memory_put / memory_sync）
- [ ] STDIO bridge + auto-launch daemon

**驗收標準**：
- 啟動增量同步（<100 變更檔）p95 < 5s
- top_k=5 查詢 p95 < 100ms（10 萬記憶）
- 至少 70% 測試查詢在前 5 筆命中正確答案

### Phase 2：檢索品質升級（2 週）

- [ ] sqlite-vec 混合檢索
- [ ] 本地 ONNX embedding（MiniLM-L6-v2）
- [ ] MMR 去重
- [ ] importance / recency ranking 調優
- [ ] retrieval_feedback 回饋學習
- [ ] curated/*.md 匯入索引

**驗收標準**：
- Top-5 命中率較 Phase 1 提升 ≥ 10%
- 混合檢索 p95 < 200ms

### Phase 3：遺忘與治理（1-2 週）

- [ ] 完整 lifecycle（active → cooling → archived → deleted）
- [ ] 容量控制與自動清理
- [ ] events 表 90 天 retention
- [ ] memory_pin / memory_forget / memory_feedback
- [ ] sync_runs 審計日誌

### Phase 4：Fairy 整合（1-2 週）

- [ ] Fairy 專案新增 MCP client（連線 Memory Daemon）
- [ ] Fairy 註冊 memory_search / memory_put / memory_get 為 AI tools
- [ ] Fairy 新增 URL 內容擷取（`@mozilla/readability` + `linkedom`）
- [ ] Fairy 新增圖片處理（photo handler + Vision API 描述）
- [ ] Fairy 新增 bookmark / note / todo 類型的記憶寫入
- [ ] 測試：Telegram 傳連結 → 自動擷取 → 存入記憶 → 可被其他 Agent 搜到

### Phase 5：多 Agent 部署（1 週）

- [ ] 各 Agent MCP 設定檔自動生成（`memory-hub install`）
- [ ] 各 Agent skill / instructions 範本
- [ ] 一鍵安裝腳本（`npx @memory-hub/cli install`）

---

## 12. 與先前提案的差異

| 面向 | copilot.md (Python) | gemini.md (TS+LanceDB) | codex.md (TS+SQLite) | 本提案 |
|------|---------------------|------------------------|---------------------|--------|
| 語言 | Python | TypeScript | TypeScript | **TypeScript** |
| 儲存 | SQLite + FTS5 | LanceDB | SQLite + FTS5 | **SQLite + FTS5** |
| 記憶提煉 | 有（memory_units） | 無（直接存） | 有（三層分離） | **有（規則+可選LLM）** |
| Daemon | 無 | 無 | 有 | **有（核心設計）** |
| Fuzzy Search | RapidFuzz fallback | 向量替代 | trigram rerank | **FTS5 候選集上做 fuzzy rerank** |
| 漸進揭露 | L1/L2/L3 | 無 | memory_search + memory_get | **L1/L2/L3 明確分層** |
| 遺忘策略 | 門檻式刪除 | GC 閾值刪除 | 階段式降權 | **階段式降權（最佳）** |
| Fairy 整合 | 無 | 無 | 無 | **MCP client + URL 擷取 + 圖片處理** |
| 現有方案研究 | 無 | 無 | 無 | **Memorix / mcp-memory-service / OpenClaw / Fairy 深度分析** |
| 實機路徑驗證 | 無 | 無 | 有 | **有** |

本提案的核心改進：
1. **Daemon 架構**防止多 Agent 併發衝突（codex.md 最先提出，本提案強化）
2. **三層漸進揭露**有明確 token 預算（結合 Memorix 的 ~10x 節省實證）
3. **Fuzzy 只做 rerank 不做主索引**（避免全文 fuzzy 的效能陷阱）
4. **階段式遺忘**保護重要記憶（codex.md 的 active→cooling→archived→deleted 是最佳模型）
5. **Fairy 整合**讓記憶系統不只服務 coding Agent，也成為個人知識管理中樞（取代 Heptabase / Telegram Saved Messages）
6. **多媒體記憶**支援 URL 書籤、圖片描述、待辦事項等非程式碼記憶類型

---

## 13. 研究來源

### 參考專案
- Fairy Telegram Bot: `reference/Fairy/src/memory/`, `reference/Fairy/src/telegram/bot.ts`, `reference/Fairy/doc/todolist.md`
- OpenClaw memory system: `reference/openclaw/src/memory/`, `reference/openclaw/docs/concepts/memory.md`
- [Memorix](https://github.com/AVIDS2/memorix) — 9 agent 支援、漸進揭露、零依賴
- [mcp-memory-service](https://github.com/doobidoo/mcp-memory-service) — SQLite-vec 混合搜尋、知識圖譜
- [Mem0 OpenMemory](https://github.com/mem0ai/mem0) — 審計控制、多客戶端
- [MCP Official Memory Server](https://github.com/modelcontextprotocol/servers/tree/main/src/memory)

### 學術與技術
- [Generative Agents (Park et al.)](https://dl.acm.org/doi/fullHtml/10.1145/3586183.3606763) — recency × importance × relevance 公式
- [FSRS Algorithm](https://github.com/open-spaced-repetition/fsrs4anki/wiki/The-Algorithm) — 間隔重複遺忘曲線
- [SQLite FTS5](https://www.sqlite.org/fts5.html) — BM25 全文索引
- [sqlite-vec](https://alexgarcia.xyz/sqlite-vec/) — 混合 BM25 + 向量搜尋
- [Anthropic: Effective Context Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — token 壓縮策略

### Agent 整合文件
- [Claude Code MCP](https://docs.anthropic.com/en/docs/claude-code/mcp)
- [Gemini CLI MCP](https://geminicli.com/docs/tools/mcp-server/)
- [Codex CLI MCP](https://developers.openai.com/codex/mcp)
- [GitHub Copilot CLI GA](https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/)
- [AGENTS.md Specification](https://github.com/agentsmd/agents.md)

### 效能基準
- [MCP Server Performance Benchmark](https://www.tmdevlab.com/mcp-server-performance-benchmark.html) — TS/Python/Go/Rust 對比
- [MCP SDK Comparison](https://www.stainless.com/mcp/mcp-sdk-comparison-python-vs-typescript-vs-go-implementations)
