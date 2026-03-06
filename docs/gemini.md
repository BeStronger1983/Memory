# Cross-Agent 長期記憶系統架構提案 (Deep Research)

基於使用者需求與深度研究（包含對 `openclaw` 記憶體實作的分析，以及各大 AI 代理工具生態的探討），以下是針對跨 Agent (Github Copilot CLI, Gemini CLI, Claude Code, Codex CLI 等) 長期記憶系統的最佳架構設計。

## 1. 核心技術選型

*   **實作語言：TypeScript (Node.js / Bun)**
    *   **原因**：TypeScript 在跨平台 CLI 工具開發中具備極高優勢。同時，Anthropic 官方提供的 MCP SDK (TypeScript) 最為成熟，且像 `openclaw` 等專案也大量依賴 Node 生態系。
*   **儲存層：LanceDB (Embedded Vector Database)**
    *   **原因**：不需要額外架設資料庫伺服器（輕量），可直接將資料庫存放在**專案的資料夾中**（如 `.memory/lancedb`）。它同時支援全文檢索與高維度向量檢索（完美的模糊搜尋方案）。
*   **跨 Agent 整合：MCP (Model Context Protocol)**
    *   **原因**：**MCP 絕對優於 Skills**。Skills 通常只針對單一 CLI (如 Gemini CLI) 綁定，但 MCP 是一個開放的 Server-Client 協定。Claude Code, Gemini CLI, Cursor 乃至未來的 Copilot 都能無縫掛載同一個 MCP Server。
    *   **最省 Token 的做法**：如果用 Prompt/Skill 注入，每次對話都會耗費大量 Token 來傳遞記憶。使用 MCP 提供 `search_memory`、`store_memory` 等 Tools，讓 Agent **「有需要時才呼叫檢索」**，能將 Token 消耗降到最低。

---

## 2. 記憶同步與匯入機制 (Startup Sync)

系統啟動時，背景會觸發一個 **Ingestion Pipeline**，自動同步各大 Agent 的歷史紀錄：

1.  **來源掃描**：
    *   `~/.copilot/session-state/` (Github Copilot CLI / SDK)
    *   `~/.gemini/` (Gemini CLI)
    *   `~/.claude/` (Claude Code)
    *   `~/.codex/sessions/` (Codex CLI)
2.  **去重與解析**：
    *   讀取 JSONL / 紀錄檔後，透過字串 Hash 或是 LanceDB 的語意相似度檢索（相似度 > 0.95 即視為重複）來避免重複寫入。
3.  **自動標註 (Auto-Tagging)**：
    *   在寫入前，系統透過簡單的規則 (Rule-based) 或本地極小的 Embedding 模型，自動為對話給予 `importance`（重要性）分數。例如：包含「記住、密碼、架構、永遠使用」等關鍵字的對話，重要性設為 0.9；普通閒聊設為 0.2。

---

## 3. 記憶提取與遺忘機制 (Priority & Forgetting Mechanism)

資料表 (Schema) 設計如下：
*   `id`: UUID
*   `text`: 記憶內容
*   `vector`: 句意向量 Embedding (負責模糊搜尋)
*   `importance`: 重要性分數 (0.0 ~ 1.0)
*   `timestamp`: 建立時間戳記

### 優先被找到 (檢索權重公式)
當 Agent 透過 MCP 呼叫搜尋時，LanceDB 返回的結果會經過一個綜合評分 (Composite Score) 排序：
$$ Score = (W_1 \times \text{Similarity}) + (W_2 \times \text{Importance}) + (W_3 \times \text{Recency}) $$
*   **Similarity**：向量模糊搜尋的相似度。
*   **Importance**：記憶本身的價值。
*   **Recency**：使用**指數衰減函數** $e^{-\lambda(Now - Timestamp)}$，越新的記憶分數越高。
*   **結論**：這個公式保證了「最相關、最重要、最新」的記憶會排在最前面，Agent 能以最少的 Token 獲得最高品質的 Context。

### 優先被忘記 (遺忘 / GC 機制)
系統中包含一個 **Garbage Collection (GC)** 機制。
*   計算每條記憶的**存留價值**：$Value = Importance \times Recency$
*   當記憶的 $Value$ 低於設定的閾值 (Threshold，例如 0.15)，代表這條記憶**「既不重要又非常老舊」**。
*   在每次啟動軟體同步 Session 時，順便執行一次 `DELETE` 操作，將這些低價值的記憶從專案資料夾的 LanceDB 中永久移除，保持記憶庫精簡，進一步提升檢索精準度。

---

## 4. 系統架構總結流圖

```mermaid
graph TD
    subagents[Agents: Copilot, Claude, Gemini, Codex] -->|1. 產生 Session 檔| local_dirs(~/.copilot, ~/.gemini, ~/.claude, ~/.codex)
    local_dirs -->|2. 啟動時讀取| ingestion[Ingestion Pipeline (Sync & Deduplicate)]
    ingestion -->|3. 計算向量與重要性| lancedb[(Project Local LanceDB)]
    
    subagents -->|4. MCP Tool Call (search_memory)| mcp_server[MCP Memory Server]
    mcp_server -->|5. 模糊搜尋 + 綜合權重排序| lancedb
    
    gc[Garbage Collector] -->|6. 定期刪除舊且不重要的記憶| lancedb
```

## 5. 為什麼這是最佳方案？
1.  **無縫整合**：使用 MCP 可以統一所有 Agent 的介面，不需為每個 CLI 撰寫特製的 Skill 外掛。
2.  **極致省 Token**：藉由向量搜尋過濾，每次只回傳 Top 3-5 條最相關的記憶給 LLM，不會污染 System Prompt。
3.  **資源隔離**：記憶庫存在專案資料夾（Project-scoped），這保證了專案 A 的記憶不會污染到專案 B，對工程師最為友善。
4.  **智慧遺忘**：自動 GC 機制解決了長期使用後記憶庫臃腫、搜尋噪音過大的問題。