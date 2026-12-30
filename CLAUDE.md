# CLAUDE.md — Claude Code Entrypoint (`pipline-thinking-ctf`)

This file maps directly to [AGENTS.md](AGENTS.md) so **Claude Code** follows the exact same rules, memory, and skill catalog as Antigravity, Codex, and Cursor.

## Mandatory Instructions
1. Read and follow [AGENTS.md](AGENTS.md) and [.agents/memory/MEMORY.md](.agents/memory/MEMORY.md).
2. Apply all workspace rules in `.agents/rules/`:
   - `.agents/rules/00-core-ctf-methodology.md`
   - `.agents/rules/01-dfir-read-only-safety.md`
   - `.agents/rules/02-skill-authoring-standard.md`
3. Load matching skills on demand from `.agents/skills/<skill-name>/SKILL.md` (and their `references/` only when needed).
4. Keep `AGENTS.md`, `CLAUDE.md`, and `GEMINI.md` aligned whenever adding new skills or changing repository-wide rules.
