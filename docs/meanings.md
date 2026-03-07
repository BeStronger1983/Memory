# Project-Local Shared Memory Core：這個專案值得做嗎？

## 底線結論

**有意義，而且在特定條件下真的有用；但前提是它必須收斂成「一個可靠的共享記憶核心」，而不是提早長成一個大而全的平台。**  
四份評估的共識很清楚：這個專案瞄準的是一個真實且高摩擦的痛點——**Copilot / Gemini / Claude / Codex / Fairy 之間的上下文碎片化**。如果它能提供單一本地 canonical store、可追溯 provenance、低 token 的 `search/get`、以及穩定的 capture / recall roundtrip，那它相對於 Telegram Saved Messages、原始 transcript、以及各 Agent 各自為政的 memory，會有明顯實用價值。  
但目前規劃的 MVP 仍偏大；若不縮 scope，專案很可能在連接器、蒸餾、治理、修復、Fairy 整合等多條戰線同時失血，最後做成「概念上很完整、日常上不夠可靠」的系統。

## 為什麼這件事有意義

### 1. 它解的是高頻、真實、持續存在的痛點

依 `docs/spec.md`，這個專案要解決的不是抽象的「知識管理」，而是非常具體的工作阻力：

- 在不同 Agent 間反覆重講偏好、決策、待辦與工作脈絡。
- Telegram / Fairy 與 CLI workflow 之間沒有共同記憶。
- 原始 transcript 噪音太高，不適合作為長期 recall surface。
- 缺少修正、覆蓋、淡化、封存與遺忘機制。

四份模型評估都認為這個問題**不是虛構需求**。尤其對重度使用多個 CLI agent、又把 Fairy / Telegram 當日常 capture 入口的人，這種 context fragmentation 確實會持續消耗時間與注意力。

### 2. 它的差異化不是「更會存資料」，而是「更適合給 Agent 用」

這個專案相對於幾種替代方案的優勢，大致可整理如下：

- **比 Telegram Saved Messages 更好**：因為它不是單純堆訊息，而是有 provenance、去重、型別化、可查詢、可治理。
- **比原始 transcript 更好**：因為它能把 recall surface 收斂成短卡片，而不是把大量歷史噪音重新塞回 prompt。
- **比 per-agent memory 更好**：因為它的價值在於**跨 Agent 共用同一真相來源**，而不是每個工具各記各的。

只要 `docs/spec.md` 裡的「單一本地記憶庫 + 兩段式 search/get + explicit write + provenance」真的做穩，這些優勢不是紙上談兵。

## 它真的有用嗎？

**答案是：有條件地有用，而且條件其實很明確。**

### 有用的前提

這個專案只有在以下條件同時成立時，才會展現明顯價值：

1. **使用者本來就跨多個 Agent 工作**  
   如果日常只用單一 agent，價值會大幅下降；跨工具共享記憶才是它最大的槓桿。

2. **系統預設回傳的是乾淨、可信、低 token 的記憶卡片**  
   若搜尋結果只是變相 transcript dump，這個專案就失去核心意義。

3. **explicit write 與 Fairy capture 足夠順手**  
   使用者必須能穩定記下 note / link / todo，之後再可靠找回；否則它只是一個後台資料匯入器。

4. **provenance、修正、forget 的行為可解釋**  
   記憶系統一旦讓人不信任，就很難成為日常依賴工具；錯了不知道怎麼修、被淡化不知道為什麼、被去重後看不懂來源，使用者很快會退回手工習慣。

### 不夠有用的情況

- **如果使用者主要只用一個 agent**：收益可能只比原本的對話歷史好一點點。
- **如果主要需求是視覺化整理與深度手工策展**：它不會比 Heptabase / Obsidian 這類工具更好。
- **如果 simpler habits 已經夠用**：例如少量 Saved Messages + 手工筆記已可滿足需求，那這個系統的維護成本可能超過收益。

換句話說，這不是一個「對所有人都顯然有用」的產品；它比較像是**對高頻多 Agent 工作流非常有用，對一般情境未必划算**的工具。

## 真正的價值不是什麼

這一節很重要，因為如果這裡自我欺騙，專案很容易失控。

- **不是 Heptabase / Obsidian 的替代品**  
  它不擅長自由視覺化整理、人工策展、長期知識建模。

- **不是把所有對話都永久保存的 transcript 倉庫**  
  真正的價值不是「收得越多越好」，而是**能穩定提煉出值得被找回的記憶**。

- **不是靠 LLM 自動總結一切的智慧第二大腦**  
  若 MVP 過度依賴自動蒸餾、語意 dedup、重型摘要，信任與維護成本都會先爆掉。

- **不是一個需要先做成平台才有價值的 infra 專案**  
  它的價值應該先來自「今天真的能幫你少重講一次上下文、少漏一個待辦、少丟一個連結」，不是先證明自己架構很完整。

## 在什麼條件下它最有價值

綜合 `docs/spec.md`、`docs/plan.md` 與四份評估，這個專案最有價值的場景是：

