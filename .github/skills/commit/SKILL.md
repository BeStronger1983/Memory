---
name: commit
description: Git commit 技能。先理解變更內容，再用繁體中文撰寫簡潔且有意義的 Conventional Commits 1.0.0 commit message。
---

# Commit Skill

用於建立高品質 git commit 的技能。

## 何時使用

- 使用者要求你 commit 目前變更。
- 你已完成一批可獨立提交的工作，準備建立 commit。
- 你需要根據變更內容產生合適的 commit message。

## 工作流程

1. 先理解指定檔案或目前 staged/unstaged 變更的內容。
2. 判斷這批變更最適合的 Conventional Commits 類型與必要 scope。
3. 使用 **繁體中文** 撰寫簡潔且有意義的 commit message。
4. 需要時補上簡短 body，說明為什麼要做這個變更。

## Commit 規範

- commit log 使用 **Conventional Commits 1.0.0** 格式。
- commit message 使用 **繁體中文（zh-TW）**。
- 主旨應聚焦於這次提交最重要的變更，不要只是描述工具動作。

### 格式

```text
<type>(<scope>): <description>
```

若不需要 scope，可省略成：

```text
<type>: <description>
```

## 常見 type

| Type | 說明 |
| --- | --- |
| `feat` | 新功能 |
| `fix` | 錯誤修復 |
| `docs` | 文件變更 |
| `refactor` | 重構 |
| `test` | 測試相關 |
| `chore` | 雜項維護 |

## 輸出要求

- 先看懂變更，再決定 commit message。
- commit message 要簡單、明確、有意義。
- 若使用者指定檔案，優先根據那些檔案的變更來命名這次提交。
