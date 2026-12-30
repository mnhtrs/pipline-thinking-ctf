# AGENTS.md — Universal Agent Guide (`pipline-thinking-ctf`)

Single source of truth for **all AI coding & security agents** (Antigravity, Claude Code, Codex, Cursor, Copilot, OpenCode, Gemini CLI) working in or importing skills from `pipline-thinking-ctf`.

## 1. Repository Purpose
`pipline-thinking-ctf` is a **specialized CTF & Cybersecurity agent-skills repository** for learning and solving challenges from **beginner ("nhập môn CNTT") to advanced** across dedicated CTF categories, with standard pipelines, common tools/commands, practical tips, and foundational concepts.

## 2. Mandatory Reading & Loading Order
Before answering or modifying files in this repository, read:
1. `.agents/memory/MEMORY.md` — Established architecture, conventions, and design invariants.
2. `.agents/rules/00-core-ctf-methodology.md` — Beginner-first methodology (`always_on`).
3. `.agents/rules/01-dfir-read-only-safety.md` — Read-only safety rules for host DFIR audits.
4. `.agents/rules/02-skill-authoring-standard.md` — Standard for authoring new category skills and references.

## 3. Core Invariants (Apply Across All Models)
- **Beginner-First Clarity:** Always build from foundational concepts → standard triage → anomaly/clue → hypothesis → next tool → extraction/exploitation. Never jump straight to a magic offset or final flag.
- **Standard CTF Tools First:** Prioritize Tier-1 Linux CLI and Tier-2 GUI/Web tools (`CyberChef`, `ImHex`/`HxD`, `Wireshark`, `Audacity`, `StegSolve`, `Ghidra`, `jadx-gui`, `Burp Suite`). Use Python/script automation (`pwntools`, `Z3`, `Frida`, `pycryptodome`) only when the category inherently requires it or when requested, always explaining every step plainly.
- **No Unexplained Jargon or Fairy-Tale Analogies:** Explain every technical term inline in 1–2 plain sentences directly describing real mechanics.
- **Safe Isolation for Untrusted Artifacts:** Unpack/analyze real CTF files only inside isolated virtual/scratch directories (`*_env/`, `scratch/`), never mutating original files.
- **Strict Read-Only for DFIR:** Host security audits must run read-only commands and present an itemized table with full paths for explicit user approval before deleting anything.

## 4. Specialized Skill Catalog (`.agents/skills/`)
| Skill | Category | Scope (Beginner → Advanced) |
|---|---|---|
| `ctf-forensics` | Forensics | Triage, ZIP/archives, disk/`$MFT`/NTFS, `.evtx` logs, PCAP, RAM (`Volatility 3`) |
| `ctf-steganography` | Steganography | PNG chunks/LSB (`zsteg`, `StegSolve`), JPG (`steghide`, `stegseek`), Audio (`Audacity`, `sox`), Text/Whitespace |
| `ctf-web` | Web | HTTP (`curl`), fuzzing (`ffuf` baseline `-fs`), Burp, SQLi, XSS, LFI, CMDi, SSTI, JWT, SSRF |
| `ctf-misc` | Misc | Multi-layer encodings, QR/barcodes, Git leaks, `nc`, esolangs, `rbash`/`pyjail` escapes |
| `ctf-crypto` | Cryptography | Classical ciphers, XOR/OTP, Hash cracking, AES ECB/CBC, RSA attacks, PRNG/ECC |
| `ctf-reverse` | Reverse Engineering | ELF/PE triage (`ltrace`/`strace`), `Ghidra`, `gdb`/`pwndbg`, UPX, anti-debug, `Z3` |
| `ctf-android-reverse` | Android Reverse | APK internals, `jadx-gui`, `apktool`/Smali patching, `adb`, native `.so` JNI, `Frida` hooking |
| `ctf-pwn` | Binary Exploitation | `checksec` (NX/Canary/PIE/RELRO), Stack BOF, ret2win, Format String, ret2libc/ROP, Heap basics |
| `dfir-host-audit` | DFIR / Host Audit | 5-step Read-Only Windows/Linux malware, persistence, Defender & extension audit |
| `ctf-skill-authoring` | Meta / Authoring | Convert solved CTF challenges or labs into new reusable skills/references |
