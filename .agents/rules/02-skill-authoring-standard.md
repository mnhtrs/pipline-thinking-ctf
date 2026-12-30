---
name: 02-skill-authoring-standard
trigger: model_decision
description: Cross-agent authoring standard for creating, reviewing, and maintaining category-based CTF and cybersecurity skills inside .agents/skills/.
---

# Skill Authoring Standard (`pipline-thinking-ctf`)

> Apply whenever creating, refactoring, or auditing any skill under `.agents/skills/`.

## 1. Required Layout (Depth-1 Discovery + Modular `references/`)
Keep every skill at depth 1 under `.agents/skills/<skill-name>/SKILL.md` so all major agents (Antigravity, Claude Code, Codex, Cursor, OpenCode) discover them reliably, and split deep sub-topics into `references/`:
```text
.agents/skills/<kebab-case-name>/
├── SKILL.md          # Required: frontmatter + core concepts + workflow + tool matrix + tips
├── references/       # Recommended: per-subtopic commands, tables, advanced attack paths
├── examples/         # Optional: worked step-by-step walkthroughs
└── scripts/          # Optional: deterministic validation helpers only
```

## 2. Required `SKILL.md` Frontmatter & Sections
Every skill must stay **model-agnostic** and start with:
```yaml
---
name: kebab-case-name
description: Concise third-person description of what the skill does and when to load it.
when_to_use: "Explicit trigger conditions AND exclusions (NOT for ...)."
allowed-tools: Read, Grep, Glob, Bash
---
```
Each CTF category skill (`ctf-*`) should cover 4 core blocks cleanly:
1. **Kiến thức nền tảng** (plain explanations, zero unexplained jargon).
2. **Quy trình chuẩn** (from 60s triage → branch by clues → extract/exploit).
3. **Bộ công cụ & Lệnh phổ biến** (ordered Basic → Intermediate → Advanced).
4. **Mẹo thực chiến & Bẫy thường gặp** (rabbit holes, false positives, key cues).

## 3. Quality & Economy Rules
- **Progressive Disclosure:** Keep `SKILL.md` focused and readable; offload dense command lists, Event ID tables, or multi-stage attack patterns into `references/*.md` linked with relative paths (`./references/...`).
- **No Duplication:** Never repeat `.agents/rules/00-core-ctf-methodology.md` verbatim inside every skill; reference it and specialize on the category.
- **Sync Entrypoints:** Update `AGENTS.md`, `README.md`, and `.agents/memory/MEMORY.md` whenever adding, splitting, or renaming a skill.
