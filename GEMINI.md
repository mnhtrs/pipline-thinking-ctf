# GEMINI.md — Antigravity & Gemini CLI Entrypoint (`pipline-thinking-ctf`)

This file synchronizes **Antigravity / Gemini** agents with [AGENTS.md](AGENTS.md) and [CLAUDE.md](CLAUDE.md).

## Mandatory Workflow
1. **Load Context:** Read `.agents/memory/MEMORY.md` and obey `.agents/rules/00-core-ctf-methodology.md` (`always_on`) plus `01-dfir-read-only-safety.md` and `02-skill-authoring-standard.md` when applicable.
2. **Progressive Disclosure:** Activate only the relevant skill(s) from `.agents/skills/*/SKILL.md` and announce active skills clearly when applying them.
3. **Preserve Truth & Isolation:** Never fabricate command outputs or flags. Test challenge files only in isolated scratch/venv directories and never commit raw challenge binaries or temporary virtual environments.
4. **Cross-Agent Compatibility:** Every new skill added under `.agents/skills/<name>/SKILL.md` must stay model-agnostic (no proprietary tool syntax hardcoded as the only option) and include valid YAML frontmatter (`name`, `description`, `when_to_use`).
