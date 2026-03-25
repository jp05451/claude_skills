# My Claude Skills Collection

[中文](README.md)

A personal collection of Claude Code Skills for code review, git commits, paper reading, and more.
Each skill is a **reusable workflow** that makes Claude Code automatically apply best practices for a specific task — no re-prompting needed.

> **What makes this repo special?**
> Skills elevate Claude Code from a Q&A assistant to a **professional workflow executor**.
> Every skill here includes bilingual (Chinese/English) trigger phrases, a structured SOP, and strict output formats —
> ensuring consistent, high-quality results every time without repeating yourself.

---

## My Skills

### Development

| Skill | Description | Status |
|-------|-------------|--------|
| [code-review](./code-review/SKILL.md) | Python 4-stage Code Review SOP (Bugs, Security, Readability, Performance) with severity ratings and line-specific fix suggestions | ✅ Done |
| [git-commit](./git-commit/SKILL.md) | Auto-generate Conventional Commits-compliant commit messages from `git diff --staged` | ✅ Done |

### Research / Papers

| Skill | Description | Status |
|-------|-------------|--------|
| paper-survey | Paper survey and literature review workflow | 🚧 In progress |

---

## Community Skill & Agent Repos

> Curated list of quality community resources covering skills, agent frameworks, and Claude Code workflows.

| Repo | Description | Highlights |
|------|-------------|------------|
| [anthropics/skills](https://github.com/anthropics/skills) | Official Anthropic skills library | Best practices reference — includes code review, git commit, MCP builder, and more |
| [affaan0m/everything-claude-code](https://github.com/affaan0m/everything-claude-code) | Large collection of practical Claude Code workflows and skills | Broad coverage — great for inspiration or grabbing ready-made skills |
| [msitarzewski/agency-agent](https://github.com/msitarzewski/agency-agent) | Agent framework built around Claude Code | Shows how to orchestrate multiple agents to autonomously execute complex tasks |
| [garrytan/gstack](https://github.com/garrytan/gstack) | Garry Tan's (YC CEO) personal Claude Code setup and skills | Real production usage — great reference for advanced configuration |

---

## How to Use

1. Copy the skill directory you want into `~/.claude/skills/`
2. Restart Claude Code or invoke directly in a conversation

```bash
cp -r code-review ~/.claude/skills/
cp -r git-commit ~/.claude/skills/
```

---

## Directory Structure

```
claude-skills/
├── code-review/       # Python 4-stage code review
├── git-commit/        # Conventional Commits auto-generator
├── research/          # Research & paper tools (in progress)
├── README.md          # 中文版
└── README.en.md       # This file
```

---

*Last updated: 2026-03-25*
