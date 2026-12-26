# Google AI 技巧 2026 · 通用 Agent Skill

把 Google 官方《Google's 70 best AI tips and prompts of 2026》（2026-12-21）里精选的 **14 条实用玩法** 整理成一个通用 skill：每条都有场景、步骤和可直接复制的中文提示词模板。

- 纯 Markdown，无个人数据、无账号依赖，任何会读 `SKILL.md` 的 agent 都能用
- 按需检索：`SKILL.md` 是主题索引，完整内容在 `references/tips.md`

## 文件

- `SKILL.md` — skill 清单（name / description / 主题索引）
- `references/tips.md` — 14 条玩法：场景、步骤、提示词模板
- 原文：<https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/>

## 覆盖范围

| 主题 | 编号 |
|---|---|
| 编程 Agent / MCP | #31 Gemini Docs MCP + Agent Skills |
| 异步/并行开发 | #27 Antigravity Remote Agents、`/swarm` |
| 长文档/音视频解析 | #32 Gemini API File Slicing |
| 搜索监控 | #19 Search AI Mode 盯补货降价 |
| Gmail 订阅审计 | #36 |
| 审稿 | #6 Chrome Skills |
| Markdown 协作 | #5 Docs / Drive 原生编辑 |
| 账号安全 | #65 & #70 Security Checkup / Passkeys / Recovery Contacts、#68 iOS Lens |
| 本地模型 | #33 Gemma 4 离线运行 |
| 录音笔记 | #21 Notebook 手机录音机 |
| 快速搭 MVP | #29 Google AI Studio |
| 表格批量调研 | #4 Sheets `=AI` |
| 旅行预算对比 | #54 |

## 安装

本仓库托管 agent skill **`google-ai-tips-2026`**（skill 名与仓库名不同：仓库叫 `google-tips-skill`，装进 agent 后 skill 名以 `SKILL.md` frontmatter 为准）。把整个目录作为 skill 放到你的 agent 的 skills 目录即可，标准结构：

```
google-tips-skill/            # GitHub 仓库（本仓库）
├── SKILL.md                  # skill 名：google-ai-tips-2026
└── references/tips.md
```

英文说明见 [`README.md`](README.md)。

License: MIT
