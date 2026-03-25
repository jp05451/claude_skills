# 我的 Claude Skills 收藏

[English](README.en.md)

個人整理的 Claude Code Skills 集合。每個 Skill 都是一個**可複用的工作流程**，讓 Claude Code 在特定任務上自動套用最佳實踐，不需要每次重新下指令。

> **這個 repo 有什麼厲害的地方？**
> Skills 讓 Claude Code 從「問答助理」升級成「專業流程執行者」。
> 本 repo 的每個 skill 都包含中英雙語觸發詞、結構化 SOP、以及嚴格的輸出格式，
> 確保每次任務都能產出一致、高品質的結果——不需要每次重新提示。

---

## 我的 Skills

### 程式開發

| Skill | 說明 | 狀態 |
|-------|------|------|
| [code-review](./code-review/SKILL.md) | Python 四階段 Code Review SOP（Bug、安全、可讀性、效能），附嚴重度評級與逐行修改建議 | ✅ 完成 |
| [git-commit](./git-commit/SKILL.md) | 根據 `git diff --staged` 自動產生符合 Conventional Commits 規範的 commit message | ✅ 完成 |

### 研究 / 論文

| Skill | 說明 | 狀態 |
|-------|------|------|
| paper-survey | 論文調查與文獻整理流程 | 🚧 進行中 |

---

## 推薦的社群 Skills / Agent Repo

> 以下是我精選的優質社群資源，涵蓋 skills、agent 框架與 Claude Code 工作流程。

| Repo | 說明 | 亮點 |
|------|------|------|
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic 官方 Skills 範例庫 | 最佳實踐參考，包含 code review、git commit、MCP builder 等完整 skill 範例 |
| [affaan0m/everything-claude-code](https://github.com/affaan0m/everything-claude-code) | 大量實用 Claude Code 工作流程與 skills 集合 | 覆蓋範圍廣，適合尋找靈感或直接取用現成 skill |
| [msitarzewski/agency-agent](https://github.com/msitarzewski/agency-agent) | 以 Claude Code 為核心打造的 agent 框架 | 展示如何讓多個 agent 協作、自主執行複雜任務 |
| [garrytan/gstack](https://github.com/garrytan/gstack) | Garry Tan（YC CEO）的個人 Claude Code 設定與 skills | 真實生產環境的使用範例，適合參考進階配置 |

---

## 如何使用這些 Skills

1. 將想要的 skill 目錄複製到 `~/.claude/skills/`
2. 重啟 Claude Code，或在對話中直接 invoke

```bash
cp -r code-review ~/.claude/skills/
cp -r git-commit ~/.claude/skills/
```

---

## 目錄結構

```
claude-skills/
├── code-review/       # Python 四階段 code review
├── git-commit/        # Conventional Commits 自動產生
├── research/          # 研究與論文相關（進行中）
├── README.md          # 本文件（中文）
└── README.en.md       # English version
```

---

*最後更新：2026-03-25*
