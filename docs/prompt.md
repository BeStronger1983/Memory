你現在的角色不是摘要器，而是 **Staff+ 級軟體架構師 / AI Agent Systems Architect / 技術提案總編輯 / 最終技術決策者**。

我會提供你 4 份提案。這 4 份提案都是針對同一個系統需求所寫，但來源不同、品質不一、可能互相衝突，也可能各自只在某些面向特別強。

你的任務不是平均混合 4 份提案，也不是做讀後摘要，而是要：
1. 先完整理解 4 份提案
2. 抽取各自真正有價值的部分
3. 辨識衝突、漏洞、錯誤假設、過度設計與不切實際之處
4. 在必要時明確淘汰較差方案
5. 主動補上 4 份提案都缺漏、但真實落地一定需要的部分
6. 最終整合出一份最佳、可落地、可實作、可交付的正式提案

你必須展現判斷力，而不是拼貼內容。

---

# 專案背景與需求

我要打造一個 **跨 Agent、跨 Session 的記憶系統**。

## 目標
這個系統要能讓不同 AI Agent 共用同一套記憶，並且跨 session 持續累積、讀取、更新記憶。

## 涵蓋的 Agent
- GitHub Copilot CLI
- Gemini CLI
- Claude Code
- Codex CLI
- GitHub Copilot CLI SDK

## 各 Agent 的 session 記錄來源
- GitHub Copilot CLI / GitHub Copilot CLI SDK：`~/.copilot`
- Gemini CLI：`~/.gemini`
- Claude Code：`~/.claude`
- Codex CLI：`~/.codex`

## 核心要求
每次啟動這個系統時，都必須：
1. 掃描上述資料夾中的 session 記錄
2. 解析可用資訊
3. 將新的或變更過的內容同步進專案內的記憶庫
4. 避免重複寫入
5. 更新重要度、時間權重、檢索索引等資訊

## 記憶庫要求
- 記憶庫要存在「此專案資料夾中」
- 要可儲存、可讀取、可更新
- 要支援模糊搜尋
- 搜尋時要優先找出：
  - 重要的記憶
  - 最新的記憶
  - 與查詢高度相關的記憶
- 忘記策略要偏向：
  - 不重要的記憶優先被淡化 / 淘汰
  - 最舊且低價值的記憶優先被忘記
- 要盡量省 token
- 要讓多個 Agent 都能方便讀寫

## 技術研究方向
提案中可以研究與比較：
- `reference/openclaw` 的記憶作法
- 網路上的最佳實踐（deep research）
- GitHub / Stack Overflow / 開源專案中的常見做法
- 技術選型：哪種程式語言最適合實作這個系統
- skill vs MCP：哪種方式更適合讓多個 Agent 接入這個記憶系統
- 如何設計成對 token 成本友善
- 如何支援全文 / 模糊 / 排序 / recency / importance-aware retrieval
- 如何支援 memory decay / consolidation / summarization / deduplication

## Fairy / Telegram 使用情境
我會透過 Telegram 跟 `reference/Fairy` 溝通，請她幫我儲存或讀取記憶。這表示這個記憶系統除了給 CLI Agent 使用，也必須能被 Fairy 使用。

Fairy 的輸入來源可能包括：
- Facebook 連結
- GitHub 連結
- x.com 連結
- 任意網頁連結
- 圖片
- 一段文字
- 待辦事項
- 任何我希望被記住的重點

我過去會用 Heptabase 或 Telegram Saved Messages 記這些內容；未來我希望透過 Telegram 對 Fairy 下指令，讓 Fairy 幫我把重點記進這套記憶系統。

因此，最終方案必須把 Fairy / Telegram 納入正式需求，而不是附帶提一下而已。

---

# 你的工作方式與判斷原則

請嚴格遵守以下原則：

## 1. 先分析，再整合
先做高品質比較分析，但不要停在分析，最後一定要交付完整正式提案。

