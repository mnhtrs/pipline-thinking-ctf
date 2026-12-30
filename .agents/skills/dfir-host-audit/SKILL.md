---
name: dfir-host-audit
description: Strict 5-step Read-Only DFIR host security and malware triage workflow for Windows (PowerShell) and Linux (bash), producing a structured 4-part risk report.
when_to_use: "When checking a Windows or Linux host for suspected malware, persistence, Defender tampering, rogue browser extensions, or disk/process anomalies. NOT for offline CTF challenge files (use ctf-forensics)."
allowed-tools: Read, Grep, Glob, Bash
---

# DFIR 5-Step Read-Only Host Audit

> Enforce `.agents/rules/01-dfir-read-only-safety.md` strictly: **READ-ONLY**, no autonomous deletion/kill/registry edits, log `Access Denied` and continue, and auto-detect OS.

## Protocol

### Step 1: Recent Executables & Shell Command History
- Search within the suspected window (e.g., last 24–48h) for new/modified scripts and binaries (`.exe`, `.dll`, `.ps1`, `.bat`, `.cmd`, `.vbs`, `.js`, `.lnk`, `.scr`, `.msi`, `.hta`, `.sh`) in high-abuse paths:
  - **Windows:** `Temp`, `Downloads`, `AppData\Local`, `AppData\Roaming`, `ProgramData`, `Users\Public`.
  - **Linux:** `/tmp`, `/dev/shm`, `~/.config`, `~/.local`.
- Inspect shell history (`ConsoleHost_history.txt` on Windows; `.bash_history`/`.zsh_history` on Linux) for encoded/staged commands (`-enc`, `-EncodedCommand`, `Invoke-WebRequest`, `iwr`, `irm`, `curl | sh`).

### Step 2: Running Processes, LOLBins & Network Connections
- List running processes whose executable path is in `Temp`, `Downloads`, `AppData`, `ProgramData`, `Public` or lacks a valid digital signature.
- Inspect full `CommandLine` of common LOLBins (`powershell`, `pwsh`, `cmd`, `wscript`, `cscript`, `mshta`, `rundll32`, `regsvr32`, `certutil`, `bitsadmin`).
- List `ESTABLISHED` outbound connections mapped to PID, process name, and executable path; flag unfamiliar non-system/non-standard binaries.

### Step 3: Persistence Mechanisms
- Check `Startup` folders (User & All Users) and Registry `Run` / `RunOnce` (`HKCU` and `HKLM`) — or Linux `cron` / `systemd` user units.
- List non-OS **Scheduled Tasks**, especially recently created tasks or actions invoking `AppData`, `Temp`, `PowerShell`, `cmd`, or `wscript`.
- Check newly installed or unusually pathed **Services**.

### Step 4: Security Tampering & Network Interception
- **Windows Defender:** Check `Get-MpComputerStatus` and `Get-MpThreatDetection`.
- **Critical check:** Inspect `Get-MpPreference` (`ExclusionPath`, `ExclusionExtension`, `ExclusionProcess`, `ExclusionIpAddress`) for suspicious/unexpected exclusions.
- **Hosts file:** Inspect `C:\Windows\System32\drivers\etc\hosts` (or `/etc/hosts`) for unauthorized redirects.

### Step 5: Browser Extensions
- Inspect installed browser extension directories (Chrome/Edge/Brave/Opera) for unfamiliar, sideloaded, or `unpacked` extensions created/modified in the suspected window.

## Mandatory 4-Part Report Format
1. **Risk Assessment:** (`Clean` / `Needs Further Inspection` / `High Infection Indicators`) with brief rationale.
2. **Anomaly Summary Table:** Columns for Category, Full Path, CommandLine / IP, and Reason for Suspicion (state `"Không phát hiện bất thường"` when clean).
3. **Unchecked Items Due to Permissions:** Explicit list of `Access Denied` checks.
4. **Recommended Next Steps:** Actionable list for the user to review and approve before any cleanup.
