# Cross-Agent 長期記憶系統架構提案 (Deep Research)

基於使用者需求與深度研究（包含對 `openclaw` 記憶體實作的分析，以及各大 AI 代理工具生態的探討），以下是針對跨 Agent (Github Copilot CLI, Gemini CLI, Claude Code, Codex CLI 等) 以及 **Telegram 個人助理 (Fairy)** 的全方位長期記憶系統最佳架構設計。

此系統的終極目標是：統一命令列 Agent 與日常溝通的記憶，**完美取代 Heptabase 與 Telegram Saved Messages**。

## 1. 核心技術選型

*   **實作語言：TypeScript (Node.js / Bun)**
    *   **原因**：TypeScript 在跨平台 CLI 工具與 Node.js 服務（如 `reference/Fairy`）中具備極高優勢。Anthropic 官方提供的 MCP SDK (TypeScript) 最為成熟，完美契合目前生態。
*   **儲存層：LanceDB (Embedded Vector Database)**
    *   **原因**：不需要額外架設資料庫伺服器（輕量），可直接將資料庫存放在**專案的資料夾中**（如 `.memory/lancedb`）。它同時支援全文檢索與高維度向量檢索（完美的模糊搜尋方案）。
*   **跨 Agent 與服務整合介面：MCP (Model Context Protocol) + 內部 SDK**
    *   **原因**：
        1. **CLI Agents**：MCP 是最優解，不需為各個 Agent 寫專屬 Skill，Copilot/Claude/Gemini 都能透過標準協定呼叫 `search_memory` 或 `store_memory`。
        2. **Telegram Bot (Fairy)**：由於 Fairy 本身就在同一個專案或主機中運行，她可以直接匯入此記憶系統的 Core SDK 進行讀寫，或者同樣作為 MCP Client 呼叫該系統，確保資料一致性。

---

## 2. 記憶輸入流：多模態與多管道

系統接收記憶的管道分為**被動同步 (CLI)** 與**主動對話 (Fairy)**：

### 2.1 CLI 被動同步 (Startup Sync)
系統啟動時，背景觸發 **Ingestion Pipeline**，自動同步各大 Agent 的歷史紀錄：
1.  **來源掃描**：`~/.copilot/session-state/`, `~/.gemini/`, `~/.claude/`, `~/.codex/sessions/`
2.  **去重**：透過字串 Hash 或 LanceDB 語意檢索（相似度 > 0.95）避免重複。

### 2.2 Telegram Fairy 互動輸入 (即時多模態)
Fairy 作為使用者的主要日常介面，需支援解析多模態內容並將「重點」向量化後存入：
*   **網址 (Facebook, GitHub, X.com, 任何網頁)**：Fairy 收到網址後，背景呼叫 Web Fetcher 擷取網頁摘要與標題，再存入 LanceDB（保留原始連結在 metadata 中）。
*   **圖片**：利用 Vision Model (如 Gemini Pro Vision) 將圖片轉換為文字描述 (Image Captioning) 後，進行 Embedding 存入。
*   **純文字與待辦事項 (To-Do)**：利用 LLM 自動分類（判斷是否為待辦事項），並將重點與期限結構化儲存。

---

## 3. 記憶提取與遺忘機制 (Priority & Forgetting)

為了支援多模態與來源追蹤，資料表 (Schema) 設計如下：
*   `id`: UUID
*   `text`: 記憶內容（包含圖片描述或網頁摘要）
*   `vector`: 句意向量 Embedding (負責模糊搜尋)
*   `type`: 資料類型 (`text`, `url`, `image`, `todo`, `cli_session`)
*   `source`: 來源 (`copilot`, `gemini`, `claude`, `telegram_fairy`)
*   `metadata`: 擴充資料 (如原始網址、圖片路徑、任務狀態等)
*   `importance`: 重要性分數 (0.0 ~ 1.0，如待辦事項預設較高)
*   `timestamp`: 建立時間戳記

### 優先被找到 (檢索權重公式)
當 Agent 或 Fairy 進行模糊搜尋時，結果會經過綜合評分 (Composite Score) 排序：
$$ Score = (W_1 \times \text{Similarity}) + (W_2 \times \text{Importance}) + (W_3 \times \text{Recency}) $$
*   **Similarity**：向量模糊搜尋的相似度。
*   **Importance**：記憶本身的價值（Fairy 可以透過 prompt 讓模型決定重要性）。
*   **Recency**：使用**指數衰減函數** $e^{-\lambda(Now - Timestamp)}$，越新的記憶分數越高。

### 優先被忘記 (遺忘 / GC 機制)
系統中包含一個 **Garbage Collection (GC)** 機制，定期淘汰冗餘記憶。
*   計算每條記憶的**存留價值**：$Value = Importance \times Recency$
*   當記憶的 $Value$ 低於設定的閾值 (Threshold)，代表這條記憶**「既不重要又非常老舊」**。
*   在每次啟動軟體同步 Session 或定時排程中，執行 `DELETE` 操作，將這些低價值的記憶從本地 LanceDB 中永久移除，保持記憶庫精簡且省 Token。*(註：標記為 `todo` 且未完成的任務，不會被系統遺忘)*

---

## 4. 系統架構總結流圖

```mermaid
graph TD
    %% 管道 1: CLI
    subagents[CLI: Copilot, Claude, Gemini, Codex] -->|1a. 產生 Session 檔| local_dirs(~/.copilot, ~/.gemini, ~/.claude, ~/.codex)
    local_dirs -->|1b. 啟動時讀取| ingestion[Ingestion Pipeline]
    
    %% 管道 2: Telegram Fairy
    user((User)) -->|2a. 傳送網址, 圖片, 文字, ToDo| fairy[Telegram Bot: Fairy]
    fairy -->|2b. 網頁解析 / 視覺轉換 / 摘要| content_processor[Content Processor]

    %% 寫入與標註
    ingestion -->|3. 自動標註與向量化| lancedb[(Project Local LanceDB)]
    content_processor -->|3. 自動標註與向量化| lancedb
    
    %% 檢索
    subagents -->|4a. MCP 協定 (search/store)| mcp_server[MCP Memory Server]
    mcp_server -->|5. 模糊搜尋 + 權重排序| lancedb
    fairy -->|4b. 直接呼叫 SDK 或 MCP| lancedb
    
    %% 維護
    gc[Garbage Collector] -->|6. 根據 Value 公式刪除舊記憶| lancedb
```

## 5. 為什麼這是最佳方案？
1.  **真正的全知大腦**：不再局限於程式碼環境，您在捷運上透過 Telegram (Fairy) 隨手丟的 X (Twitter) 連結或截圖，回家打開 VSCode 叫出 Copilot 或 Gemini CLI 時，Agent 都能夠「回想」起來。
2.  **無縫取代 Heptabase/Saved Messages**：利用 LanceDB 的向量相似度搜尋，結合時間衰減與重要性排序，無需手動整理資料夾或 Tag，隨問隨答。
3.  **極致省 Token**：藉由向量搜尋過濾，每次只回傳 Top 3-5 條最相關的記憶給 LLM（無論是 CLI Agent 還是 Fairy），避免污染 System Prompt。
4.  **智慧遺忘機制**：動態 GC 清理日常無用閒聊或過期且不重要的網頁，徹底解決長期使用後的記憶臃腫問題。