1. **單一使用者、單機、跨多個 CLI agent 的高頻工作流**。  
2. **Fairy / Telegram 本來就是日常 capture 入口**，而且希望 capture 後能在 CLI agent 中被找回。  
3. **使用者需要 local-first、可追溯、可修正的記憶，而不是黑箱 SaaS memory**。  
4. **願意接受「先做好 text / link / todo / attachment refs」而不是一次做滿所有知識管理能力**。  

在這些條件下，專案的價值不是抽象願景，而是非常具體的：

- 減少跨 Agent 重講。
- 讓 Telegram capture 不再與工作記憶脫節。
- 讓 recall 成本比翻聊天紀錄或貼長 transcript 更低。
- 用統一 canonical store 取代各工具零散的暫時記憶。

## 在什麼情況下它會失敗，或不值得做

### 1. 如果 MVP 不收斂，會死於過早平台化

目前 `docs/plan.md` 與 `docs/tasks.md` 的方向雖然技術上自洽，但四份評估都指出同一件事：**MVP 相對於已證明的價值仍偏大**。  
四個 ingester、distillation、ranking、lifecycle、repair、MCP、Fairy，一起做其實已經接近一個平台，不只是 MVP。

### 2. 如果自動 ingest / distill 不可靠，系統會失去信任

主要風險包括：

- 第三方 session 格式漂移，導致 ingest brittle。
- 蒸餾把錯誤或噪音提升成長期記憶。
- dedup / forgetting 太積極，傷到真正重要的記憶。
- 使用者不知道某筆記憶從哪來、為什麼被合併、為什麼消失。

記憶系統最怕的不是「少記一點」，而是**記錯、找錯、或默默弄壞信任**。

### 3. 如果啟動同步與 Fairy 整合太卡，日常摩擦會反噬價值

這個專案是 workflow 工具，不是後台資料工程。  
只要出現以下情況，使用者就很可能回到原本習慣：

- 每次啟動都要等很久。
- Fairy 不能無縫寫入同一個 DB。
- 搜尋結果品質不穩定，需要人工反覆校正。
- 維護 connector 的成本高到超過日常收益。

### 4. 如果使用者其實不需要跨 Agent 共享，ROI 會很差

若使用情境不是「跨 Copilot / Gemini / Claude / Codex / Fairy」，而只是單點記錄，那這個專案很容易變成為了工程完整性而做，而不是為了實際收益而做。

## 建議：應該繼續，但要更狠地縮 MVP

**建議繼續，但不是照目前寬版 MVP 全推進；而是應該明確縮成「先證明 recall 品質與 roundtrip 價值」的版本。**

### 建議的 MVP 收斂方式

#### MVP 核心只保留五件事

1. **shared DB / canonical store**  
   以 `.memory/memory.db` 作為唯一真相來源，這點不要退。

2. **明確寫入與查詢介面**  
   先把 `write / search / get / forget / status` 做穩，這比大規模自動 ingest 更先產生可驗證價值。

3. **Fairy 的 text / link / todo capture**  
   這是最直接的高頻入口；image 只保留 attachment ref + metadata / caption，不做重型 enrichment。

4. **只做 1 個高價值 connector（最多 2 個）**  
   不要一開始就把四個來源全做滿。先選實際最常用、最能產生回報的來源；其他 connector 延後到證明核心體驗成立之後。

5. **deterministic-first distillation**  
   只提升 explicit memory intent、link/todo、checkpoint/summary 這類高訊號內容；自動 ingest 應視為加分，不該是唯一價值來源。

#### 建議延後的項目

- 四來源齊發的完整 ingest 覆蓋。
- 較完整的 lifecycle/repair 體系，先保留最小可用版即可。
- 複雜 ranking、過早 fuzzy / hybrid 增強。
- 任何 LLM-heavy summarization 或 vector-first 路線。

## 建議的判斷門檻

在是否繼續投入之前，最值得觀察的不是「架構是否漂亮」，而是下面三個問題：

1. **使用者是否真的少了重講上下文的次數？**
2. **Fairy / Agent 之間是否真的能完成可靠的寫入 → 找回 roundtrip？**
3. **搜尋結果是否足夠乾淨，讓人願意信任它，而不是把它當資料垃圾堆？**

如果這三件事做到了，這個專案就有繼續擴張的正當性。  
如果做不到，再多 connector、更多治理、更多抽象，都只是在放大一個尚未被證明有用的系統。

## 最終建議

**結論：值得繼續，但只能以更窄的 MVP 繼續。**  
這個專案的問題是真的、方向也對，而且在多 Agent + Fairy 的工作流中，確實有機會成為比 Saved Messages、原始 transcript、per-agent memory 更有用的本地共享記憶核心。  
但目前最需要證明的不是「能不能做成完整平台」，而是**能不能先用最小範圍，穩定交付可信的 recall 與 capture 價值**。在這點被證明之前，任何額外擴張都應該視為風險，而不是進度。
