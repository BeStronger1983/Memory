# AGENTS 指南

## 先做什麼
- 先讀 `reference/spec-kit/README.md` 與 `reference/spec-kit/spec-driven.md`，遵守 SDD：**規格是 source of truth，程式碼服務規格**。
- 工作順序固定：`docs/spec.md`（what / why / acceptance）→ `docs/plan.md`（how / architecture / testing）→ `docs/tasks.md`（可執行 backlog）→ 實作。
- 需求或設計變動時，先更新 spec / plan / tasks，再改程式。

## 工程習慣
- 一律採 **RED → GREEN → HARDEN**：先寫失敗測試，再做最小實作，最後重構 / 強化。
- 在 `docs/plan.md` 與 `docs/tasks.md` 先排好測試與驗證切片；不要先寫功能再補測試。

## 固定預設
- **TypeScript + Node.js 22 LTS**。
- 唯一真相來源是專案內 **`.memory/memory.db`（SQLite + FTS5）**。
- **MCP-first**；`CLAUDE.md` / 其他 runtime instructions 只做薄提示，`AGENTS.md` 保留 repo-level guardrails，不承擔真正記憶讀寫邏輯。
- 每次啟動都做 **incremental ingest**，掃描 `~/.copilot`、`~/.gemini`、`~/.claude`、`~/.codex`，必須可重跑且保留 provenance。
- 預設檢索是 **FTS5 + metadata ranking** 的 `search/get` 兩段式，先回短卡片以節省 token。
- 遺忘使用 **staged forgetting**（降權 → 封存 → compact → 最後才 hard delete）。
- Fairy 與各 Agent 必須共用同一個 shared core；MVP 先把 **text / link / todo** 做穩，**image** 只存 attachment refs + metadata / caption。
- Fairy 若要接 shared core，必須運行在能直接存取本專案 `.memory/memory.db` 的環境。
- MVP 不做 **vector-first、mandatory daemon、multi-service infra、LLM-heavy summarization**。

## 參考
- 正式研究結論：`docs/research-final.md`
