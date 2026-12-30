# Memory Index (`pipline-thinking-ctf`)

## Repository Identity
- **Purpose:** Specialized agent-skills & thinking-pipeline repository for learning and solving CTF & Cybersecurity challenges from beginner ("nhập môn CNTT") to advanced, compatible across Antigravity, Claude Code, Codex, Cursor, Copilot, and OpenCode.
- **Canonical Structure:** Root entrypoints (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`) + `.agents/rules/` + `.agents/memory/` + `.agents/skills/<category>/SKILL.md` (depth-1 directories for universal auto-discovery, with deep topic docs split into `references/`).

## Skill Inventory (10 Specialized Skills)
1. `ctf-forensics` (`references/archives-and-disk.md`, `evtx-windows-logs.md`, `pcap-and-memory.md`)
2. `ctf-steganography` (`references/image-stego.md`, `audio-and-text-stego.md`)
3. `ctf-web` (`references/recon-http-fuzzing.md`, `vulns-basic-to-advanced.md`)
4. `ctf-misc` (`references/encodings-files-jails.md`)
5. `ctf-crypto` (`references/classical-symmetric-hash.md`, `rsa-and-modern-attacks.md`)
6. `ctf-reverse` (`references/static-dynamic-pipeline.md`)
7. `ctf-android-reverse` (`references/apk-jadx-frida.md`)
8. `ctf-pwn` (`references/binary-protections-and-exploits.md`)
9. `dfir-host-audit`
10. `ctf-skill-authoring`

## Core Invariants
- **Beginner-First Clarity:** Always include foundational concepts, step-by-step triage → investigation → extraction/exploitation, common tools/commands (beginner → advanced), and practical tips/pitfalls.
- **CLI & Standard Tools Before Scripting:** Default to Linux CLI + standard GUI/Web CTF tools; use scripting (`pwntools`, `Z3`, `Frida`, `pycryptodome`) only when inherently required by the category or explicitly requested, explaining every step plainly.
- **Read-Only DFIR Safety & Isolated CTF Execution:** Never alter original challenge files; never delete/modify host files during DFIR audits without explicit user approval from an itemized path table.