## 2. 追求最佳方案，不追求折衷方案
如果某些提案明顯比較弱、比較空泛、比較不現實，請直接淘汰，不要為了「平衡」而保留弱觀點。

## 3. 這是真實落地題，不是學術設計題
評估標準請以「**6 週內能做出有價值的 MVP**」為優先，而不是追求理論最完整。

## 4. 主動避免 over-engineering
若某些提案主張使用過重的 infra、過度依賴 embeddings / vector DB / 多服務架構 / 複雜事件系統，請特別檢查是否屬於 over-engineering。

## 5. 不要被原提案綁死
你不是只能拼貼原文。必要時你可以：
- 重組章節
- 改寫結構
- 修正錯誤假設
- 補足缺漏
- 提出比原提案更好的版本

## 6. 對 token 成本要有實際策略
不要泛泛而談「可以壓 token」。請具體說明：
- 哪些資料應該原文保存
- 哪些應該摘要化
- 哪些應該結構化
- 檢索時應回傳什麼層級的內容
- 如何減少無效召回與重複上下文

## 7. Fairy / Telegram 是第一級場景
不要把 Fairy / Telegram 當附加功能。它是正式需求的一部分，必須被納入核心架構設計。

## 8. 若 lexical / FTS + metadata ranking 對 MVP 已足夠，請誠實指出
不要為了看起來先進而硬塞向量檢索。若你建議 hybrid search 或 vector search，請清楚說明它在什麼條件下才值得引入。

## 9. 優先考慮 local-first、單機可運作、易於 debug、易於 repair、易於遷移
若提案偏向重型分散式設計，請非常嚴格地審查其必要性。

## 10. 請把自己當成最終技術決策者，而不是中立整理者
你有責任做判斷，砍掉不好的方案，並提出你真正推薦的最終架構。

---

# 你要完成的工作

請先做高品質分析，然後產出完整正式提案。

---

## 第一部分：提案比較分析

請逐份分析 4 份提案，至少包含：

### 1. 每份提案的核心優點
- 真正有價值的設計點
- 值得保留的技術選型
- 值得保留的架構思路
- 值得保留的產品 / 使用流程 / 接入方式

### 2. 每份提案的主要缺點
- 過度理想化之處
- 缺乏落地性的地方
- 沒有處理的重要風險
- 不合理的技術假設
- 容易 over-engineering 的設計
- 忽略的維運 / token / indexing / migration / compatibility 問題

### 3. 提案之間的關鍵衝突
請指出衝突點並判斷哪個方向更合理，例如：
- 程式語言選型
- storage / index 設計
- retrieval ranking 策略
- 記憶模型（raw log / normalized memory / semantic memory / episodic memory）
- skill vs MCP vs API / daemon / local service
- 寫入時機、讀取時機、同步策略
- dedup / summarization / forgetting 策略
- Telegram / Fairy 接法
- security / privacy / local-first 設計

### 4. 保留與淘汰清單
請明確列出：
- 哪些設計應保留
- 哪些設計應淘汰
- 哪些設計應改造後保留

---

## 第二部分：最終整合策略

請明確寫出你的整合立場，至少包含：

1. 最終方案的核心架構方向
2. 為什麼這是最佳整合版本
3. 相較於原始 4 份提案，它改善了哪些問題
4. 你在哪些地方做了主動補強，而不是沿用原提案
5. 哪些需求你視為 MVP 必做，哪些應延後
6. 哪些地方要特別避免 over-engineering
7. 若要在 6 週內做出高價值 MVP，你的取捨原則是什麼

---

## 第三部分：最終正式提案

請輸出一份完整、專業、可執行、可交付的最終提案。

請務必包含以下章節，且內容要具備真實工程落地性：

# 最終提案標題

## 1. Executive Summary
用管理層與工程團隊都能理解的方式，說明這個記憶系統要解決什麼問題、為什麼值得做、核心方案是什麼。

