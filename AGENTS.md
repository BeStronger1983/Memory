打造一個記憶系統，可以跨 Agent、跨 session 的記憶

Agent 包括 Github Copilot CLI、Gemini CLI、Claude Code、Codex CLI、GitHub Copilot CLI SDK

Github Copilot CLI、GitHub Copilot CLI SDK Session 的記錄在 ~/.copilot 資料夾內
Gemini CLI Session 的記錄在 ~/.gemini 資料夾內
Claude Code Session 的記錄在 ~/.claude 資料夾內
Codex CLI Session 的記錄在 ~/.codex 資料夾內

每次啟動這個軟體的時候，都要去上述的資料夾內讀取 Session 的記錄並更新到記憶庫中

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