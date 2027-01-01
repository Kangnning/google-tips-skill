# Google AI Tips 2026 — Curated Agent Skill

A general-purpose agent skill packaging a curated set of **14 practical workflows** from Google's official *70 best AI tips and prompts of 2026* (2026-12-21), each with a Chinese step-by-step template.

- No personal data, no account dependency — plain Markdown, works with any agent framework that reads `SKILL.md`.
- Read on demand: `SKILL.md` holds a topic index; full details live in `references/tips.md`.

## Contents

- `SKILL.md` — skill manifest (name / description / topic index)
- `references/tips.md` — the 14 tips: scenario, steps, copy-paste prompts
- Source: <https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/>

## Coverage

| Topic | Tip |
|---|---|
| Coding agents / MCP | #31 Gemini Docs MCP + Agent Skills |
| Async / parallel dev | #27 Antigravity Remote Agents, `/swarm` |
| Long docs / audio | #32 Gemini API File Slicing |
| Search monitoring | #19 Search AI Mode restock / price watch |
| Gmail subscription audit | #36 |
| Reviewing drafts | #6 Chrome Skills |
| Markdown collaboration | #5 Docs / Drive native editing |
| Account security | #65 & #70 Security Checkup / Passkeys / Recovery Contacts, #68 iOS Lens |
| Local models | #33 Gemma 4 offline |
| Voice notes | #21 Notebook phone recorder |
| Quick MVP | #29 Google AI Studio |
| Spreadsheet research | #4 Sheets `=AI` |
| Travel budget comparison | #54 |

## Install

This repo hosts the agent skill of the same name, **`google-tips-skill`**. Copy or install the folder as a skill; the standard layout is:

```
google-tips-skill/
├── SKILL.md                  # skill name: google-tips-skill
└── references/tips.md
```

## Use with OpenAI Agents SDK

The OpenAI Agents SDK (Python) supports SKILL.md natively and can load this skill straight from the repo.

> As of 2027-01-01 this is merged to the SDK's main branch (PR #7007); install from GitHub until a tagged release ships.

```bash
pip install "git+https://github.com/openai/openai-agents-python.git@main"
```

```python
import asyncio
from agents import Agent, Runner, Skill
from agents.skills import GitSource

async def main():
    tips = await Skill.from_git(
        GitSource.github("Kangnning/google-tips-skill"),
        ref="main",
        allow_resources=True,  # lets the agent read references/tips.md
    )
    agent = Agent(name="AI Tips Helper", instructions="Answer in Chinese", skills=[tips])
    result = await Runner.run(agent, "How do I audit my Gmail subscriptions with AI?")
    print(result.final_output)

asyncio.run(main())
```

This skill ships no scripts, so `allow_scripts` is not needed. Requires `OPENAI_API_KEY`.

Chinese README: [`README_CN.md`](README_CN.md)

License: MIT