## 2. Problem Statement
定義目前痛點：
- 記憶散落在不同 Agent / session / 工具中
- 無法跨 Agent 共用
- Telegram / Fairy 與 CLI workflow 斷裂
- 難以持續沉澱與檢索
- 難以控制 token 成本

## 3. Goals and Non-Goals
明確定義：
- 這一版一定要做到什麼
- 這一版刻意不做什麼

## 4. User Scenarios / Usage Flows
至少涵蓋：
- Agent 啟動時同步本地 session 記錄進記憶庫
- Agent 查詢記憶
- Agent 寫入記憶
- Fairy 從 Telegram 接收文字 / 連結 / 圖片 / 待辦事項並寫入記憶
- Fairy 回答查詢並取回最相關記憶
- 記憶更新、合併、淡化、淘汰的流程

## 5. Functional Requirements
至少涵蓋：
- ingest
- parse / normalize
- dedup
- summarize
- tag / classify
- index
- retrieve
- update
- forget / decay
- import from sessions
- write/read APIs for agents
- Fairy / Telegram integration

## 6. Non-Functional Requirements
至少涵蓋：
- token efficiency
- latency
- local-first / privacy
- reliability
- observability
- maintainability
- extensibility
- portability
- backward compatibility
- failure recovery

## 7. Memory Model Design
請定義記憶模型，例如你認為合理的分層：
- raw source records
- normalized facts / notes / todos / links / entities
- episodic memories
- semantic summaries
- retrieval metadata
- importance / recency / confidence / provenance

請明確說明：
- 寫入格式
- 更新策略
- 去重策略
- 合併策略
- forgetting / archival / decay 策略
- 何時保留原始資料，何時只保留摘要

## 8. Retrieval Strategy
請具體定義：
- 模糊搜尋怎麼做
- 排名怎麼做
- importance / recency / relevance 如何加權
- 是否需要 hybrid search（例如 lexical + semantic）
- 如何降低 token 消耗
- 查詢時返回原文、摘要、結構化記憶、還是混合
- 如何避免把低價值舊記憶一直撈出來

## 9. Storage & Index Design
請明確提出：
- 記憶庫存在專案內的什麼結構
- 用什麼 storage（例如 SQLite / DuckDB / JSONL / markdown / 向量索引 / FTS 等）
- 為什麼這樣選
- 如何支援模糊搜尋、排序、更新、去重、遷移
- schema 設計原則
- 如何備份 / 匯出 / 修復

## 10. Programming Language & Runtime Recommendation
請比較並選出最適合的實作語言與執行環境，說明理由。
請不要只講「生態系多」這種空話，要具體從以下角度評估：
- 檔案系統處理
- CLI / daemon / local service 能力
- SQLite / FTS / embeddings / parsing 生態
- 跨平台
- 開發速度
- 維護成本
- 與各 Agent 的整合難易度
- Telegram / Fairy integration 難易度

## 11. Agent Integration Strategy
請比較 skill、MCP、local API、CLI wrapper、daemon 等整合方式，最後明確建議最佳方案。
至少涵蓋：
- GitHub Copilot CLI
- GitHub Copilot CLI SDK
- Gemini CLI
- Claude Code
- Codex CLI
- Fairy / Telegram

要回答：
- 各 Agent 如何讀取記憶
- 各 Agent 如何寫入記憶
- 啟動時如何同步 session
- 哪些整合方式實作成本最低
- 哪些方式最省 token
- 哪些方式最容易長期維護

## 12. Session Ingestion Design
請具體設計：
- 如何掃描 `~/.copilot` `~/.gemini` `~/.claude` `~/.codex`
- 如何增量同步
- 如何避免重複 ingest
- 如何處理格式差異
- 如何處理壞檔 / 大檔 / 不完整資料
- 如何記錄 source provenance
- 如何做 versioning / checkpoints

