---
name: git-commit
description: "Generate a git commit message following Conventional Commits format based on staged changes. Use this skill whenever the user asks to write, generate, or draft a git commit message, or says \"幫我寫commit\", \"commit message\", \"幫我commit\", \"寫個commit\". Also triggers when the user has staged changes and asks \"這次改了什麼\" or \"summarize my changes\". Do NOT trigger for git operations like push, pull, merge, rebase, or branch management."
---

# Git Commit Message 產生器

**核心原則：基於 `git diff --staged` 的實際變更內容產出 commit message，
遵循 Conventional Commits 規範，使用祈使語氣（imperative mood）。
禁止臆測未出現在 diff 中的變更。**

## 執行流程

### 第一步：讀取變更內容

執行以下指令取得 staged changes：

```bash
git diff --staged
```

若沒有 staged changes，改用：
```bash
git diff
```

並提醒使用者：「目前沒有 staged changes，以下是 unstaged 的變更。
需要我幫你 `git add` 後再產生 commit message 嗎？」

若兩者都沒有變更，告知使用者：「沒有偵測到任何變更。」

### 第二步：分析變更，判斷 type

根據變更內容判斷 commit type：

| type | 使用時機 |
|---|---|
| feat | 新增功能或行為 |
| fix | 修復 bug |
| refactor | 重構程式碼，不影響功能 |
| style | 格式調整（空白、分號、排版），不影響邏輯 |
| docs | 僅修改文件或註解 |
| test | 新增或修改測試 |
| chore | 建置工具、依賴、設定檔等雜項 |
| perf | 效能優化 |
| ci | CI/CD 設定變更 |
| build | 建置系統或外部依賴變更 |

判斷規則：
- 若變更跨多個 type，以最主要的變更為主
- 若變更涉及破壞性改動，在 type 後加 `!`（例如 `feat!:`）

### 第三步：判斷 scope

根據變更的檔案或模組判斷 scope：
- 變更集中在單一模組/目錄 → 使用該模組名作為 scope
- 變更跨多個模組但有明確主題 → 使用主題作為 scope
- 變更過於分散 → 省略 scope

### 第四步：產出 commit message

格式：
```
<type>(<scope>): <subject>

<body>
```

規則：
- subject：祈使語氣、英文、首字小寫、不加句號、50 字元以內
- body：說明 what 和 why（不說 how），每行 72 字元以內
- body 僅在變更複雜時才加，簡單變更只需 subject

### 第五步：輸出與確認

產出後直接給出可複製的 git 指令：

```bash
git commit -m "<type>(<scope>): <subject>"
```

若有 body：
```bash
git commit -m "<type>(<scope>): <subject>" -m "<body>"
```

然後問：「要直接執行這個 commit 嗎？還是要調整 message？」

## 最小變動原則

- 一個 commit 只描述一組相關變更
- 若 diff 包含多組不相關的變更，建議拆成多個 commit：
  「這次的變更看起來包含 [A] 和 [B] 兩件不相關的事，
  建議拆成兩個 commit。要我幫你規劃怎麼拆嗎？」
- 不主動建議額外的修改或重構
- 不在 commit message 中提及未出現在 diff 裡的內容

## Examples

單一檔案小修改：
```bash
git commit -m "fix(auth): handle null token in login validation"
```

多檔案功能新增：
```bash
git commit -m "feat(api): add user profile endpoint" -m "Add GET /api/users/:id/profile with avatar and bio fields.
Includes input validation and rate limiting middleware."
```

文件更新：
```bash
git commit -m "docs(readme): update installation instructions"
```

破壞性變更：
```bash
git commit -m "feat!(config): migrate from YAML to TOML format" -m "All configuration files now use TOML instead of YAML.
Existing .yml files must be converted manually.

BREAKING CHANGE: config file format changed from YAML to TOML"
```

雜項：
```bash
git commit -m "chore(deps): bump axios from 1.6.0 to 1.7.2"
```
