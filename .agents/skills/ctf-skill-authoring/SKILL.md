---
name: ctf-skill-authoring
description: Turn solved CTF challenges, security labs, or new tool workflows into structured beginner-to-advanced category skills or references inside .agents/skills/.
when_to_use: "When adding a new CTF category skill, expanding an existing category's references/ with new tools/techniques, or auditing skills in pipline-thinking-ctf. NOT for solving a live challenge directly."
allowed-tools: Read, Write, Edit, Grep, Glob
---

# CTF Skill Authoring Workflow

> Obey `.agents/rules/02-skill-authoring-standard.md` and keep every skill portable across Antigravity, Claude Code, Codex, Cursor, and OpenCode.

## Protocol

### Step 1: Decide Where the Knowledge Belongs
- Check `.agents/skills/` first:
  - If the technique belongs to an existing category (`ctf-forensics`, `ctf-steganography`, `ctf-web`, `ctf-misc`, `ctf-crypto`, `ctf-reverse`, `ctf-android-reverse`, `ctf-pwn`, `dfir-host-audit`), **add or update a focused file in its `references/`** instead of creating overlapping skills.
  - Only create a new `<kebab-case>/SKILL.md` for a genuinely distinct domain (e.g., `ctf-blockchain`, `ctf-osint`, `ctf-hardware-iot`).

### Step 2: Distill the Beginner-to-Advanced Pipeline
Extract transferable knowledge rather than one-off answers:
- **Foundations:** Which 3–4 concepts must a beginner grasp first?
- **Triage & Workflow:** Exact first commands before branching.
- **Tools & Commands:** Ordered Basic (CLI/GUI) → Intermediate → Advanced, explaining key flags.
- **Tips & Rabbit Holes:** Common traps and how to tell dead ends from real anomalies.

### Step 3: Sync Catalog & Verify
1. Update the skill table in `AGENTS.md`, `README.md`, and `.agents/memory/MEMORY.md`.
2. Check YAML frontmatter (`name`, `description`, `when_to_use`), relative `./references/...` links, and `git status` before finishing.