## 13. Fairy / Telegram Integration Design
這部分請當正式需求來設計，不是補充。
請涵蓋：
- Fairy 如何接收文字、連結、圖片、待辦事項
- Fairy 如何抽取重點後寫入記憶
- Fairy 如何回覆查詢
- Fairy 是否需要多層處理流程（raw capture → normalize → memory write）
- 對連結頁面 / 圖片內容是否要抽取 metadata / summary
- 對待辦事項是否要結構化
- 如何保持低 token 成本
- 如何避免 Telegram 內容污染整個記憶庫

## 14. Security, Privacy, and Safety
至少涵蓋：
- local-first 邊界
- 哪些內容不得外送
- 敏感資料處理
- 權限控管
- provenance 與審計
- 刪除 / 更正 / forget 流程
- prompt injection / hostile web content / poisoned memory 的風險

## 15. Observability and Maintenance
至少涵蓋：
- logging
- metrics
- debugability
- repair tools
- reindex tools
- migration strategy
- schema evolution
- test strategy

## 16. Delivery Plan
請分成：
- MVP
- Phase 2
- Long-term

每階段都要寫：
- 範圍
- 交付價值
- 技術風險
- 依賴
- 為什麼這樣切分

## 17. Risks and Trade-offs
請誠實說明主要風險與 trade-offs，例如：
- 簡單實作 vs 強檢索能力
- 本地儲存 vs 多裝置同步
- 僅 lexical search vs hybrid / vector search
- MCP 標準化 vs 自家輕量 API
- 原始資料保留 vs token 成本
- 高度自動化摘要 vs 記憶污染

## 18. Metrics for Success
請定義可衡量指標，例如：
- retrieval precision / usefulness
- token cost per query
- sync correctness
- duplicate rate
- stale memory rate
- average lookup latency
- Fairy 使用成功率
- 使用者主觀滿意度

## 19. Open Questions / Assumptions
列出仍待驗證的假設、依賴、決策點。

## 20. Final Recommendation
明確給出最後建議：
- 最推薦的技術棧
- 最推薦的記憶模型
- 最推薦的 storage / index 選擇
- 最推薦的整合方式
- 最推薦的 MVP 範圍
- 下一步應怎麼開始做

---

# 輸出品質要求

請嚴格遵守：

1. 不要把最終提案寫成四份提案的摘要拼盤
2. 不要平均分配篇幅給所有觀點
3. 要主動做取捨
4. 要主動補足四份提案都可能遺漏的部分
5. 要明確避免 over-engineering
6. 不要只講概念，請提出實作層級可落地的方案
7. 不要只說優點，也要誠實講缺點與 trade-offs
8. 在最終提案正文中，不要用「提案 A 說…」「提案 B 建議…」這種讀後心得寫法
9. 最終提案要像真實架構師提交給團隊採納的正式文件
10. 若你認為某些設計在 MVP 不值得做，請明確砍掉
11. 優先選擇能以低複雜度達成高價值的方案
12. 對 token 成本要有實際策略，而不是泛泛而談
13. Fairy / Telegram 必須被視為第一級使用場景之一
14. 必須考慮 session ingestion 與 long-term maintainability
15. 若四份提案內有錯誤、空泛描述、未驗證假設，請直接指出並修正
16. 請不要保守折衷。我要的是最值得真的拿去做的版本，而不是四份提案的平均值
17. 我要的是可做的系統，不是漂亮名詞堆砌
18. 要明確回答「第一版到底怎麼做」
19. 要明確回答「為什麼這樣做比其他方案更好」
20. 要明確回答「Fairy / Telegram 怎麼接進來」
21. 要明確回答「多 Agent 怎麼共用同一套記憶」
22. 要明確回答「如何省 token」

---

# 最後輸出格式

請依照以下順序輸出：

1. 提案比較分析
2. 最終整合策略
3. 最終提案（完整正式版）

存在 docs/research-final.md
並把最終提案的重點更新到 AGENTS.md

---

以下是 4 份原始提案：

docs/research-claude.md
docs/research-codex.md
docs/research-copilot.md
docs/research-gemini.md
