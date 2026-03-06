打造一個記憶系統，可以跨 Agent、跨 session 的記憶

Agent 包括 Github Copilot CLI、Gemini CLI、Claude Code、Codex CLI、GitHub Copilot CLI SDK

Github Copilot CLI、GitHub Copilot CLI SDK Session 的記錄在 ~/.copilot 資料夾內
Gemini CLI Session 的記錄在 ~/.gemini 資料夾內
Claude Code Session 的記錄在 ~/.claude 資料夾內
Codex CLI Session 的記錄在 ~/.codex 資料夾內

每次啟動這個系統的時候，都要去上述的資料夾內讀取 Session 的記錄並更新到記憶庫中

記憶庫存在這個專案的資料夾中

記憶庫的做法，可研究 reference/openclaw 的做法
也可以上網深度研究(deep research)有沒有好的做法
也可以搜尋 https://github.com/ 或 https://stackoverflow.com/ 有沒有好的做法

研究要用哪種程式語言實作最好
要可以儲存及讀取這個記憶庫
要可以模糊搜尋
重要、最新的記憶優先被找到
不重要、最舊的記憶優先被忘記

要讓 Github Copilot CLI、Gemini CLI、Claude Code、Codex CLI、GitHub Copilot CLI SDK 等 Agent 可以儲存及讀取這個記憶庫
看是用 skill 或 MCP 的方法，看哪種比較好
要盡量用省 token 的做法

我會透過 Telegram 跟 reference/Fairy 溝通，請她幫我儲存或讀取記憶
我可能會給她 Facebook 或 GitHub 的連結，請她幫我記下來
也有可能是 x.com 的連結或任何網頁
或者一張圖片
或一段文字
或者請她記住我的待辦事項
我都希望她可以把重點記在這個記憶系統中
以往我都是用 Heptabase 或者 Telegram Saved Messages 來記，以後我都希望用 Telegram 叫 Fairy 記
所以這個記憶系統要能被 Fairy 所用

## 最終建議摘要

以下摘要是目前推薦的正式架構，供未來 Agent 優先遵循；上方原始需求仍是正式約束。

- **核心技術棧**：以 **TypeScript + Node.js 22 LTS** 實作 shared memory core；跨 Agent 主要透過 **MCP tools** 接入。
- **Canonical memory store**：使用專案內的 **`.memory/memory.db`（SQLite + FTS5）** 作為唯一真相來源；`sqlite-vec` 僅列為 Phase 2 選配，不是 MVP 前提。
- **啟動同步**：每次啟動都做 **incremental ingest**，掃描 `~/.copilot`、`~/.gemini`、`~/.claude`、`~/.codex`，利用 manifest / hash / cursor / parser version 避免重複寫入並保留 provenance。
- **記憶模型**：採 **raw source records -> normalized events -> distilled memory items -> retrieval views / metadata** 的分層模型；retrieval surface 只用 distilled layer，避免 transcript 污染搜尋。
- **檢索策略**：MVP 先做 **lexical / FTS5 + metadata ranking**（relevance + importance + recency + reinforcement），預設只回短摘要與 metadata；需要時再 `get` 細節，向量檢索延後。
- **整合方式**：`AGENTS.md` / `GEMINI.md` / `CLAUDE.md` / custom instructions 只做薄提示，提醒 Agent 何時應先查記憶與何時應寫記憶，不承擔真正資料存取邏輯。
- **Fairy / Telegram**：Fairy 必須共用同一個 memory core；MVP 先完整支援 **text / link / todo**，**image 先存 attachment refs + metadata / caption**，rich vision enrichment 延後。
- **遺忘策略**：採 **staged forgetting**，先降權、再封存、再 compact，最後才 hard delete；`pinned`、`decision`、`preference`、未完成 `todo` 不自動刪除。
- **MVP 邊界**：避免 mandatory daemon、vector-first、multi-service infra、LLM-heavy summarization；先把共享 canonical store、四個 session connectors、MCP tools、Fairy capture router、repair / reindex / export 做穩。
